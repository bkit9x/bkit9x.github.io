---
title: "Tạo bot Zalo lưu trữ dữ liệu lâu dài trên Telegram với Cloudflare Workers"
date: 2026-12-24T08:50:00+07:00
draft: false
slug: "tao-bot-zalo-luu-tru-du-lieu-telegram"
summary: "Hướng dẫn tạo bot Zalo làm kho file: gửi file, ảnh, ghi âm hoặc link cho bot, bot lưu lâu dài vào nhóm Telegram riêng tư qua Cloudflare Worker và trả mã 8 ký tự để lấy lại bất cứ lúc nào."
description: "Cách tạo bot Zalo lưu trữ dữ liệu lâu dài trên Telegram bằng Cloudflare Workers, KV và Queue: chia phần 19MB, mã lấy file, tìm kiếm và link tải ký số."
featured_image: "kien-truc-bot-zalo-telegram.jpg"
categories:
  - Hướng dẫn
tags:
  - Zalo Bot
  - Telegram
  - Cloudflare Workers
  - Lưu trữ file
  - Webhook
  - Bot
---

File gửi qua Zalo có một nỗi khổ quen thuộc: vài tuần sau quay lại tìm thì
link đã hết hạn, file trong nhóm bị trôi, còn điện thoại thì đã đổi máy.
Tôi đã làm một con bot giải quyết đúng việc này: **gửi file cho bot trên
Zalo, bot tự lưu vào một nhóm Telegram riêng tư và trả lại một mã 8 ký
tự**. Sau này chỉ cần gửi lại mã đó, bot trả file gốc. Không cần máy chủ
riêng chạy 24/7, toàn bộ phần xử lý nằm trên Cloudflare Workers gói miễn
phí.

Bài này hướng dẫn lại toàn bộ cách làm, từ tạo bot Zalo, tạo bot Telegram,
viết Worker, đến những giới hạn thực tế tôi đã gặp khi vận hành thật:
file lớn phải chia phần thế nào, vì sao 19MB chứ không phải 50MB, và
những điều cần lưu ý nếu bạn định dùng Telegram làm nơi lưu trữ lâu dài.

![Sơ đồ kiến trúc bot Zalo lưu file trên Telegram qua Cloudflare Worker](kien-truc-bot-zalo-telegram.jpg)

*Kiến trúc tổng thể: Zalo nhận file, Cloudflare Worker xử lý và giữ mục
lục trong KV, Telegram giữ nội dung file.*

## Bot làm được gì

Sau khi dựng xong, cách dùng chỉ có vậy:

- Gửi **file, ảnh, ghi âm hoặc link** cho bot trong chat riêng, hoặc
  @mention bot kèm file trong nhóm Zalo. Bot lưu và trả đúng một tin
  nhắn: `/view <ID>` với mã 8 ký tự, ví dụ `/view A3K7P9QX`.
- Gửi lại `/view <ID>` (hoặc gửi riêng mã) để lấy file gốc. File nhiều
  phần được bot tự ghép thành một file duy nhất, bạn không phải ghép tay.
- `/tim <từ khóa>` tìm file theo tên, chú thích hoặc người gửi, gõ không
  dấu cũng khớp. `/danhsach` xem 10 file mới nhất, `/huongdan` xem hướng
  dẫn, `/hanmuc` xem hạn mức Cloudflare miễn phí đã dùng trong ngày.
- Tin nhắn chữ thường và sticker **không được lưu**, bot cũng không trả
  lời gì. Đây là chủ ý: bot chỉ làm kho file, không làm chatbot, để nhóm
  không bị spam thông báo.

Giới hạn dung lượng của bản tôi đang chạy:

- File thường tới **500MB**: bot tự chia thành các phần **19MB** để lưu
  lên Telegram, nhưng vẫn chỉ trả **một mã duy nhất**. Các phần đã chia
  sẵn gửi từng phần (`.part001`, `.part002`...) cũng chung một mã đó.
- **Video trên 50MB** và file trên 500MB: bot chỉ cảnh báo ngay trong
  chat, không lưu. Video lớn nên để ở nơi khác rồi gửi link cho bot lưu.
- Tối đa 60 lượt lưu mỗi chat trong một giờ để chống lạm dụng, và chống
  trùng theo `message_id` để webhook gửi lại không lưu file hai lần.

![Giới hạn 50MB, 20MB, 19MB và các lệnh của bot Zalo kho file](gioi-han-va-lenh-bot-zalo.jpg)

*Ba con số quyết định thiết kế: Telegram nhận file tải lên tối đa 50MB,
nhưng bot chỉ tải ngược được tối đa 20MB, nên mỗi phần chia ở mức 19MB.*

## Vì sao là Telegram + Cloudflare Worker + KV

| Thành phần | Vai trò | Vì sao chọn |
| --- | --- | --- |
| Bot Zalo | Cửa nhận và trả file | Người dùng đã ở sẵn trên Zalo, không cần cài thêm ứng dụng |
| Cloudflare Worker | Cầu nối xử lý webhook | Chạy serverless, gói miễn phí 100.000 request/ngày, không cần VPS |
| Cloudflare KV | Mục lục file | Lưu bản ghi `file:<ID>` gồm tên, dung lượng, các phần và Telegram `file_id` |
| Cloudflare Queue | Xử lý nền file lớn | Chuyển file lâu hơn thời gian `waitUntil` cho phép sau webhook |
| Nhóm Telegram riêng tư | Kho chứa file | File nằm trong nhóm như tin nhắn tài liệu, xem và tải trực tiếp được |

Điểm mấu chốt nằm ở hai giới hạn của Telegram Bot API: bot **gửi** file
lên được tối đa **50MB** mỗi file (`sendDocument`), nhưng **tải ngược**
xuống chỉ tối đa **20MB** (`getFile`). Nếu chia phần theo trần 50MB thì
lưu được mà không lấy lại được bằng bot. Vì vậy mỗi phần chỉ để **19MB**:
vừa dưới trần tải ngược, vừa có biên an toàn. Đây là chi tiết quan trọng
nhất của cả hệ thống, và là chỗ nhiều bản làm thử đầu tiên sẽ vấp.

Một lưu ý thẳng thắn: Telegram không phải dịch vụ lưu trữ đám mây có cam
kết giữ dữ liệu. Cách làm này hợp cho file cá nhân, tài liệu công việc
thường ngày, bản sao tiện tay. File thật sự quan trọng vẫn nên có thêm
một bản ở nơi khác, phần cuối bài tôi nói kỹ hơn.

## Chuẩn bị

Bạn cần bốn tài khoản, đều miễn phí:

1. Tài khoản **Zalo** để tạo bot qua Zalo Bot Platform.
2. Tài khoản **Telegram** để tạo bot và nhóm kho file riêng tư.
3. Tài khoản **Cloudflare** để chạy Worker, KV và Queue.
4. Máy tính có **Node.js** để dùng Wrangler, công cụ dòng lệnh của
   Cloudflare.

Trong suốt quá trình, bạn sẽ có ba bí mật phải giữ kỹ như mật khẩu: token
bot Zalo, token bot Telegram và khóa bí mật webhook. Chúng chỉ được đặt
vào secret của Worker, tuyệt đối không đưa vào mã nguồn hay kho Git.

## Bước 1: Tạo bot trên Zalo

Zalo Bot Platform cho phép tạo bot chính thức, không cần dùng tài khoản
cá nhân tự động hóa (cách đó dễ bị khóa tài khoản).

1. Mở ứng dụng Zalo, tìm Official Account **Zalo Bot Manager**.
2. Chọn **Tạo bot** trong menu cuộc trò chuyện, ứng dụng Zalo Bot Creator
   sẽ mở ra.
3. Điền hồ sơ bot. Tên bot phải bắt đầu bằng chữ **Bot**, ví dụ
   `Bot KhoFile`.
4. Nhấn **Tạo Bot**. Zalo gửi về **Bot Token** qua tin nhắn, dạng
   `123456789:chuoi-bi-mat`. Lưu token này vào trình quản lý mật khẩu.

Token không tự hết hạn. Nếu nghi ngờ bị lộ, vào Zalo Bot Creator, mở phần
thiết lập của bot và cài đặt lại token; token cũ sẽ mất hiệu lực.

Sau này Worker gọi Zalo Bot API theo dạng
`https://bot-api.zaloplatforms.com/bot<TOKEN>/<method>`, còn Zalo gửi sự
kiện về webhook của bạn kèm header `X-Bot-Api-Secret-Token` để xác thực.
Các sự kiện cần quan tâm là `message.file.received`,
`message.image.received`, `message.voice.received`,
`message.link.received` và `message.text.received` cho các lệnh. Riêng
`file_url` trong sự kiện file có thể hết hạn, tài liệu của Zalo khuyên
tải file ngay khi nhận được sự kiện, và Worker của chúng ta làm đúng vậy.

## Bước 2: Tạo bot Telegram và nhóm kho file

1. Mở Telegram, tìm **@BotFather**, gửi lệnh `/newbot`, đặt tên hiển thị
   và tên người dùng kết thúc bằng `bot`, ví dụ `khofile_cua_toi_bot`.
   BotFather trả về token, lưu lại như token Zalo.
2. Tạo một **nhóm Telegram riêng tư** làm kho, ví dụ tên là `Kho file
   Zalo`, rồi thêm bot vừa tạo vào nhóm. Nhóm riêng tư tốt hơn kênh vì
   bot vào nhóm và gửi tài liệu đơn giản hơn.
3. Gửi một tin nhắn bất kỳ vào nhóm, rồi lấy mã nhóm (`chat_id`) bằng
   cách gọi `getUpdates` của bot:

```bash
curl "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getUpdates"
```

Trong kết quả JSON, tìm `chat` của tin nhắn vừa gửi, trường `id` là mã
nhóm, thường là số âm dài dạng `-100xxxxxxxxxx` với supergroup. Đây là
giá trị `TELEGRAM_CHAT_ID` dùng ở bước sau. Nhớ xóa tin nhắn chứa token
nếu bạn lỡ dán token vào đâu đó công khai, và đừng chia sẻ kết quả
`getUpdates` cho người khác.

## Bước 3: Tạo Worker, KV và đặt secret

Tạo dự án Worker mới rồi tạo KV namespace làm mục lục:

```bash
npm create cloudflare@latest -- zalo-telegram-vault
cd zalo-telegram-vault
npx wrangler kv namespace create ZALO_STATE
```

Lệnh tạo KV in ra một đoạn cấu hình chứa `id` của namespace. Đưa vào
`wrangler.jsonc` như sau, thay `id` bằng giá trị của bạn:

```jsonc
{
  "name": "zalo-telegram-vault",
  "main": "src/index.js",
  "compatibility_date": "2026-12-24",
  "workers_dev": true,
  "kv_namespaces": [
    { "binding": "ZALO_STATE", "id": "<id-kv-cua-ban>" }
  ]
}
```

Đặt năm secret cho Worker. Mỗi lệnh sẽ hỏi giá trị và nhập ẩn, không hiện
lên màn hình:

```bash
npx wrangler secret put ZALO_BOT_TOKEN      # token bot Zalo ở bước 1
npx wrangler secret put TELEGRAM_BOT_TOKEN  # token BotFather ở bước 2
npx wrangler secret put TELEGRAM_CHAT_ID    # mã nhóm Telegram, dạng -100...
npx wrangler secret put WEBHOOK_SECRET      # chuỗi ngẫu nhiên 8-256 ký tự, tự nghĩ
npx wrangler secret put ADMIN_TOKEN         # chuỗi ngẫu nhiên dài, dùng ký link tải
```

`WEBHOOK_SECRET` là khóa bạn tự đặt, lát nữa đăng ký webhook với Zalo
bằng đúng khóa này để Worker phân biệt yêu cầu thật của Zalo với người lạ
gọi vào. `ADMIN_TOKEN` dùng làm khóa ký HMAC cho link tải file, cũng là
chuỗi ngẫu nhiên bạn tự đặt và giữ kín.

## Bước 4: Mã nguồn Worker bản cốt lõi

Đoạn mã dưới đây là bản rút gọn chạy được của hệ thống tôi đang dùng: nhận
webhook, tải file từ Zalo ngay, gửi lên Telegram bằng `sendDocument`, ghi
mục lục vào KV, trả mã 8 ký tự, và lấy lại file qua link ký số hết hạn sau
7 ngày. Bản rút gọn nhận file tối đa 19MB; phần chia file lớn, hàng đợi
xử lý nền và các tính năng phụ tôi trình bày ở mục nâng cấp phía dưới.

```js
// src/index.js — Bot Zalo kho file, lưu trữ trên Telegram (bản cốt lõi)
const PART_BYTES = 19_000_000; // dưới trần getFile 20MB của Telegram
const ID_ALPHABET = "ABCDEFGHJKMNPQRSTUVWXYZ23456789";

const json = (obj, status = 200) =>
  new Response(JSON.stringify(obj), {
    status,
    headers: { "content-type": "application/json; charset=utf-8" },
  });

function timingSafeEqual(a, b) {
  const ea = new TextEncoder().encode(String(a ?? ""));
  const eb = new TextEncoder().encode(String(b ?? ""));
  if (ea.length !== eb.length) return false;
  let diff = 0;
  for (let i = 0; i < ea.length; i++) diff |= ea[i] ^ eb[i];
  return diff === 0;
}

function newFileId() {
  const bytes = new Uint8Array(8);
  crypto.getRandomValues(bytes);
  return [...bytes].map((b) => ID_ALPHABET[b % ID_ALPHABET.length]).join("");
}

// --- Gọi API Zalo ---
async function zaloApi(env, method, body) {
  const res = await fetch(
    `https://bot-api.zaloplatforms.com/bot${env.ZALO_BOT_TOKEN}/${method}`,
    { method: "POST", headers: { "content-type": "application/json" },
      body: JSON.stringify(body) });
  const data = await res.json().catch(() => ({}));
  if (!res.ok || data?.ok === false)
    throw new Error(`zalo ${method} ${res.status}`);
  return data;
}
const zaloSend = (env, chatId, text) =>
  zaloApi(env, "sendMessage", { chat_id: chatId, text: String(text).slice(0, 1900) });

// --- Lưu file lên Telegram ---
async function telegramUpload(env, blob, fileName, caption) {
  const form = new FormData();
  form.append("chat_id", String(env.TELEGRAM_CHAT_ID));
  form.append("caption", caption.slice(0, 1024));
  form.append("document", blob, fileName);
  const res = await fetch(
    `https://api.telegram.org/bot${env.TELEGRAM_BOT_TOKEN}/sendDocument`,
    { method: "POST", body: form });
  const data = await res.json().catch(() => ({}));
  if (!res.ok || data?.ok === false)
    throw new Error(`telegram sendDocument ${res.status}`);
  return data.result.document.file_id; // file_id bền, dùng để tải ngược
}

async function telegramDownload(env, fileId) {
  const gf = await fetch(
    `https://api.telegram.org/bot${env.TELEGRAM_BOT_TOKEN}/getFile?file_id=${encodeURIComponent(fileId)}`);
  const filePath = (await gf.json().catch(() => ({})))?.result?.file_path;
  if (!gf.ok || !filePath) throw new Error("telegram getFile failed");
  const upstream = await fetch(
    `https://api.telegram.org/file/bot${env.TELEGRAM_BOT_TOKEN}/${filePath}`);
  if (!upstream.ok || !upstream.body) throw new Error("telegram download failed");
  return upstream;
}

// --- Link tải ký số, hết hạn sau 7 ngày ---
async function sign(env, id, exp) {
  const key = await crypto.subtle.importKey("raw",
    new TextEncoder().encode(env.ADMIN_TOKEN),
    { name: "HMAC", hash: "SHA-256" }, false, ["sign"]);
  const sig = await crypto.subtle.sign("HMAC", key,
    new TextEncoder().encode(`${id}/${exp}`));
  return [...new Uint8Array(sig)]
    .map((b) => b.toString(16).padStart(2, "0")).join("").slice(0, 32);
}
async function downloadUrl(env, origin, id, name) {
  const exp = Math.floor(Date.now() / 1000) + 7 * 86400;
  return `${origin}/d/${id}/${encodeURIComponent(name)}?exp=${exp}&sig=${await sign(env, id, exp)}`;
}

// --- Mục lục trong KV ---
async function saveRecord(env, record) {
  await env.ZALO_STATE.put(`file:${record.id}`, JSON.stringify(record));
  const index = (await env.ZALO_STATE.get("file-index", "json")) ?? [];
  index.unshift(record.id);
  await env.ZALO_STATE.put("file-index", JSON.stringify(index.slice(0, 1000)));
}
const getRecord = (env, id) => env.ZALO_STATE.get(`file:${id}`, "json");

// --- Xử lý lưu file ---
async function processSave(env, chatId, candidate, senderName) {
  const id = newFileId();
  let record;
  if (candidate.kind === "text") {
    await fetch(`https://api.telegram.org/bot${env.TELEGRAM_BOT_TOKEN}/sendMessage`,
      { method: "POST", headers: { "content-type": "application/json" },
        body: JSON.stringify({ chat_id: env.TELEGRAM_CHAT_ID,
          text: `ID: ${id}\n${candidate.text}`.slice(0, 4096) }) });
    record = { id, kind: "text", name: candidate.name, text: candidate.text, parts: [] };
  } else {
    if (candidate.size != null && candidate.size > PART_BYTES) {
      await zaloSend(env, chatId,
        "File này lớn hơn 19MB, bản cốt lõi chưa chia phần được. Xem mục nâng cấp trong bài hướng dẫn nhé.");
      return;
    }
    // file_url của Zalo có thể hết hạn: tải ngay, không lưu lại URL này
    const dl = await fetch(candidate.url, { redirect: "follow" });
    if (!dl.ok) throw new Error(`tải file từ Zalo lỗi ${dl.status}`);
    const blob = await dl.blob();
    if (blob.size > PART_BYTES) throw new Error("file vượt 19MB");
    const fileId = await telegramUpload(env, blob, candidate.name,
      `ID: ${id}\nLưu từ Zalo${senderName ? `, người gửi ${senderName}` : ""}`);
    record = { id, kind: "document", name: candidate.name, size: blob.size,
      parts: [{ file_id: fileId, name: candidate.name, size: blob.size }] };
  }
  record.sender = senderName ?? null;
  record.created_at = new Date().toISOString();
  await saveRecord(env, record);
  await zaloSend(env, chatId, `/view ${id}`); // một tin duy nhất, dễ sao chép
}

// --- Lệnh /view, /tim, /danhsach, /huongdan ---
async function handleCommand(env, chatId, origin, text) {
  const norm = text.trim().toLowerCase();
  const view = norm.match(/^\/?(?:view|lay)\s+([a-z0-9]{8})$/) ||
    (new RegExp(`^[${ID_ALPHABET}]{8}$`).test(text.trim().toUpperCase())
      ? [null, text.trim().toLowerCase()] : null);
  if (view) {
    const id = view[1].toUpperCase();
    const record = await getRecord(env, id);
    if (!record) return zaloSend(env, chatId, `Không tìm thấy file mã ${id}.`);
    if (record.kind === "text") return zaloSend(env, chatId, record.text);
    const url = await downloadUrl(env, origin, id, record.name);
    try {
      // Zalo sendFile nhận file_url tối đa 20MB
      await zaloApi(env, "sendFile",
        { chat_id: chatId, file_url: url, file_name: record.name });
    } catch {
      await zaloSend(env, chatId,
        `${record.name}\n${url}\nLink hết hạn sau 7 ngày, gửi lại mã là mình tạo link mới.`);
    }
    return;
  }
  if (norm.startsWith("/tim ") || norm.startsWith("tim ")) {
    const keyword = norm.replace(/^\/?tim\s+/, "");
    const index = (await env.ZALO_STATE.get("file-index", "json")) ?? [];
    const hits = [];
    for (const id of index.slice(0, 300)) {
      const r = await getRecord(env, id);
      if (r && `${r.name} ${r.sender ?? ""}`.toLowerCase().includes(keyword))
        hits.push(`/view ${r.id} - ${r.name}`);
      if (hits.length >= 10) break;
    }
    return zaloSend(env, chatId,
      hits.length ? hits.join("\n") : `Không tìm thấy file nào khớp "${keyword}".`);
  }
  if (norm === "/danhsach" || norm === "danh sach") {
    const index = (await env.ZALO_STATE.get("file-index", "json")) ?? [];
    const lines = [];
    for (const id of index.slice(0, 10)) {
      const r = await getRecord(env, id);
      if (r) lines.push(`/view ${r.id} - ${r.name}`);
    }
    return zaloSend(env, chatId, lines.join("\n") || "Kho chưa có file nào.");
  }
  return zaloSend(env, chatId, [
    "Gửi file, ảnh, ghi âm hoặc link vào đây, mình lưu và trả mã /view <ID>.",
    "/view <ID> - lấy lại file",
    "/tim <từ khóa> - tìm file đã lưu",
    "/danhsach - 10 file mới nhất",
  ].join("\n"));
}

// --- Webhook nhận sự kiện từ Zalo ---
async function handleWebhook(request, env, ctx) {
  const secret = request.headers.get("x-bot-api-secret-token") ?? "";
  if (!env.WEBHOOK_SECRET || !timingSafeEqual(secret, env.WEBHOOK_SECRET))
    return json({ ok: false, error: "unauthorized" }, 401);
  const payload = await request.json().catch(() => null);
  if (!payload) return json({ ok: false, error: "bad json" }, 400);

  const root = payload.result ?? payload.data ?? payload;
  const eventName = root.event_name ?? payload.event_name;
  const msg = root.message ?? root;
  const chatId = msg.chat?.id ?? msg.chat_id ?? msg.from?.id;
  if (chatId == null || msg.from?.is_bot) return json({ ok: true, ignored: true });

  // Chống trùng: Zalo gửi lại webhook không được lưu file hai lần
  const messageId = msg.message_id ?? msg.id;
  if (messageId) {
    const key = `seen:${messageId}`;
    if (await env.ZALO_STATE.get(key)) return json({ ok: true, duplicate: true });
    ctx.waitUntil(env.ZALO_STATE.put(key, "1", { expirationTtl: 86400 }));
  }

  const origin = new URL(request.url).origin;
  const senderName = msg.from?.display_name ?? msg.from?.name ?? null;

  if (eventName === "message.text.received") {
    const text = String(msg.text ?? "").replace(/@\S+/g, " ").trim();
    const isCommand = /^\/?(view|lay|tim|danhsach|danh sach|huongdan|huong dan|help|start)\b/i.test(text)
      || new RegExp(`^[${ID_ALPHABET}]{8}$`).test(text.toUpperCase());
    if (!isCommand) return json({ ok: true, ignored: true, not_saved: "text" });
    ctx.waitUntil(handleCommand(env, chatId, origin, text).catch(() => {}));
    return json({ ok: true, command: true });
  }
  if (eventName === "message.sticker.received")
    return json({ ok: true, ignored: true, not_saved: "sticker" });

  const candidate =
    eventName === "message.file.received" && msg.file_url
      ? { kind: "document", url: msg.file_url,
          name: msg.file_name || "file-zalo", size: msg.file_size ?? null }
    : eventName === "message.image.received" && msg.photo_url
      ? { kind: "document", url: msg.photo_url, name: "anh-zalo.jpg", size: null }
    : eventName === "message.voice.received" && msg.voice_url
      ? { kind: "document", url: msg.voice_url, name: "ghi-am-zalo.aac", size: null }
    : eventName === "message.link.received" && msg.link_url
      ? { kind: "text", name: msg.title || msg.link_url,
          text: [msg.title, msg.link_url, msg.caption].filter(Boolean).join("\n") }
    : null;
  if (!candidate) return json({ ok: true, ignored: true });

  ctx.waitUntil(processSave(env, chatId, candidate, senderName).catch((e) =>
    zaloSend(env, chatId, `Chưa lưu được: ${String(e?.message ?? e).slice(0, 200)}`)
      .catch(() => {})));
  return json({ ok: true, saving: true });
}

export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    if (request.method === "GET" && url.pathname === "/health")
      return json({ ok: true, service: "zalo-telegram-vault", mode: "file-vault" });
    if (request.method === "POST" && url.pathname === "/webhook")
      return handleWebhook(request, env, ctx);
    const m = url.pathname.match(/^\/d\/([A-Z0-9]{8})(?:\/.*)?$/);
    if (request.method === "GET" && m) {
      const id = m[1];
      const exp = parseInt(url.searchParams.get("exp") ?? "", 10);
      const sig = url.searchParams.get("sig") ?? "";
      if (!exp || exp < Date.now() / 1000 ||
          !timingSafeEqual(sig, await sign(env, id, exp)))
        return json({ ok: false, error: "link expired or invalid" }, 403);
      const record = await getRecord(env, id);
      const part = record?.parts?.[0];
      if (!part?.file_id) return json({ ok: false, error: "file not found" }, 404);
      const upstream = await telegramDownload(env, part.file_id).catch(() => null);
      if (!upstream) return json({ ok: false, error: "telegram download failed" }, 502);
      return new Response(upstream.body, {
        headers: {
          "content-type": "application/octet-stream",
          "content-disposition":
            `attachment; filename*=UTF-8''${encodeURIComponent(record.name)}`,
          "cache-control": "no-store",
        },
      });
    }
    return json({ ok: false, error: "not found" }, 404);
  },
};
```

Vài điểm đáng chú ý trong đoạn mã:

- Webhook kiểm tra header `X-Bot-Api-Secret-Token` bằng phép so sánh
  hằng thời gian trước khi làm bất cứ việc gì. Thiếu bước này, bất kỳ ai
  biết địa chỉ Worker cũng giả mạo được sự kiện Zalo.
- File được tải ngay từ `file_url` rồi mới gửi lên Telegram, vì link của
  Zalo không bảo đảm còn sống lâu. URL này cũng không được ghi log.
- Mã ID dùng bảng chữ bỏ các ký tự dễ nhầm như `0/O`, `1/I/L`, để đọc và
  gõ lại bằng tay không sai.
- Bot trả đúng một tin `/view <ID>` và không kèm giải thích. Trên ứng
  dụng Zalo, định dạng Markdown không hiển thị như mong đợi, nên bot gửi
  chữ thường và để lệnh nằm riêng một tin cho dễ sao chép nguyên văn.
- Link tải `/d/<ID>/...` được ký HMAC và hết hạn sau 7 ngày. Hết hạn thì
  gửi lại mã, bot tạo link mới. Tên file gốc nằm ở cuối đường dẫn để
  trình duyệt lưu đúng tên, kể cả tên tiếng Việt có dấu.

## Bước 5: Triển khai và đăng ký webhook

Triển khai Worker lên Cloudflare:

```bash
npx wrangler deploy
```

Wrangler in ra địa chỉ dạng `https://zalo-telegram-vault.<ten-cua-ban>.workers.dev`.
Kiểm tra nhanh đường `/health`, phải nhận về `{"ok":true,...}`:

```bash
curl https://zalo-telegram-vault.<ten-cua-ban>.workers.dev/health
```

Sau đó đăng ký webhook với Zalo, trỏ về đường `/webhook` của Worker và
kèm đúng `WEBHOOK_SECRET` đã đặt ở bước 3:

```bash
curl -X POST "https://bot-api.zaloplatforms.com/bot$ZALO_BOT_TOKEN/setWebhook" \
  -H "content-type: application/json" \
  -d '{"url":"https://zalo-telegram-vault.<ten-cua-ban>.workers.dev/webhook","secret_token":"<WEBHOOK_SECRET-cua-ban>"}'
```

Zalo tự gửi một yêu cầu kiểm tra tới webhook ngay khi đăng ký và trả kết
quả trong trường `verification`, nên bạn biết ngay webhook có thông hay
không. Lưu ý lệnh trên chứa token trong địa chỉ: chỉ chạy trên máy của
bạn, đừng dán nguyên lệnh kèm token thật lên nơi công khai.

Cuối cùng, kiểm thử thật theo thứ tự này:

1. Nhắn `/huongdan` cho bot trên Zalo, bot phải trả danh sách lệnh.
2. Gửi một file nhỏ, bot trả `/view <ID>`, đồng thời file xuất hiện trong
   nhóm Telegram kèm chú thích chứa mã ID.
3. Gửi lại `/view <ID>`, bot trả file gốc trên Zalo.
4. Gửi `/tim` kèm một phần tên file và `/danhsach` để kiểm tra mục lục.
5. Gửi một tin nhắn chữ thường: bot im lặng, đó là đúng thiết kế.

Bản rút gọn trong bài đã được tôi chạy kiểm thử giả lập toàn bộ luồng
lưu file, lấy file, link ký số và trường hợp chữ ký sai trước khi đăng,
nhưng bạn vẫn nên kiểm thử thật với bot của mình vì giao diện và giới hạn
của Zalo, Telegram có thể thay đổi theo thời gian.

## Nâng cấp như bản đang vận hành thật

Bản cốt lõi ở trên đủ dùng cho file dưới 19MB. Bản tôi đang chạy thêm bốn
lớp nữa, bạn nên bổ sung dần khi nhu cầu lớn lên.

### Hàng đợi xử lý nền cho file lớn

Webhook phải trả lời Zalo nhanh, còn chuyển một file vài trăm MB thì lâu.
`ctx.waitUntil` chỉ cho Worker chạy thêm khoảng 30 giây sau khi đã trả
lời, không đủ cho file lớn. Giải pháp là đẩy việc lưu và lấy file qua
**Cloudflare Queue**: webhook chỉ ghi một công việc vào hàng đợi rồi trả
lời ngay, consumer của cùng Worker xử lý nền và tự báo kết quả về Zalo.

```bash
npx wrangler queues create zalo-forward
```

```jsonc
"queues": {
  "producers": [{ "binding": "FORWARD_QUEUE", "queue": "zalo-forward" }],
  "consumers": [{ "queue": "zalo-forward", "max_batch_size": 1, "max_retries": 2 }]
}
```

### Chia phần 19MB và ghép lại khi lấy file

Thay vì tải cả file vào bộ nhớ, Worker đọc luồng dữ liệu từ Zalo, gom đủ
19MB thì cắt thành một phần `ten-file.part001`, `part002`... và gửi từng
phần lên Telegram. Mỗi phần ghi lại `file_id` vào bản ghi KV. Nhờ vậy file
thường tới 500MB vẫn lưu được mà bộ nhớ Worker không phình theo dung
lượng file.

Khi lấy file, Worker mở đường `/d/<ID>/full` stream nối các phần từ
Telegram theo đúng thứ tự thành một file gốc duy nhất. Zalo tải địa chỉ
này qua `sendFile`. Nhưng `sendFile` bằng `file_url` chỉ nhận tối đa
20MB, và thực tế tôi đã thử: file ghép dung lượng lớn bị Zalo từ chối.
Khi đó bot không gửi từng phần nữa mà gửi **một link tải file đã ghép**,
hết hạn sau 7 ngày, gửi lại mã là tạo link mới. Người dùng bấm một link,
nhận đúng một file gốc.

Hai trường hợp đặc biệt cũng đã xử lý trong bản thật:

- Các phần chia sẵn gửi từng phần (`.part001`, `.part01.rar`, `.001`) từ
  cùng một người trong cùng một cuộc trò chuyện được gom chung một mã, kể
  cả khi gửi không đúng thứ tự. Riêng phần WinRAR `.part01.rar` không
  ghép thô vì sẽ hỏng kho nén, bot gửi từng phần để WinRAR hoặc 7-Zip tự
  giải nén.
- Định dạng lạ, không đuôi, hoặc nội dung không khớp đuôi file được gói
  vào một file `.zip` giữ nguyên file gốc bên trong trước khi gửi lên
  Telegram, tránh bị các nền tảng chặn hoặc đổi tên.

### Giới hạn trong nhóm Zalo

Trong nhóm, bot chỉ nhận được sự kiện khi được **@mention** hoặc khi ai đó
**reply vào tin của bot**, tin nhắn thường trong nhóm không tới được bot.
Đây là giới hạn phía Zalo, tính năng bot nhóm vẫn đang ở giai đoạn thử
nghiệm. Vì vậy đường đáng tin nhất là gửi thẳng cho bot trong chat riêng;
dùng trong nhóm thì nhớ @mention kèm file. Một kinh nghiệm nữa: thông
tin tin được reply không đáng tin cậy qua webhook, nên đừng thiết kế tính
năng sống còn dựa vào reply, hãy dựa vào mã ID người dùng gửi lại.

### Hạn mức gói miễn phí và lệnh /hanmuc

Gói miễn phí của Cloudflare đủ cho nhu cầu cá nhân, nhưng cần biết trần
của nó, tính chung cho cả tài khoản và đặt lại lúc 07:00 giờ Việt Nam:

| Hạng mục | Gói miễn phí mỗi ngày |
| --- | --- |
| Worker requests | 100.000 |
| KV đọc | 100.000 |
| KV ghi / xóa / liệt kê | 1.000 mỗi loại |
| Queue operations | 10.000 |

Nút thắt thực tế là **KV ghi**: mỗi lượt lưu file tốn khoảng 5-7 lần ghi
(chống trùng, bản ghi, mục lục, trạng thái...), nên trần 1.000 lần ghi
tương đương khoảng 150-200 file mỗi ngày. Bản thật có lệnh `/hanmuc` và
trang `/quota` đọc số liệu từ GraphQL Analytics API của Cloudflare bằng
một token chỉ đọc quyền Account Analytics, để biết mình đã dùng tới đâu
thay vì đoán. Khi thiết kế, hãy tiết kiệm lần ghi KV: đừng ghi nhật ký
vào KV cho mọi sự kiện, và đừng quét `KV.list` theo chu kỳ ngắn, vì liệt
kê cũng có trần riêng 1.000 lần mỗi ngày.

## Bảo mật và chuyện "lưu trữ lâu dài"

Vài điều cần nói rõ trước khi bạn giao file quan trọng cho hệ thống này:

- **Mã ID là chìa khóa.** Trong thiết kế hiện tại, ai biết mã 8 ký tự đều
  lấy được file, và ai có link tải ký số cũng tải được trong 7 ngày. Mã
  đủ dài để khó đoán mò, nhưng nếu kho file là riêng tư, hãy thêm danh
  sách người gửi được phép (allowlist theo mã người dùng Zalo) cho cả
  chiều lưu và chiều lấy, thay vì mở cho bất cứ ai gửi cũng lưu như bản
  của tôi.
- **Token là mật khẩu.** Token bot Zalo và Telegram chỉ nằm trong secret
  của Worker. Không đưa vào Git, không dán vào đoạn chat, không ghi log
  địa chỉ có chứa token. Lỡ lộ thì đổi token ngay ở Zalo Bot Creator và
  BotFather.
- **Mục lục nằm ở KV, file nằm ở Telegram.** Nếu mất KV, file vẫn còn
  trong nhóm Telegram kèm chú thích mã ID để dò lại bằng tay, nhưng bot
  mất khả năng tìm và ghép. Hãy sao lưu KV định kỳ, ít nhất là xuất danh
  sách bản ghi ra một nơi khác.
- **Telegram không cam kết lưu trữ.** Tài khoản bị khóa, nhóm bị xóa, bot
  bị thu hồi token hay chính sách nền tảng thay đổi đều có thể làm mất
  kho. File quan trọng cần thêm một bản ở ổ cứng, NAS hoặc dịch vụ lưu
  trữ thật sự. File nhạy cảm nên mã hóa thành `.zip` có mật khẩu hoặc
  `.7z` trước khi gửi cho bot, để nội dung trong nhóm Telegram chỉ là bản
  đã mã hóa.
- Chỉ lưu dữ liệu bạn có quyền lưu, và tôn trọng điều khoản của Zalo,
  Telegram và Cloudflare. Bot này là công cụ cá nhân, không phải cách
  lách giới hạn của nền tảng nào.

## Sự cố thường gặp

- **Bot im lặng khi nhắn chữ thường:** đúng thiết kế, chỉ lệnh và file mới
  được xử lý. Thử `/huongdan` để kiểm tra bot còn sống.
- **Gửi file trong nhóm mà bot không nhận:** bạn chưa @mention bot. Gửi
  thẳng trong chat riêng để kiểm chứng, rồi quay lại nhóm kèm @mention.
- **Webhook không nhận sự kiện:** kiểm tra lại `secret_token` khi đăng ký
  có khớp `WEBHOOK_SECRET` trong Worker không, địa chỉ webhook phải là
  HTTPS công khai, và xem trường `verification` trong kết quả
  `setWebhook`.
- **Lưu được nhưng lấy lại lỗi:** thường do phần file vượt trần tải ngược
  20MB của Telegram. Đó là lý do phải chia phần 19MB ngay từ đầu, file đã
  lưu nguyên cục trên 20MB thì chỉ còn cách tải tay trong nhóm Telegram.
- **Link tải báo hết hạn:** gửi lại mã `/view <ID>`, bot tạo link ký số
  mới. Link cũ hết hạn sau 7 ngày là chủ ý bảo mật.

## Kết luận

Ý tưởng của hệ thống này rất đơn giản: Zalo là nơi người dùng đã quen gửi
file, Telegram là kho chứa file không tốn phí vận hành, và một Cloudflare
Worker nhỏ đứng giữa làm cầu nối, giữ mục lục và mã lấy file. Cái khó
không nằm ở ý tưởng mà ở các giới hạn thật của từng nền tảng: link file
của Zalo hết hạn nhanh, Telegram nhận 50MB nhưng chỉ cho tải ngược 20MB,
`sendFile` của Zalo nhận `file_url` tối đa 20MB, KV miễn phí giới hạn số
lần ghi mỗi ngày. Nắm được bốn con số đó, phần còn lại chỉ là viết mã cẩn
thận và kiểm thử thật.

Nếu bạn dựng theo bài này, hãy bắt đầu bằng bản cốt lõi, dùng thử vài
ngày với file nhỏ, rồi mới thêm hàng đợi và chia phần file lớn. Và nhớ
giữ thêm một bản sao cho những file không thể mất.

## Tài liệu tham khảo

- [Webhook của Zalo Bot Platform](https://bot.zaloplatforms.com/en/docs/webhook/)
- [Đăng ký webhook bằng setWebhook](https://bot.zaloplatforms.com/en/docs/apis/setWebhook/)
- [Gửi file bằng sendFile](https://bot.zaloplatforms.com/en/docs/apis/sendFile/)
- [Hỏi đáp về bot Telegram, giới hạn file 50MB và 20MB](https://core.telegram.org/bots/faq)

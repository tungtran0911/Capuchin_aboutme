# Capuchin lạc lối — About page

Trang portfolio cá nhân dạng single-file HTML. Không cần build, không cần framework — chỉ cần đẩy lên hosting là chạy được.

## 📁 Cấu trúc

```
capuchin-portfolio/
├── index.html      ← trang chính (chứa toàn bộ HTML + CSS + JS)
└── README.md       ← file này
```

Tất cả nằm trong **1 file `index.html` duy nhất**. Nếu muốn sửa nội dung — mở nó bằng bất cứ editor nào (VS Code, Notepad, Sublime…) và edit trực tiếp.

---

## ✏️ Sửa nội dung trước khi deploy

Mở `index.html` và tìm các đoạn sau để cập nhật:

### 1. Cập nhật link mạng xã hội

Tìm phần `<!-- ================= PLATFORMS ================= -->`, các link đang để trống (`href="#"`). Thay bằng URL thật:

```html
<dt>Facebook</dt> <dd><a href="https://facebook.com/tên-của-bạn" rel="me">Capuchin lạc lối</a></dd>
<dt>X</dt>        <dd><a href="https://x.com/Capuchin_ll" rel="me">@Capuchin_ll</a></dd>
```

### 2. Đổi ảnh preview khi share link (OG image)

Ở phần `<head>`, tìm dòng:
```html
<meta property="og:image" content="...">
```
Nếu muốn có ảnh preview đẹp khi share link lên FB / X, thêm URL ảnh vào đây (kích thước 1200×630px là chuẩn).

### 3. Đổi favicon

Favicon hiện đang dùng một SVG chữ "C" tím. Nếu muốn dùng ảnh riêng, thay dòng `<link rel="icon">` bằng file .png / .ico của bạn.

---

## 🚀 Deploy — 3 lựa chọn, dễ nhất → mạnh nhất

### Cách 1 · GitHub Pages (miễn phí, dễ nhất)

1. Tạo repository mới trên GitHub, tên gì cũng được (ví dụ `capuchin-about`).
2. Upload cả 2 file `index.html` và `README.md` lên repo.
3. Vào **Settings → Pages**.
4. Ở phần **Source**, chọn branch `main` (hoặc `master`) và folder `/ (root)`.
5. Nhấn **Save**. Đợi ~1-2 phút.
6. GitHub sẽ hiện URL dạng: `https://tên-github.github.io/capuchin-about/`

Xong. Link đó là link web của bạn — copy về pin lên FB / X / Wattpad.

### Cách 2 · Netlify (drag & drop, không cần biết Git)

1. Vào [netlify.com](https://netlify.com) → đăng ký (có thể dùng GitHub / Google).
2. Ở dashboard, chọn tab **Sites**.
3. **Kéo thả cả folder `capuchin-portfolio`** vào ô "Drag and drop your site output folder here".
4. Netlify sẽ cho URL dạng: `https://tên-ngẫu-nhiên.netlify.app`
5. Vào **Site settings → Change site name** để đổi thành `capuchin-ll.netlify.app` chẳng hạn.

### Cách 3 · Vercel

1. Vào [vercel.com](https://vercel.com), login bằng GitHub.
2. Nhấn **Add New → Project**.
3. Import repo GitHub vừa tạo ở Cách 1.
4. Vercel tự deploy, cho URL dạng `capuchin-about.vercel.app`.

---

## 🎨 Muốn đổi màu / font?

### Đổi màu

Ở đầu file `index.html`, tìm block `:root { ... }` — đây là toàn bộ bảng màu:

```css
--bg: #0e0d13;         /* nền chính - đen tím */
--violet: #b39ce0;     /* tím Alp (ác mộng) */
--azure: #82b5db;      /* xanh Baku (mộng) */
--candle: #d4b06a;     /* vàng nến (hover / highlight) */
--blood: #8a3a3a;      /* đỏ máu (trạng thái "đã chết") */
```

Đổi giá trị hex ở đây là toàn trang tự đổi theo.

### Đổi font

Font đang dùng (từ Google Fonts):

- **Fraunces** — serif văn học, kiểu chữ nghiêng chính
- **Instrument Sans** — sans-serif hiện đại cho body
- **Caveat** — chữ tay cho tên "Capuchin" và các nét cá nhân

Muốn đổi thì thay `<link>` Google Fonts ở `<head>`, sau đó cập nhật `--serif`, `--sans`, `--script` trong `:root`.

---

## 🖼️ Muốn thêm ảnh minh hoạ cho Koun Rinya?

Tạo folder `assets/` cùng cấp với `index.html`, bỏ ảnh vào đó, rồi thêm `<img>` ở vị trí mong muốn — ví dụ ngay sau `<h2 class="dossier-name">`:

```html
<img src="assets/rinya.png" alt="Koun Rinya" 
     style="width: 100%; max-width: 400px; border: 1px solid var(--hairline); margin: 2rem 0;">
```

---

## 📝 Ghi chú

- Trang thiết kế responsive — hoạt động tốt trên cả desktop và mobile.
- Có respect `prefers-reduced-motion` — người bật giảm chuyển động sẽ thấy trang tĩnh.
- Font load từ Google Fonts nên cần internet để hiển thị đúng typography lần đầu.
- Không dùng framework, không có backend, không tracker — 100% static HTML.

---

*Made with 🖤 for Capuchin lạc lối.*

# Đưa website CN Legal lên GitHub Pages với tên miền cnlegal.vn

## Các file trong gói
- `index.html` — toàn bộ website
- `favicon.svg` — biểu tượng trên tab trình duyệt
- `CNAME` — chứa tên miền `cnlegal.vn` (GitHub dùng file này để gắn tên miền)
- `.nojekyll` — báo GitHub phục vụ file nguyên trạng, không xử lý qua Jekyll
- `robots.txt`, `sitemap.xml` — hỗ trợ Google lập chỉ mục

## Bước 1 — Tạo repository
1. Đăng nhập github.com → New repository.
2. Đặt tên, ví dụ `cnlegal-website`; chọn **Public** (GitHub Pages miễn phí yêu cầu repo công khai).
3. Bấm **Create repository**.

## Bước 2 — Tải file lên
1. Trong repo mới, bấm **Add file → Upload files**.
2. Giải nén gói, kéo **tất cả** file vào (kể cả `.nojekyll` và `CNAME`). Trên macOS, file bắt đầu bằng dấu chấm bị ẩn: nhấn `Cmd + Shift + .` trong Finder để hiện.
3. Bấm **Commit changes**.

## Bước 3 — Bật GitHub Pages
1. Repo → **Settings → Pages**.
2. Mục *Build and deployment*: Source = **Deploy from a branch**, Branch = **main**, thư mục **/(root)** → **Save**.
3. Mục *Custom domain*: nhập `cnlegal.vn` → **Save** (nếu đã có file CNAME thì ô này tự điền).

## Bước 4 — Cấu hình DNS tại nhà đăng ký tên miền (Mắt Bão, PA Việt Nam, Nhân Hòa, iNET…)
Vào trang quản lý DNS của `cnlegal.vn`, xóa các bản ghi A / CNAME cũ trỏ cho `@` và `www` (nếu có), rồi thêm:

| Loại | Tên (Host) | Giá trị |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA (không bắt buộc) | @ | 2606:50c0:8000::153 |
| AAAA (không bắt buộc) | @ | 2606:50c0:8001::153 |
| AAAA (không bắt buộc) | @ | 2606:50c0:8002::153 |
| AAAA (không bắt buộc) | @ | 2606:50c0:8003::153 |
| CNAME | www | `<tên-tài-khoản-github>.github.io` |

Thay `<tên-tài-khoản-github>` bằng tên tài khoản GitHub của bạn (không kèm tên repo). Khi đã có cả `@` và `www`, GitHub tự chuyển `www.cnlegal.vn` về `cnlegal.vn`.

## Bước 5 — Bật HTTPS
DNS thường cập nhật trong vài phút đến 24 giờ. Khi Settings → Pages báo DNS hợp lệ, tick **Enforce HTTPS**. GitHub tự cấp chứng chỉ SSL miễn phí; có thể mất thêm một lúc trước khi ô này bấm được.

## Bước 6 (khuyến nghị) — Xác minh tên miền
GitHub → ảnh đại diện → **Settings → Pages → Add a domain** → nhập `cnlegal.vn`, GitHub đưa một bản ghi TXT; thêm bản ghi đó vào DNS rồi bấm **Verify**. Việc này ngăn người khác chiếm tên miền nếu sau này bạn tắt trang.

## Cập nhật website sau này
Mở `index.html` trong repo → biểu tượng bút chì để sửa, hoặc Upload files để thay file mới → Commit. Trang tự cập nhật sau khoảng 1–2 phút.

## Lưu ý
- Không xóa file `CNAME`, nếu không tên miền sẽ bị gỡ khỏi trang.
- Kiểm tra DNS: `nslookup cnlegal.vn` phải trả về 4 địa chỉ 185.199.10x.153.
- Nguồn: tài liệu GitHub "Managing a custom domain for your GitHub Pages site" (docs.github.com).

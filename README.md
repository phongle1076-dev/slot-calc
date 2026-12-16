# Slot Calc — web app cho iPhone

Bản web của Slot Trading Calculator (1 slot = 1R = mức lỗ tối đa), cùng công thức với bản web gốc và app iOS.
Host thư mục này ở bất kỳ đâu có HTTPS, rồi thêm vào màn hình chính iPhone: app mở toàn màn hình, có icon riêng, chạy được khi không có mạng, và không bao giờ hết hạn.

## File

| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ app (giao diện + công thức) |
| `manifest.json` | Tên, icon, chế độ toàn màn hình khi thêm vào màn hình chính |
| `sw.js` | Service worker (đoạn script chạy nền): lưu cache để mở app khi không có mạng |
| `icon-180.png`, `icon-512.png` | Icon app |

## Host miễn phí bằng GitHub Pages (khoảng 5 phút)

1. Đăng nhập github.com, bấm **New repository**, đặt tên ví dụ `slot-calc`, chọn **Public**, rồi bấm **Create repository**.
2. Trong repo vừa tạo, bấm **uploading an existing file**, kéo cả 5 file ở trên vào, rồi bấm **Commit changes**.
3. Vào **Settings › Pages**. Ở mục **Source** chọn **Deploy from a branch**, branch **main**, thư mục **/ (root)**, rồi bấm **Save**.
4. Chờ 1–2 phút. Trang sẽ có địa chỉ dạng `https://<tên-github>.github.io/slot-calc/`.

Repo public nghĩa là ai có link cũng mở được công cụ, nhưng số liệu bạn nhập chỉ lưu trong trình duyệt trên máy bạn, không nằm trên GitHub.

## Thêm vào màn hình chính iPhone

1. Mở địa chỉ trên bằng **Safari**.
2. Bấm nút **Share** (ô vuông có mũi tên lên), rồi chọn **Add to Home Screen**.
3. Nếu thấy tuỳ chọn **Open as Web App**, giữ nó bật. Bấm **Add**.
4. Mở app từ icon **Slot Calc**: app chạy toàn màn hình, không có thanh địa chỉ.

Mở app một lần khi có mạng để nó lưu cache. Từ đó trở đi, không có mạng vẫn dùng được.

## Lưu ý

- Dữ liệu lưu bằng localStorage (bộ nhớ của trình duyệt) trên từng máy. Bản trên màn hình chính và bản mở trong tab Safari có bộ nhớ riêng, không dùng chung.
- Khi sửa app: upload đè file mới lên GitHub. Mở app lúc có mạng là sẽ tự lấy bản mới.

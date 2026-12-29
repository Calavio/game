# Góc chơi game

Các game nhỏ chạy trên trình duyệt, chơi bằng tay cầm hoặc bàn phím.

| Game | Thư mục |
|---|---|
| Đảo đá gạch | [da-gach](da-gach/) |
| Xếp vòng đá | [xep-vong](xep-vong/) |
| Đào vàng | [dao-vang](dao-vang/) |
| Nối ống nước | [ong-nuoc](ong-nuoc/) |
| Khoan dầu | [khoan-dau](khoan-dau/) |

## Thêm game mới

1. Tạo thư mục con, tên không dấu và không có khoảng trắng, bên trong có `index.html`.
2. Thêm một dòng vào mảng `GAMES` trong `index.html` ở thư mục gốc, và một dòng vào bảng trên.
3. Nếu game lưu dữ liệu bằng `localStorage`, đặt tên khóa riêng cho từng game, vì mọi game dùng chung một địa chỉ web (Đảo đá gạch dùng khóa `dagach`, Xếp vòng đá dùng `xepvong`, Đào vàng dùng `daovang`, Nối ống nước dùng `ongnuoc`, Khoan dầu dùng `khoandau` và chung quỹ tiền trong `daovang`).

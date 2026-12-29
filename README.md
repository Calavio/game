# Góc chơi game

## ▶ [Bấm vào đây để chơi](https://calavio.github.io/game/)

Các game nhỏ chạy trên trình duyệt, chơi bằng tay cầm hoặc bàn phím.

| Game | Bấm để chơi |
|---|---|
| Đảo đá gạch | [da-gach](https://calavio.github.io/game/da-gach/) |
| Xếp vòng đá | [xep-vong](https://calavio.github.io/game/xep-vong/) |
| Đào vàng | [dao-vang](https://calavio.github.io/game/dao-vang/) |
| Nối ống nước | [ong-nuoc](https://calavio.github.io/game/ong-nuoc/) |
| Khoan dầu | [khoan-dau](https://calavio.github.io/game/khoan-dau/) |
| Xây thành phố 3D | [thanh-pho](https://calavio.github.io/game/thanh-pho/) |

## Thêm game mới

1. Tạo thư mục con, tên không dấu và không có khoảng trắng, bên trong có `index.html`.
2. Thêm một dòng vào mảng `GAMES` trong `index.html` ở thư mục gốc, và một dòng vào bảng trên.
3. Nếu game lưu dữ liệu bằng `localStorage`, đặt tên khóa riêng cho từng game, vì mọi game dùng chung một địa chỉ web (Đảo đá gạch dùng khóa `dagach`, Xếp vòng đá dùng `xepvong`, Đào vàng dùng `daovang`, Nối ống nước dùng `ongnuoc`, Khoan dầu dùng `khoandau`, Xây thành phố dùng `thanhpho`, cả hai chung quỹ tiền trong `daovang`). Thêm khóa mới vào `SAVES` trong `index.html` để mục Sao lưu lưu cả game đó.

Xây thành phố 3D dùng [three.js](https://threejs.org) r160 (giấy phép MIT).

# Phiếu kết quả đo trang cũ

Họ tên: Tran Thien Thuat
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...
# Phiếu ghi số đo — S12-B01 (Góc Phím Chuột)

| Lúc đo (390 px) | `innerWidth` | Trang rộng (`scrollWidth`) | Ghi chú |
|---|---|---|---|
| Trang cũ, chưa có thẻ viewport | 980 | 980 px | Trang dựng ở 980 px rồi thu nhỏ còn khoảng 0,4 lần; chữ menu 14 px thu còn ~5,6 px, không thấy cuộn ngang nhưng quá nhỏ khó đọc. |
| Đã thêm thẻ viewport, còn Bố cục cũ | 512 | 512 px | Khung lọc 240 px và thẻ sản phẩm 200 px không co làm nhiều phần tử vượt mép phải 390 px. Nút "Thêm vào giỏ" cao 25 px, liên kết menu chữ 14 px nội tuyến bị bẻ dòng. |
| Sau khi làm xong bài | 390 | 390 px | Mọi phần tử xếp dọc một cột, ảnh co vừa khung (`max-width: 100%; height: auto;`), không còn phần tử nào vượt mép phải. |
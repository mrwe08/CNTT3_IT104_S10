# Phiếu kết quả kiểm

Họ tên: Nguyễn Thế Huy
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): chrome://version

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | lỗi web |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | lỗi web |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | trắng, vì `.footer-col h2` có độ ưu tiên 0-1-1 (1 lớp, 1 thẻ), trong khi `h1, h2, h3` chỉ có 0-0-1 (0 lớp, 1 thẻ); bộ chọn có nhiều lớp hơn thắng dù viết trước |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa (`#1f5f8b`), vì `h2` có 0-0-1 (0 lớp, 1 thẻ), bằng độ ưu tiên của `h2` trong quy tắc `h1, h2, h3`, nhưng quy tắc `h1, h2, h3` viết sau nên thắng và đặt màu xanh mưa |

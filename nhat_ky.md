# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Nguyễn Duy Minh Hà
Lớp: CNTT1

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở Thẻ Elements.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Câu hỏi thường gặp" | Giữ | Cùng cấp với mục "Đăng ký" | Script: mục "Dàn ý của trang khớp với đề" đạt |
| Tiêu đề của mục "Câu hỏi thường gặp" (`<h2>`) | Giữ | Cùng cấp với mục "Đăng ký", đặt sau mục "Đăng ký" và trước `<hr>` cuối trang | Script: mục "Dàn ý của trang khớp với đề" đạt |
| Ba tiêu đề câu hỏi con (`<h3>`) trong mục "Câu hỏi thường gặp" | Giữ | Nối tiếp cấp `h2` (không nhảy bậc), không dùng thẻ ngoài phạm vi Session 01 như `<details>`, `<summary>`, `<section>` | Script: các mục "Đúng một h1, cấp tiêu đề không nhảy bậc" và "Chỉ dùng thẻ đã học ở buổi này" đạt |
| Ba đoạn văn trả lời (`<p>`) dưới mỗi câu hỏi | Giữ | Dùng đúng thẻ đoạn văn cơ bản, không dùng CSS nội tuyến (`style`), mọi thẻ mở đều có thẻ đóng | Script: các mục "Thẻ mở nào cũng có thẻ đóng, đóng đúng thứ tự", "Không có CSS và JavaScript" và "Thẻ lồng nhau đúng quan hệ cha con" đạt (35/35 mục đạt) |
| Toàn bộ mục mở rộng đặt giữa mục "Đăng ký" và `<hr>` | Giữ | Không có đoạn nào vi phạm phạm vi Session 01 khi rà soát thủ công mã nguồn `starter/index.html` và chạy lại `kiem_tra.py` | Script: mục "Có đường kẻ ngang tách phần ghi chú cuối trang" và "Dòng ghi chú cuối trang là một đoạn văn" đạt; cần bổ sung thêm kết quả tự kiểm bằng trình kiểm W3C và thẻ Elements ở 390 px / 1280 px trước khi nộp |
## Câu lệnh đã gửi cho AI

(Dán nguyên văn câu lệnh bạn đã gửi cho AI vào đây.)
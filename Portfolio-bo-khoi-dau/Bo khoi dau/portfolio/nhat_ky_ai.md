# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

Mức AI: AI-2 cho phần B (khối Liên hệ, biểu mẫu, chân trang) và phần C (Nâng cao). Mỗi đoạn mã AI viết mà bạn đưa vào trang là một dòng.
Quyết định chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Bằng chứng là thông báo của script, của trình kiểm W3C, hoặc số đo ở một bề rộng cụ thể
(ví dụ "390 px: ô nhập rộng 316 px, cao 47,6 px"). Cần ít nhất 3 dòng, trong đó ít nhất 1 dòng Sửa hoặc Loại bỏ.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Cấu trúc `header`, `nav`, `main` và các thẻ section ban đầu | Giữ | Cấu trúc ngữ nghĩa có đủ phần đầu trang, điều hướng, nội dung chính và các vùng mục trong trang. | Script kiểm HTML tìm đúng `header.site-header`, `nav.main-nav`, `main` và các section có id. |
| Khối CSS cho liên hệ, biểu mẫu và nút gửi | Sửa | Mình điều chỉnh vùng chạm và kích thước ô để ô nhập, nút gửi và layout liên hệ khớp bản thiết kế hơn. | Theo kiểm tra mã: ô nhập cao 47,6 px, nút chính cao ít nhất 44 px và layout 390 px xếp dọc. |
| Khối hành trình và phần nâng cao | Giữ | Hành trình dùng danh sách dọc ở điện thoại và ba mốc ngang từ 1024 px, đúng yêu cầu phần nâng cao. | Các lớp `.journey`, `.journey-list`, `.journey-item` có trong HTML/CSS và bộ chọn media query đúng. |
| Mã của `project-card` | Sửa | Mình bỏ chiều rộng cố định và dùng Flexbox với `margin-top: auto` để nút dự án thẳng hàng. | 390, 768, 1024 và 1280 px đều được script ước lượng số thẻ trên một dòng. |

## Câu lệnh đã gửi AI
Tạo và hoàn thiện trang portfolio dựa trên bản bàn giao thiết kế đã cung cấp.

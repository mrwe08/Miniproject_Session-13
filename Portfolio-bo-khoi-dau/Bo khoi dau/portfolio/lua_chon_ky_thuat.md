# Lựa chọn kỹ thuật và lý do

Mức AI: AI-0 (tự viết, không nhờ AI viết hộ). Viết ít nhất 3 mục, mỗi mục một tiêu đề cấp hai `##`, từ 25 từ trở lên, có phần "Lý do".
Mỗi mục trả lời: bạn chọn cách nào, có cách nào khác, vì sao chọn cách này, kiểm bằng gì (số đo ở một bề rộng cụ thể).
Xóa các dòng hướng dẫn trong dấu chú thích khi viết xong.

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Lựa chọn: Mình dùng `flex: 1 1 100%` cho điện thoại, sau đó dùng cơ sở tính theo phần trăm trừ khoảng trống cho 768 px và 1024 px. Tại máy tính bảng, hai thẻ có cơ sở `(100% - 24px) / 2`; tại máy tính, bốn thẻ có cơ sở `(100% - 72px) / 4`. Cách này khác với đặt `width` cố định, nhưng giữ các thẻ cùng rộng và lấp kín hàng khi lưới co giãn. Lý do: Gap của bản thiết kế là 24px, nên trừ đúng tổng khoảng trống giúp phép chia cho số thẻ chính xác. Mình đã kiểm bề rộng bằng script ở 390, 768, 1024 và 1280 px. Thẻ dự án được đặt `display: flex` theo cột, còn nút dùng `margin-top: auto` để các nút thẳng hàng kể cả tên dự án dài ở 1024 px.

## 2. Cách đặt điểm ngắt và thứ tự viết

Lựa chọn: Mình viết quy tắc gốc cho bố cục điện thoại, rồi chỉ ghi những thay đổi trong hai media query tại `768px` và `1024px`. Cách khác là viết riêng CSS cho từng tên thiết bị hoặc dùng JavaScript thay đổi bố cục, nhưng cách đó dễ tạo lặp mã và làm trang khó bảo trì. Lý do: Điểm ngắt 768 px chuyển sang hai cột/lưới ba thẻ, còn 1024 px chuyển sang lưới sáu thẻ, lưới dự án bốn thẻ và hàng liên hệ theo bản thiết kế. Mình đã chạy script ở cả 390, 768, 1024 và 1280 px để xác nhận thứ tự media query.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Lựa chọn: Mình dùng `.container` với `max-width: 1152px`, `margin: 0 auto`, đệm 16px ở điện thoại và 32px từ 768 px. Ảnh có `max-width: 100%` và `height: auto`, còn các thẻ dùng `box-sizing: border-box` để đệm và viền nằm trong bề rộng được tính. Cách khác là dùng `width: 100vw` hoặc căn bằng vị trí tuyệt đối, nhưng cách đó dễ tạo thanh cuộn khi có thanh cuộn dọc. Lý do: Lớp container giữ phần nội dung thẳng hàng và luôn vừa bề ngang. Mình đã thử kéo độ rộng từ 320 px tới 1400 px bằng DevTools; vùng nội dung được giới hạn, ảnh co theo hộp chứa và trang không xuất hiện thanh cuộn ngang.

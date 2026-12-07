# Câu hỏi làm rõ gửi Defavico Travel

Trạng thái: **ĐÃ TRẢ LỜI 06/12/2026** (tech lead trả lời cả 15 câu).
Các câu được sắp theo mức ảnh hưởng đến phạm vi, chi phí và thời gian (cao → thấp).

## Trả lời (06/12/2026)

13/15 câu giữ nguyên giả định. Q-2 và Q-6 **khác giả định**, Q-8 xác nhận đã có sẵn.

| ID | Trả lời | So với giả định |
|---|---|---|
| Q-1 | 20 mục, chỉ bản tiếng Việt | Giữ |
| Q-2 | **Bên phát triển tự dịch EN/FR bằng AI, Defavico review và sửa sau** | **Đổi**: dịch thuật vào phạm vi bên phát triển |
| Q-3 | Mặc định tiếng Việt; thiếu bản dịch thì ẩn | Giữ |
| Q-4 | Dùng Strapi, nghiệm thu theo chức năng; bỏ ghim cột | Giữ |
| Q-5 | Bỏ các mục cũ theo thiết kế mới | Giữ |
| Q-6 | **Giá hiển thị bằng VNĐ** | **Đổi**: giả định cũ là EUR |
| Q-7 | Lưu 3 năm; Defavico cung cấp chính sách bảo mật | Giữ |
| Q-8 | Defavico cung cấp tên miền và quyền DNS, **đã có sẵn** | Giữ |
| Q-9 | Defavico chuyển DNS lúc go-live | Giữ |
| Q-10 | Hosting, ảnh, email đứng tên Defavico, tự trả phí (~€5–15/tháng) | Giữ |
| Q-11 | Dùng chung biểu mẫu và dãy mã TV, thêm trường loại dịch vụ | Giữ |
| Q-12 | Form Liên hệ lưu thành danh sách riêng và gửi email báo | Giữ |
| Q-13 | Dưới 10 người, đăng nhập email và mật khẩu | Giữ |
| Q-14 | Không có hạn chót cứng; một người duyệt | Giữ |
| Q-15 | Defavico cung cấp nội dung, ảnh, logo trước tuần nhập liệu | Giữ |

## Câu hỏi gốc

| ID | Câu hỏi | Vì sao cần hỏi | Ảnh hưởng | Giả định nếu chưa có trả lời |
|---|---|---|---|---|
| Q-1 | Catalogue có 26 tour (2 Luxury, 2 hành hương, EU001–EU022), còn báo giá ghi chuyển 20 tour/bài viết. Giai đoạn 1 cần đưa lên bao nhiêu tour và bao nhiêu bài cẩm nang? | Khối lượng nhập liệu, ảnh và lịch trình từng ngày | Chi phí, thời gian | 20 mục, chỉ bản tiếng Việt |
| Q-2 | Bản tiếng Anh và tiếng Pháp do ai cung cấp: Defavico gửi bản dịch đã duyệt, hay cần bên phát triển dịch (dịch máy rồi Defavico duyệt)? Có cần đủ 3 ngôn ngữ ngay khi ra mắt không? | Có thêm EN/FR thì khối lượng nội dung gấp ba | Chi phí, thời gian | Defavico cung cấp bản dịch, bên phát triển chỉ dựng cấu trúc 3 ngôn ngữ |
| Q-3 | Ngôn ngữ mặc định là tiếng Việt? Tour chưa có bản dịch thì ẩn ở trang EN/FR hay hiện bằng tiếng Việt? | Quy tắc hiển thị và SEO | Phạm vi | Mặc định tiếng Việt; thiếu bản dịch thì ẩn |
| Q-4 | Có đồng ý dùng CMS mã nguồn mở có sẵn (Strapi) cho trang quản trị, nghiệm thu theo **chức năng** (trang 26), thay vì làm giống từng pixel thiết kế trang 14–25 trên Angular + .NET? Bảng yêu cầu có bắt buộc ghim cột không? | Quyết định stack và khoảng 40–50% chi phí | Chi phí, thời gian | Đồng ý dùng Strapi; bỏ ghim cột |
| Q-5 | Website hiện tại có Passport, Shopping, Vận chuyển hàng hóa, đăng ký nhận tin, đánh giá khách hàng và phần đội ngũ, nhưng thiết kế mới không có. Bỏ hay giữ các mục này? | Phạm vi trang và collection | Phạm vi | Bỏ theo thiết kế |
| Q-6 | Giá tour hiển thị bằng đơn vị tiền nào (EUR hay VNĐ)? Mỗi tour chỉ một đơn vị tiền? | Mô hình dữ liệu giá | Phạm vi | Một đơn vị tiền cho mỗi tour, nhập theo từng tour |
| Q-7 | Dữ liệu khách để lại (yêu cầu tư vấn) được lưu bao lâu? Đã có chính sách bảo mật hoặc điều khoản trên web chưa, hay cần soạn mới? | GDPR | Phạm vi, rủi ro | Lưu 3 năm; Defavico cung cấp chính sách bảo mật |
| Q-8 | Email gửi đi từ tên miền nào (ví dụ `tuvan@defavico-travel.com`)? Ai quản lý DNS để cấu hình SPF/DKIM? Email báo yêu cầu mới gửi tới địa chỉ nào? | Email có vào hộp thư chính hay bị coi là spam | Thời gian | Defavico cung cấp tên miền và quyền DNS |
| Q-9 | Tên miền `defavico-travel.com` đang trỏ về đâu? Ngày dự kiến chuyển sang web mới? | Kế hoạch go-live, redirect | Thời gian | Defavico chuyển DNS lúc go-live |
| Q-10 | Hosting, lưu trữ ảnh và dịch vụ email đứng tên Defavico và Defavico tự trả phí hằng tháng? | Bàn giao, chi phí vận hành | Chi phí | Đúng như vậy, chi phí ước khoảng €5–15/tháng |
| Q-11 | Có cần một luồng riêng cho "Yêu cầu dịch vụ" (visa, thuê xe…) khác với yêu cầu tour, hay dùng chung một biểu mẫu và một dãy mã TV? | Số biểu mẫu và trạng thái | Phạm vi | Dùng chung, thêm trường loại dịch vụ |
| Q-12 | Lời nhắn gửi từ form Liên hệ có cần vào bảng yêu cầu tư vấn và có gửi email báo không? | Luồng xử lý | Phạm vi | Lưu thành danh sách riêng và gửi email báo |
| Q-13 | Tài khoản nhân viên khoảng bao nhiêu người? Có cần đăng nhập bằng Google hoặc Microsoft (SSO) không? | Phân quyền; SSO có thể phát sinh phí | Phạm vi | Dưới 10 người, đăng nhập bằng email và mật khẩu |
| Q-14 | Thời gian dự kiến ra mắt, ngân sách và người duyệt nghiệm thu bên Defavico? | Lập lịch | Thời gian | Không có hạn chót cứng; một người duyệt |
| Q-15 | Ai viết nội dung trang Giới thiệu, bảng giá thuê xe và logo đối tác? Có sẵn ảnh bản quyền cho từng tour chưa? | Chặn tiến độ nhập liệu | Thời gian | Defavico cung cấp trước tuần nhập liệu |

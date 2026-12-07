---
lang: vi-VN
cover-page:
  title: "Đề xuất triển khai Website & hệ thống quản trị tour"
  subtitle: "Defavico Travel"
  author: "Bao & Co."
  date: "05/12/2026"
  security: "BẢO MẬT"
  version: "0.1 (DRAFT)"
document-control:
  - version: "0.1"
    change_description: "Bản nháp đầu tiên, chờ duyệt nội bộ"
    changed_by: "BL"
    changed_date: "05/12/2026"
    approved_by: ""
    approved_date: ""
render-document-control: true
table-of-content: true
list-of-figures: false
list-of-tables: false
format:
  docx: {}
---

> **DRAFT. Tài liệu chưa có giá trị ràng buộc.** Mọi con số là ước tính dựa trên các giả định nêu trong tài liệu và phụ thuộc vào việc chốt phạm vi cuối cùng.

# Tóm tắt tổng quan

Defavico Travel là công ty du lịch thành lập tại Pháp năm 2018. Công ty tổ chức tour và dịch vụ mặt đất trên khắp châu Âu, với sáu dòng sản phẩm: Luxury Travel, Private Tour, Tour trọn gói, Tour hành hương, Cruise và MICE & Business.

**Vấn đề.** Website hiện tại chạy trên Wix và chỉ có tiếng Việt. Khách chưa thể lọc tour theo điểm đến, thời lượng hay mức giá. Yêu cầu tư vấn chưa có mã theo dõi, và nhân viên không có một nơi chung để ghi lại quá trình chăm sóc từng khách. Cập nhật tour, lịch trình hay bảng giá thuê xe đều phải sửa trực tiếp trên trình dựng trang.

**Giải pháp.** Bao & Co. xây dựng website mới theo đúng bộ thiết kế "Thiết kế website Defavico Travel, Giai đoạn 1", kèm hệ thống quản trị nội dung và yêu cầu tư vấn.

- Khách xem và lọc tour, đọc lịch trình từng ngày, rồi gửi yêu cầu tư vấn. Mỗi yêu cầu nhận một mã (ví dụ TV-042), khách nhận email xác nhận và bộ phận kinh doanh nhận email báo.
- Nhân viên tự cập nhật tour, dịch vụ, đối tác và cẩm nang, đồng thời theo dõi yêu cầu tư vấn trên bảng có lọc, xuất Excel và dashboard.
- Website có ba ngôn ngữ: **tiếng Việt, tiếng Anh, tiếng Pháp**.

Chúng tôi đề xuất dựng website bằng **Next.js** và phần quản trị bằng **Strapi**, một CMS mã nguồn mở. Cách này giữ nguyên trải nghiệm khách hàng như thiết kế, đồng thời giảm khoảng một nửa công sức so với tự viết toàn bộ trang quản trị bằng Angular và .NET.

- #1 Angular 21 + .NET (theo báo giá trước)
- #2 Next.js + Strapi *(đề xuất)*

**Chi phí triển khai dự kiến:** khoảng **138,6 triệu VNĐ**, nằm trong khoảng **117,8 – 187,2 triệu VNĐ** và đã gồm 20% dự phòng. **Thời gian:** khoảng 20 tuần. **Chi phí vận hành:** khoảng **€9/tháng**, Defavico trả trực tiếp cho nhà cung cấp.

# Bài toán & mục tiêu

**Hiện trạng**

- Website Wix hiện có trang chủ, giới thiệu, blog (3 bài) và danh sách dịch vụ, chỉ bằng tiếng Việt.
- Catalogue "European Travel Collection" có 26 hành trình (Luxury, hành hương, EU001–EU022) nhưng chưa có trên website dưới dạng tra cứu được.
- Yêu cầu tư vấn chưa có mã theo dõi, trạng thái hay lịch sử chăm sóc.

**Mục tiêu**

- Khách tìm được hành trình phù hợp và gửi yêu cầu tư vấn mà không phải nhập lại thông tin tour.
- Mỗi yêu cầu có mã, trạng thái và lịch sử trao đổi; bộ phận kinh doanh nắm được số yêu cầu theo ngày, theo tuần và theo dòng tour.
- Nhân viên tự cập nhật nội dung mà không cần lập trình viên.
- Phục vụ khách nói tiếng Việt, tiếng Anh và tiếng Pháp.

# Phạm vi dự án

**Phạm vi chức năng (tóm tắt)**

- **Website khách hàng (11 màn hình):**
  - trang chủ; danh mục tour có lọc theo dòng tour, điểm đến, thời lượng và mức giá;
  - chi tiết tour và lịch trình từng ngày;
  - yêu cầu tư vấn và màn xác nhận; email xác nhận gửi khách và email báo gửi kinh doanh;
  - dịch vụ hỗ trợ và bảng giá thuê xe;
  - cẩm nang và bài viết;
  - giới thiệu và liên hệ;
  - giao diện điện thoại và máy tính bảng.
- **Hệ thống quản trị (12 chức năng):**
  - đăng nhập;
  - dashboard yêu cầu tư vấn;
  - bảng theo dõi yêu cầu (lọc nhiều cột, sắp xếp, xuất Excel);
  - hồ sơ tư vấn và lịch sử chăm sóc;
  - danh mục tour; nhập và xuất bản tour; lịch trình từng ngày; cấu hình giá và thư viện ảnh;
  - dịch vụ và bảng giá thuê xe; đối tác và logo; cẩm nang và nội dung SEO;
  - tài khoản nhân viên với 3 vai trò (Admin, Quản lý Tour, Nhân viên CSKH).
- **Ba ngôn ngữ VI/EN/FR:**
  - đường dẫn theo ngôn ngữ, nút chuyển ngôn ngữ giữ nguyên trang đang xem;
  - nội dung nhập riêng cho từng ngôn ngữ trong trang quản trị;
  - email xác nhận gửi theo ngôn ngữ khách đang dùng.
- **SEO và chuyển đổi:**
  - trang hiển thị phía máy chủ, sitemap tự sinh, Open Graph, dữ liệu cấu trúc JSON-LD;
  - chuyển hướng 301 từ các đường dẫn Wix cũ;
  - nhập 20 tour/bài viết ban đầu.
- **Bàn giao:** triển khai máy chủ chính thức, mã nguồn, hướng dẫn quản trị, đào tạo nhân viên.

**Yêu cầu phi chức năng**

- **Quy mô:** khoảng 50.000 lượt xem/tháng, 100 yêu cầu tư vấn/tuần, dưới 10 tài khoản nhân viên.
- **Hiệu năng:** trang phục vụ qua bộ nhớ đệm và CDN; ảnh tự chuyển sang WebP theo nhiều kích thước.
- **Tính sẵn sàng:** một máy chủ; sao lưu cơ sở dữ liệu và ảnh hằng ngày, quy trình khôi phục được kiểm tra trước khi go-live.
- **Bảo mật & tuân thủ:**
  - máy chủ kiểm tra quyền ở mọi thao tác quản trị;
  - form công khai được chống spam và giới hạn tần suất;
  - HTTPS toàn bộ;
  - dữ liệu cá nhân lưu tại EU theo GDPR.
- **Khả năng tiếp cận:** giao diện dùng được trên điện thoại, máy tính bảng, máy tính, đáp ứng các tiêu chí cơ bản về nhãn, độ tương phản và bàn phím.

**Ngoài phạm vi (giai đoạn một)**

- Thanh toán trực tuyến, danh sách hành khách (manifest), danh sách phân phòng (rooming list), điều hành đoàn.
- Viết nội dung, dịch thuật, chụp ảnh.
- Nhập bản tiếng Anh/tiếng Pháp cho 20 mục nội dung ban đầu (nhân viên Defavico nhập sau đào tạo).
- Giao diện quản trị giống từng pixel bản thiết kế, tính năng ghim cột.
- Bảo trì và nâng cấp sau go-live.

# So sánh các phương án giải pháp

| Tiêu chí | Phương án 1: Angular 21 + .NET (báo giá trước) | Phương án 2: Next.js + Strapi (đề xuất) |
|---|---|---|
| Chi phí triển khai | Khoảng 1,8–2,2 lần phương án 2 (ước lượng thô) | Khoảng 138,6 triệu VNĐ (117,8 – 187,2 triệu) |
| Trang quản trị | Viết riêng 12 màn hình, giống thiết kế | Dùng Strapi, nghiệm thu theo chức năng ở trang 26 |
| Đăng nhập, phân quyền, đa ngôn ngữ | Tự xây dựng | Có sẵn trong Strapi và Next.js |
| Thời gian triển khai | Dài hơn | Khoảng 20 tuần |
| Bảo trì | Hai ngôn ngữ (TypeScript, C#) | Một ngôn ngữ (TypeScript); Strapi là CMS mã nguồn mở phổ biến nhất |
| Phiên bản nền tảng | .NET 8 đã hết hỗ trợ từ 11/2026, cần lên .NET 10 | Phiên bản hiện hành |
| **Phù hợp nhất với Defavico Travel** | Không | **Có** |

: {tbl-colwidths="[22,39,39]"}

Phương án 2 dồn công sức vào trải nghiệm khách hàng và luồng tư vấn, hai phần tạo ra doanh thu. Phần quản trị nội dung dùng một CMS đã được kiểm chứng. Đổi lại, trang quản trị dùng giao diện của Strapi chứ không giống từng pixel bản thiết kế, và bảng yêu cầu không có tính năng ghim cột. Chúng tôi đề nghị Defavico xác nhận hai điểm này (câu hỏi Q-4).

# Giải pháp đề xuất

## Vì sao chọn Strapi

- Có sẵn trang quản trị, phân quyền theo vai trò, đa ngôn ngữ, lưu nháp/xuất bản và thư viện ảnh.
- Mã nguồn mở, giấy phép MIT, không tính phí bản quyền. Hoạt động từ 2015, cộng đồng lớn, dễ tìm người bảo trì.
- Dữ liệu nằm trong cơ sở dữ liệu PostgreSQL của Defavico, không phụ thuộc dịch vụ đám mây của bên thứ ba.

## Kiến trúc tổng quan

![](../02-architecture/diagrams/overview.png){width=92%}

- **Mô hình triển khai:**
  - website (Next.js), trang quản trị (Strapi) và cơ sở dữ liệu chạy trên một máy chủ ảo tại châu Âu;
  - Cloudflare đứng phía trước để phân phối nội dung và cấp chứng chỉ HTTPS;
  - ảnh lưu trên Cloudflare R2; email gửi qua Brevo (nhà cung cấp tại EU).
- **Luồng yêu cầu tư vấn:**
  1. Khách gửi form; hệ thống kiểm tra dữ liệu và chống bot.
  2. Hệ thống tạo hồ sơ với mã TV kế tiếp và trạng thái "Mới tiếp nhận".
  3. Hệ thống gửi email xác nhận cho khách và email báo cho kinh doanh. Nếu gửi email lỗi, hồ sơ vẫn được lưu và lỗi được ghi lại để gửi lại.
- **Luồng cập nhật nội dung:** khi nhân viên bấm Xuất bản, website tự làm mới đúng các trang liên quan.

**Ghi chú**

- Bảo mật được áp dụng ở mọi lớp: HTTPS, kiểm tra quyền phía máy chủ, giới hạn tần suất trên form công khai, lọc nội dung bài viết khi hiển thị, kiểm tra loại và dung lượng file tải lên.
- Khi lượng truy cập tăng, có thể tách website và cơ sở dữ liệu ra máy chủ thứ hai mà không thay đổi mã nguồn.

## Tính năng chính

- **Tìm và lọc tour:** sáu dòng tour, lọc kết hợp, hai cách hiển thị giá ("Từ … / khách" hoặc "Báo giá theo yêu cầu").
- **Yêu cầu tư vấn:** form tự điền tên tour và dòng tour, mã TV, hai email tự động.
- **Theo dõi khách hàng:** bảng lọc nhiều cột, đổi trạng thái kèm ghi chú, lịch sử chăm sóc theo thời gian, xuất Excel, dashboard theo ngày và theo dòng tour.
- **Quản trị nội dung:** tour, lịch trình từng ngày, giá, thư viện ảnh, dịch vụ, bảng giá thuê xe, đối tác, cẩm nang với tiêu đề và mô tả SEO.
- **Ba ngôn ngữ:** nội dung và giao diện VI/EN/FR.

## Công nghệ sử dụng

| # | Lĩnh vực | Công nghệ | Lý do lựa chọn |
|:-:|---|---|---|
| 1 | Frontend | Next.js, Tailwind CSS, next-intl | Trang hiển thị phía máy chủ cho SEO; đa ngôn ngữ có sẵn |
| 2 | Quản trị nội dung | Strapi v5 Community | Trang quản trị, phân quyền, đa ngôn ngữ có sẵn; giấy phép MIT |
| 3 | Cơ sở dữ liệu | PostgreSQL | Dữ liệu quan hệ giữa tour, điểm đến, yêu cầu tư vấn |
| 4 | Compute | Một máy chủ ảo tại EU (Docker) | Đủ cho quy mô hiện tại, chi phí thấp, dữ liệu ở EU |
| 5 | Lưu trữ ảnh | Cloudflare R2 | Không tính phí băng thông tải ảnh |
| 6 | Edge / CDN | Cloudflare | Bộ nhớ đệm, HTTPS, chống bot (Turnstile) |
| 7 | Email | Brevo | Nhà cung cấp EU, gói miễn phí đủ cho lượng email hiện tại |
| 8 | Giám sát | Sentry, theo dõi uptime | Cảnh báo lỗi và sự cố |
| 9 | Quản lý mã nguồn & CI | GitHub, GitHub Actions | Kiểm tra tự động trước mỗi lần triển khai |

: {tbl-colwidths="[5,20,27,48]"}

## Tích hợp bên thứ ba

| # | Lĩnh vực | Nhà cung cấp | Ghi chú |
|:-:|---|---|---|
| 1 | Email giao dịch | Brevo | Cần cấu hình SPF/DKIM trên tên miền của Defavico |
| 2 | Bản đồ văn phòng | Google Maps (nhúng) | Không cần khóa API cho liên kết nhúng |
| 3 | Chống bot | Cloudflare Turnstile | Miễn phí |

: {tbl-colwidths="[5,13,22,60]"}

# Thời gian dự kiến & phân bổ nguồn lực

Dự án kéo dài khoảng **20 tuần** với một Tech Lead làm bán thời gian (khoảng 4 giờ/ngày). Thời gian này đã gồm 15 ngày làm việc chờ Defavico cung cấp nội dung và 10 ngày làm việc cho UAT. Hai việc nên làm sớm: chốt các câu hỏi Q-1, Q-2, Q-4 ở tuần đầu, và nhận nội dung đã duyệt trước tuần 4. Nếu Tech Lead làm toàn thời gian, phần xây dựng rút ngắn khoảng một nửa.

![](../04-estimates/gantt-phase.png){width=92%}

| # | Giai đoạn / milestone | Tính năng bàn giao | Nguồn lực (ngày công) | Thời gian dự kiến |
|:-:|---|---|:-:|:-:|
| 1 | Khởi động & nền tảng | Chốt phạm vi, mã nguồn, bộ giao diện, nền đa ngôn ngữ | 5,0 | Tuần 1–4 |
| 2 | CMS & mô hình nội dung | Strapi, các loại nội dung, 3 vai trò, ảnh, email | 4,4 | Tuần 2–6 |
| 3 | Website & tiếp nhận tư vấn | Toàn bộ trang khách, form tư vấn, mã TV, email | 14,8 | Tuần 6–15 |
| 4 | Quản trị khách hàng | Lịch sử chăm sóc, xuất Excel, dashboard, xem trước | 5,0 | Tuần 10–16 |
| 5 | SEO & chuyển nội dung | SEO, chuyển hướng URL cũ, nhập 20 mục | 5,4 | Tuần 1–13 |
| 6 | Kiểm thử, go-live & bàn giao | Kiểm thử tự động, bảo mật, máy chủ chính thức, UAT, đào tạo | 10,8 | Tuần 1–21 |
| | **Go-live** | Website chính thức trên tên miền Defavico | | Khoảng tuần 20–21 |

: {tbl-colwidths="[5,22,43,15,15]"}

**Ghi chú**

- Ngày công tính theo 8 giờ. Tổng là 362 giờ, tương đương khoảng 45 ngày công.
- Giai đoạn 5 và 6 bắt đầu từ tuần 1 vì có hai việc chạy song song từ đầu: chờ Defavico gửi nội dung, và điều phối dự án hằng tuần.
- Lịch tính theo tuần tương đối. Ngày cụ thể được xác định khi hai bên thống nhất ngày khởi động.

# Chi phí dự kiến

> Tất cả các con số là ước tính dựa trên các giả định đã nêu và tùy thuộc vào việc chốt phạm vi cuối cùng.
> Không nội dung nào trong đây là cam kết cho đến khi được phê duyệt.

## Đơn giá theo vai trò

| # | Vai trò | Đơn giá theo giờ (VNĐ) | Đơn giá theo ngày (VNĐ) | Ghi chú |
|:-:|---|:-:|:-:|---|
| 1 | Tech Lead | 319.149 | 2.553.191 | Một người đảm nhận kiến trúc, phát triển, kiểm thử và điều phối |

: {tbl-colwidths="[5,22,18,18,37]"}

## Chi phí triển khai & bàn giao dự án của Bao & Co. (một lần)

Số giờ đã giả định Tech Lead dùng công cụ AI hỗ trợ lập trình. Dự phòng 20% được ghi thành một dòng riêng.

| Giai đoạn | Nguồn lực (giờ) | Chi phí dự kiến (VNĐ) |
|---|:-:|:-:|
| Khởi động & nền tảng | 40 | 12.765.960 |
| CMS & mô hình nội dung | 35 | 11.170.215 |
| Website & tiếp nhận tư vấn | 118 | 37.659.582 |
| Quản trị khách hàng | 40 | 12.765.960 |
| SEO & chuyển nội dung | 43 | 13.723.407 |
| Kiểm thử, go-live & bàn giao | 86 | 27.446.814 |
| **Tạm tính (trước dự phòng)** | **362** | **115.531.938** |
| Dự phòng (20%) | n/a | 23.106.388 |
| **Tổng chi phí triển khai (dự kiến)** | | **138.638.326** |
| **Khoảng ước tính (đã gồm dự phòng)** | | **117,8 – 187,2 triệu** |

: {tbl-colwidths="[40,25,35]"}

Khoảng ước tính rộng vì còn ba điểm chưa chốt: Defavico có chấp nhận trang quản trị Strapi hay không (Q-4), cách xử lý nội dung tiếng Anh/tiếng Pháp (Q-2), và số lượng tour cần chuyển (Q-1).

**Đề xuất lịch thanh toán theo mốc** (tham khảo, chốt khi phạm vi được xác nhận):

| # | Đợt thanh toán | Tỷ lệ | Số tiền dự kiến (VNĐ) | Điều kiện |
|:-:|---|:-:|:-:|---|
| 1 | Ký hợp đồng | 20% | 27.727.665 | Chốt phạm vi |
| 2 | CMS & mô hình nội dung sẵn sàng | 15% | 20.795.749 | Demo trang quản trị |
| 3 | Hoàn thành tính năng | 30% | 41.591.498 | Demo toàn bộ |
| 4 | Bắt đầu UAT | 15% | 20.795.749 | Bàn giao môi trường UAT |
| 5 | Go-live & bàn giao | 20% | 27.727.665 | Go-live và đào tạo (*) |

: {tbl-colwidths="[5,30,10,20,35]"}

**(\*) Thanh toán trong vòng 7 (bảy) ngày kể từ khi hoàn thành và nghiệm thu bằng văn bản từng mốc.**

## Chi phí hạ tầng & hosting

***Lưu ý:** Bao & Co. không tính phí. Defavico Travel thanh toán trực tiếp cho các nhà cung cấp.*

### Chi phí thiết lập hạ tầng (một lần)

Việc thiết lập máy chủ, HTTPS, sao lưu, kiểm thử khôi phục và giám sát đã nằm trong chi phí triển khai ở trên. Không phát sinh chi phí riêng.

### Chi phí hosting & vận hành (định kỳ)

| Hạng mục | Dịch vụ | SKU / tier | Tối thiểu (EUR/tháng) | Dự kiến (EUR/tháng) | Cao (EUR/tháng) |
|---|---|---|:-:|:-:|:-:|
| Compute + cơ sở dữ liệu | Hetzner Cloud (EU) | CX23 staging / CX33 production | 5,99 | 8,99 | 17,98 (2 máy) |
| Lưu trữ ảnh & sao lưu | Cloudflare R2 | 10 GB miễn phí | 0 | 0 | ~0,45 |
| Edge / CDN / chống bot | Cloudflare | Gói miễn phí | 0 | 0 | 0 |
| Email | Brevo | Gói miễn phí, 300 email/ngày | 0 | 0 | 0 |
| Giám sát | Sentry, uptime | Gói miễn phí | 0 | 0 | 0 |
| **Tổng (hàng tháng)** |:<|:<| **~6** | **~9** | **~18,4** |
| **Tổng (hàng năm, ×12)** |:<|:<| ~72 | ~108 | ~221 |

: {tbl-colwidths="[18,20,25,11,11,15]"}

*Giả định: tối thiểu = máy chủ staging trong thời gian xây dựng; dự kiến = khoảng 50.000 lượt xem và 100 yêu cầu tư vấn mỗi tuần; cao = khoảng 250.000 lượt xem và 500 yêu cầu mỗi tuần. Máy chủ là khoản chi chính. Giá Hetzner lấy theo bảng giá điều chỉnh từ 15/06/2026 và sẽ được xác minh lại trước khi ký hợp đồng.*

*Chúng tôi chưa định giá phương án dùng AWS hoặc Azure. Với quy mô này, dịch vụ cơ sở dữ liệu và hosting được quản lý trên các nền tảng đó đắt hơn một máy chủ ảo nhiều lần. Chúng tôi sẽ báo giá riêng nếu Defavico yêu cầu.*

## Chi phí bên thứ ba & bản quyền

***Lưu ý:** Bao & Co. không tính phí.*

| Hạng mục | Mô tả | Chi phí hàng tháng |
|---|---|:-:|
| Email | Brevo, gói miễn phí; gói Starter chỉ cần khi vượt 300 email/ngày | 0 |
| CMS | Strapi Community (MIT); các gói Growth/Enterprise không cần cho giai đoạn 1 | 0 |
| Tên miền | defavico-travel.com, Defavico đang sở hữu | Không đổi |

: {tbl-colwidths="[20,64,16]"}

# Cơ cấu đội ngũ đề xuất

| # | Vai trò | Số lượng / mức phân bổ |
|:-:|---|---|
| 1 | Tech Lead (kiến trúc, phát triển, kiểm thử, điều phối) | 1 người, bán thời gian (khoảng 20 giờ/tuần) |

: {tbl-colwidths="[5,55,40]"}

Mô hình hợp tác: giá theo mốc sau khi chốt phạm vi. Một đầu mối duy nhất giúp quyết định nhanh và giữ chi phí thấp. Bù lại, lịch phụ thuộc vào một người, nên chúng tôi cập nhật tài liệu vận hành và kiểm thử tự động trong suốt dự án.

# Giả định, phụ thuộc & rủi ro

**Giả định**

- Defavico cung cấp nội dung, bản dịch tiếng Anh/tiếng Pháp, ảnh, giá công bố, logo đối tác và bảng giá thuê xe.
- Chuyển 20 mục nội dung (tour và bài viết) bản tiếng Việt.
- Mỗi tour dùng một đơn vị tiền; không quy đổi tỷ giá.
- Trang quản trị dùng Strapi và nghiệm thu theo danh sách chức năng ở trang 26 của bộ thiết kế.
- Yêu cầu tour và yêu cầu dịch vụ dùng chung dãy mã TV.
- Nội dung chưa có bản dịch được ẩn ở ngôn ngữ đó; ngôn ngữ mặc định là tiếng Việt.
- UAT kéo dài tối đa 2 tuần với một vòng góp ý tổng hợp.

**Phụ thuộc vào Defavico Travel**

- Trả lời các câu hỏi Q-1, Q-2, Q-4 trong tuần đầu.
- Nội dung đã duyệt trước tuần 4.
- Quyền quản lý DNS, địa chỉ email gửi đi và hộp thư nhận thông báo.
- Tài khoản máy chủ, Cloudflare và Brevo đứng tên Defavico.
- Chính sách bảo mật dữ liệu và thời hạn lưu dữ liệu khách hàng.
- Người duyệt UAT sẵn sàng trong cửa sổ UAT.

**Rủi ro chính & biện pháp giảm thiểu**

- **Defavico cần giao diện quản trị giống hệt bản thiết kế.** Biện pháp giảm thiểu: xác nhận trước khi ký (Q-4); nếu cần, báo giá thêm phần quản trị tùy biến.
- **Nội dung hoặc bản dịch đến muộn.** Biện pháp giảm thiểu: ra mắt tiếng Việt trước, bật tiếng Anh/tiếng Pháp theo từng mục khi có bản dịch.
- **Một người thực hiện.** Biện pháp giảm thiểu: thanh toán theo mốc, tài liệu vận hành và kiểm thử tự động được cập nhật liên tục.
- **Email xác nhận vào thư rác.** Biện pháp giảm thiểu: cấu hình SPF/DKIM sớm và kiểm thử trước go-live.

*Các hạng mục còn mở có thể làm thay đổi các con số này được liệt kê trong workbook làm rõ đính kèm, "[Bao & Co.] Defavico Travel Website Clarification Questions.xlsx".*

# Bước tiếp theo

- Buổi trình bày giải pháp giữa Bao & Co. và Defavico Travel.
- Trả lời 15 câu hỏi làm rõ, ưu tiên Q-1, Q-2 và Q-4.
- Xác nhận phạm vi, tiến độ và chi phí; chuẩn bị khởi động dự án.

# Phụ lục

- [Bao & Co.] Defavico Travel Website Clarification Questions.xlsx (15 câu hỏi làm rõ)
- [Bao & Co.] Defavico Travel Website Estimate Consolidated v1.xlsx (bảng WBS và chi phí chi tiết)

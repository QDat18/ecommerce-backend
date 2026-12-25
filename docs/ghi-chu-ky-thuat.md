# Ghi chú kỹ thuật

## Cấu hình bảo mật và môi trường demo

Sao chép `.env.example` thành `.env` và điền `JWT_SECRET` cùng `DB_PASSWORD` trước khi chạy backend. `JWT_SECRET` phải là khóa ngẫu nhiên Base64 có ít nhất 32 byte; ứng dụng không dùng khóa JWT mặc định và sẽ dừng khởi động nếu chưa cấu hình. Với PostgreSQL local trong Docker Compose, đặt thông tin kết nối theo database local đã tạo. Không commit `.env` hoặc khóa thật.

Khi sử dụng VNPay, đặt `VNPAY_TMN_CODE` và `VNPAY_HASH_SECRET` qua cấu hình môi trường. Backend không ghi secret hay dữ liệu ký VNPay ra log. Khóa từng nằm trong source hoặc log cần được thay mới ở nơi cấp khóa; cập nhật này không tự thay đổi khóa ở VNPay.

Thanh toán giả lập chỉ hoạt động khi có cả profile `demo` (`SPRING_PROFILES_ACTIVE=demo`) và `DEMO_PAYMENT_ENABLED=true`. Ngoài profile demo, kể cả cờ thanh toán được đặt true, API demo vẫn bị từ chối. Trong profile demo cờ mặc định true, có thể đặt false để tắt. Tài khoản admin chỉ được tự tạo trong profile này, với mật khẩu do `DEMO_ADMIN_PASSWORD` cung cấp; không có mật khẩu seed mặc định và không ghi đè tài khoản admin đã tồn tại. Môi trường bình thường không tự tạo tài khoản admin.

Access token và refresh token có trường `token_type` riêng. Token cũ chưa có trường này không được chấp nhận; người dùng cần đăng nhập lại sau cập nhật. API chỉ chấp nhận access token còn hạn, chưa bị thu hồi và có tài khoản đang hoạt động. Khi không kiểm tra được trạng thái thu hồi/tài khoản vì lỗi kho dữ liệu, request có token bị từ chối với 503. Refresh token chỉ dùng tại `/api/auth/refresh` trong body, không đặt làm Bearer token.

Toàn bộ API `/api/admin/emails` chỉ dành cho ADMIN. Customer/Product truyền danh tính đang đăng nhập vào service; USER chỉ đọc hồ sơ Customer của mình. Quyền CRUD sản phẩm vẫn dành cho ADMIN như trước.

## Retry email và toàn vẹn thanh toán voucher hóa đơn

Email gửi lỗi lần 1–4 được giữ `PENDING` với backoff 1, 2, 4, 8 phút; lần thứ 5 thành `FAILED` và không tự gửi lại. Worker cũng kết thúc dòng `PROCESSING` đã hết lease ở lần thứ 5 để không có lần gửi thứ 6. Changeset `v13-payment-integrity.xml` đưa thư legacy `FAILED` có attempts dưới 5 về `PENDING` và đổi `FAILED_PERMANENTLY` sang `FAILED`; khi bật SMTP sau migration, thư retry đến hạn có thể được gửi lại. Các trạng thái `SENT`, `SKIPPED`, `CANCELLED` được giữ nguyên.

Mỗi URL VNPay mới tạo một `vnpay_payment_attempt` lưu mã tham chiếu, merchant, số tiền chính xác và hạn 15 phút. Callback phải có chữ ký đúng, giao dịch đã phát hành, số tiền khớp cả attempt và đơn, merchant khớp, cả ResponseCode/TransactionStatus thành công và mã giao dịch VNPay hợp lệ/chưa được dùng. Đơn phải còn `CONFIRMED` và chưa thanh toán bằng giao dịch khác. Callback lặp cho cùng giao dịch thành công trả kết quả cũ; khóa Order và unique constraints ngăn ghi thanh toán lặp. URL cũ tạo trước migration không có attempt nên bị từ chối, cần tạo URL mới.

`VNPAY_RETURN_URL` mặc định trỏ backend `http://localhost:8080/api/payment/vnpay-return`; khi triển khai, đặt URL callback public đúng môi trường. Callback tới khi đơn đã hủy hoặc attempt hết hạn bị từ chối và không thay paidAt; nếu VNPay đã thu tiền, cần đối soát/hoàn tiền riêng. Đợt sửa này chưa triển khai IPN, truy vấn VNPay hoặc tự hoàn tiền và vẫn giữ luồng hiện tại duyệt `CONFIRMED` trước thanh toán.

Voucher được khóa theo bản ghi khi kiểm tra và tăng lượt dùng trong cùng transaction đặt hàng; request sau phải đọc quota đã được request trước commit. Nếu transaction đặt hàng rollback, lượt voucher cũng rollback. Version trên Voucher ngăn cập nhật quản trị cũ ghi đè quota vừa thay đổi. Thời điểm dùng voucher vẫn là lúc tạo đơn, chưa tự hoàn quota khi hủy đơn.

Template, font và ảnh con dấu hóa đơn đọc bằng classpath stream; PDF không còn phụ thuộc thư mục `src/main/resources` bên ngoài JAR. Font tiếng Việt được nạp từ bytes cho từng lần render, không đổi cấu hình FontFactory dùng chung giữa các request.

Kiểm thử PostgreSQL bổ sung chỉ chạy khi có `BUSINESS_TEST_DB_URL` trỏ tới **database test dùng riêng**, username `postgres`, password test `review-test-only`. `BusinessIntegrityPostgresTest` xóa dữ liệu test giữa các case, vì vậy không đặt biến này trỏ DB đang sử dụng. Không đặt biến thì suite này được skip, các unit/MVC tests vẫn chạy. Chạy `gradlew.bat test bootJar --offline` sau khi chuẩn bị DB test. `InvoiceJarSmoke` có thể chạy bằng Boot PropertiesLauncher với `loader.main=com.example.ecommerce.service.InvoiceJarSmoke` và `loader.path` trỏ thư mục test classes để kiểm tra tài nguyên nằm trong JAR mà không khởi động Spring/DB.

## Thông báo đơn hàng và email

Khi khách đặt hàng hoặc đơn chuyển sang `CONFIRMED`, `REJECTED`, `CANCELLED`, thông báo trong tài khoản và email chờ gửi được lưu cùng giao dịch của đơn. Email được gửi sau commit bằng worker bất đồng bộ; nếu SMTP tạm lỗi, worker thử lại theo lịch. Địa chỉ email tự sinh `@ecommerce.local` không được gửi đi.

Chạy `docker compose up -d postgres redis mailpit` để dùng SMTP local tại `localhost:1025`. Xem các email thử nghiệm trong Mailpit: [http://localhost:8025](http://localhost:8025). Với SMTP khác, cấu hình `MAIL_HOST`, `MAIL_PORT`, `MAIL_FROM`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_SMTP_AUTH`, `MAIL_SMTP_STARTTLS` qua biến môi trường; không lưu mật khẩu trong repository.

Người dùng đã đăng nhập xem `GET /api/notifications?page=0&size=12`, số chưa đọc qua `GET /api/notifications/unread-count`, và đánh dấu đã đọc bằng `PATCH /api/notifications/{id}/read`. Các API chỉ trả thông báo thuộc tài khoản hiện tại.

## Cấu trúc sau refactor

API đơn hàng nằm trong `OrderController`; API hóa đơn trong `InvoiceController`; API demo/VNPay trong `PaymentController`. Các đường dẫn, tham số, quyền và phản hồi giữ nguyên. `ReportController` gọi `ReportService`, SQL báo cáo nằm trong `ReportRepository`.

`InvoiceServiceImpl` nạp dữ liệu/kiểm quyền; `InvoiceHtmlRenderer` dựng HTML, `InvoicePdfRenderer` tạo PDF. `NotificationEmailComposer` dựng MIME và đính kèm PDF; `EmailOutboxWorker` giữ điều phối gửi và retry. `OrderNotificationContent` và `AbandonedCartEmailTemplate` dựng nội dung. Các renderer nằm trong `service/render`.

Luồng tạo đơn và callback được chia thành helper private, vẫn dùng transaction public method hiện có. Không thay cách tính tiền, rounding, state machine hoặc thời điểm tiêu lượt voucher. Chi tiết và kết quả kiểm thử nằm ở SUMMARY mục20. Bộ PostgreSQL opt-in hiện có14 test; chỉ dùng BUSINESS_TEST_DB_URL với database test riêng vì dữ liệu được xóa giữa các case.

## Nhập sản phẩm từ CSV

`POST /api/products/import` nhận `multipart/form-data` với trường `file` (tối đa 50 MB). Cần Bearer token của `ADMIN` hoặc `PRODUCT_OWNER`.

File UTF-8 có header `name,price,stock,status`. Mỗi bản ghi cần đủ bốn cột; để trống `status` sẽ được gán `ACTIVE`. Có thể dùng dấu ngoặc kép để bao tên chứa dấu phẩy, dấu ngoặc kép hoặc ký tự xuống dòng.

```csv
name,price,stock,status
"Ao, xanh",12.50,3,ACTIVE
Giay,25.00,0,
```

```bash
curl -X POST http://localhost:8080/api/products/import -H "Authorization: Bearer <token>" -F "file=@products.csv"
```

Phản hồi thành công: `{"total":2,"success":2,"failed":0}`. Bản ghi sai dữ liệu được bỏ qua và tính vào `failed`. File rỗng, header sai hoặc cú pháp CSV hỏng trả về 400 và hủy cả lần nhập.

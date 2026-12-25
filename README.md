# Backend thương mại điện tử

REST API cho một cửa hàng trực tuyến, làm trong kỳ thực tập Java tại FPT IS (09 – 11/2026). Phần được chăm nhất là luồng đặt hàng và thanh toán: tiền, tồn kho, voucher và email phải khớp nhau kể cả khi có lỗi giữa chừng.

## Chức năng

- Đăng ký, đăng nhập với access token và refresh token, phân quyền theo vai trò
- Sản phẩm, danh mục và ảnh, nhập sản phẩm từ CSV
- Giỏ hàng, đặt hàng, duyệt đơn, voucher
- Thanh toán VNPay và một cổng giả lập để demo
- Hóa đơn PDF tiếng Việt gửi kèm email
- Báo cáo doanh thu

## Vài quyết định kỹ thuật

- **Email không làm hỏng đơn hàng.** Email chờ gửi được lưu cùng giao dịch của đơn, một worker gửi sau khi commit và thử lại tối đa 5 lần.
- **Callback VNPay được kiểm tra kỹ.** Chữ ký, mã tham chiếu, merchant và số tiền đều phải khớp với lần thanh toán đã phát hành.
- **Voucher không bị dùng quá số lượt.** Bản ghi được khóa trong cùng giao dịch đặt hàng. Đơn bị hủy giữa chừng thì lượt dùng cũng được trả lại.
- **Không có khóa mặc định.** Thiếu `JWT_SECRET` thì ứng dụng dừng ngay khi khởi động.

Chi tiết từng phần nằm trong [ghi chú kỹ thuật](docs/ghi-chu-ky-thuat.md).

## Công nghệ

Java 21, Spring Boot 3.5, PostgreSQL, Redis, Liquibase, JasperReports, OpenPDF, Cloudinary, springdoc OpenAPI.

## Chạy trên máy

Cần JDK 21 và Docker.

```bash
git clone https://github.com/QDat18/ecommerce-backend.git
cd ecommerce-backend
cp .env.example .env
```

Điền `JWT_SECRET` (chuỗi Base64 ngẫu nhiên, ít nhất 32 byte) và `DB_PASSWORD` vào `.env`, rồi chạy:

```bash
docker compose -f docker-compose.yml -f docker-compose.fe.yml up -d postgres redis mailpit
./gradlew bootRun
```

API chạy ở cổng 8080. Email thử nghiệm xem tại `http://localhost:8025`.

Để dùng thanh toán giả lập, bật profile `demo` bằng `SPRING_PROFILES_ACTIVE=demo`.

## Kiểm thử

```bash
./gradlew test
```

Nhóm test PostgreSQL chỉ chạy khi có `BUSINESS_TEST_DB_URL`. Nhóm này xóa dữ liệu giữa các lần chạy, vì vậy hãy trỏ vào một database riêng.

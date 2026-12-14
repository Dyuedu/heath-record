# Health Record

**Ứng dụng quản lý hồ sơ sức khỏe cá nhân và gia đình** được xây dựng bằng Flutter và Spring Boot.

Người dùng có thể quản lý nhiều hồ sơ trong cùng một tài khoản, gửi yêu cầu đặt lịch với bác sĩ và xem lại từng lần khám theo dòng thời gian. Bác sĩ có giao diện riêng để duyệt lịch, tra cứu hồ sơ và ghi nhận kết quả khám.

## Từ đặt lịch đến xem kết quả

```mermaid
sequenceDiagram
    participant P as Người dùng
    participant A as Health Record
    participant D as Bác sĩ
    P->>A: Chọn hồ sơ và gửi yêu cầu đặt lịch
    D->>A: Xem lịch và duyệt yêu cầu
    A-->>P: Cập nhật trạng thái lịch hẹn
    D->>A: Ghi nhận kết quả sau buổi khám
    P->>A: Mở dòng thời gian của hồ sơ
    A-->>P: Hiển thị chi tiết từng lần khám
```

| Vai trò | Chức năng |
| --- | --- |
| Người dùng | Tạo hồ sơ cá nhân và người thân, xử lý yêu cầu liên kết hồ sơ, đặt lịch và xem lịch sử khám. |
| Bác sĩ | Xem lịch làm việc, phản hồi yêu cầu đặt hẹn, tìm hồ sơ người bệnh và tạo bản ghi khám. |
| Quản trị viên | Duyệt tài khoản, quản lý người dùng, bệnh viện và nhãn phân loại, xem thống kê. |

Khi nhận yêu cầu liên kết hồ sơ, người nhận có thể đồng ý hoặc từ chối. Người gửi có thể xem các yêu cầu đã gửi và hủy yêu cầu đang chờ. Xem [API liên kết hồ sơ](backend/src/main/java/backend/controller/LinkRequestController.java).

## Kiến trúc và mã nguồn

| Thành phần | Công nghệ và nhiệm vụ |
| --- | --- |
| [Ứng dụng Flutter](mobile/lib/) | Provider quản lý trạng thái, Dio gọi REST API, Flutter Secure Storage lưu token và STOMP nhận thông báo qua WebSocket. |
| [Backend](backend/src/main/java/backend/) | Java 17, Spring Boot 3.4.3, Spring Security và JWT xác thực người dùng. Spring Data JPA truy cập PostgreSQL. |
| PostgreSQL và Redis | PostgreSQL lưu hồ sơ và lịch hẹn. Redis hỗ trợ kiểm tra token đã bị thu hồi khi đăng xuất. |
| Cloudinary và SMTP | Tải tệp lên Cloudinary, gửi email xác thực và kích hoạt tài khoản. |

Để theo dõi luồng đặt lịch, bắt đầu từ [mã gọi API trong Flutter](mobile/lib/data/repositories/impl/appointment_repository_imp.dart), sau đó xem [AppointmentController](backend/src/main/java/backend/controller/AppointmentController.java) và [các service nghiệp vụ](backend/src/main/java/backend/service/).

## Chạy trên máy cá nhân

Tên repository trên GitHub là `heath-record`. Lệnh sau đặt tên thư mục trên máy là `health-record`.

```sh
git clone https://github.com/Dyuedu/heath-record.git health-record
cd health-record
```

Chuẩn bị JDK 17, PostgreSQL, Redis, Flutter có Dart tương thích với `^3.10.0` và Android Emulator. Các lệnh bên dưới sử dụng PowerShell tại thư mục gốc của repo.

### 1. Khởi động cơ sở dữ liệu

Chạy PostgreSQL trên cổng `5432` và Redis trên cổng `6379`. Tạo một cơ sở dữ liệu riêng cho môi trường phát triển bằng lệnh SQL sau:

```sql
CREATE DATABASE health_record;
```

Theo [cấu hình Spring Boot](backend/src/main/resources/application.properties), Hibernate cập nhật schema khi khởi động và Spring chạy [data.sql](backend/src/main/resources/data.sql) để khởi tạo các vai trò. Dùng dữ liệu giả lập khi thử nghiệm.

### 2. Cấu hình và chạy API

Trong terminal thứ nhất, tạo file `backend/.env` và thay các giá trị mẫu bằng cấu hình của bạn.

```dotenv
DB_USERNAME=your_postgres_user
DB_PASSWORD=your_postgres_password
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_key
CLOUDINARY_API_SECRET=your_cloudinary_secret
MAIL_USERNAME=your_smtp_user
MAIL_PASSWORD=your_smtp_password
API_BASE_URL=http://localhost:8081
```

Backend dùng `API_BASE_URL` để tạo liên kết kích hoạt tài khoản bác sĩ. Nếu mở email trên điện thoại, dùng địa chỉ máy chủ mà điện thoại truy cập được.

Đặt khóa ký JWT riêng cho phiên chạy local. Lệnh sau tạo 32 byte ngẫu nhiên và mã hóa Base64 theo định dạng mà [JWTService](backend/src/main/java/backend/service/JWTService.java) sử dụng.

```powershell
cd backend
$key = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($key)
$rng.Dispose()
$env:APPLICATION_SECURITY_JWT_SECRETKEY = [Convert]::ToBase64String($key)
.\mvnw.cmd spring-boot:run
```

API lắng nghe tại `http://localhost:8081`. Khi tạo khóa mới, bạn cần đăng nhập lại để nhận token mới.

### 3. Kết nối ứng dụng Flutter

Trong terminal thứ hai, tạo file `mobile/.env` với nội dung sau cho Android Emulator:

```dotenv
API_BASE_URL=http://10.0.2.2:8081
```

Ứng dụng [đọc file này khi khởi động](mobile/lib/main.dart). Các repository đã thêm tiền tố `/api` vào từng đường dẫn. Chỉ đặt địa chỉ máy chủ và cổng trong `API_BASE_URL`. File này được đóng gói cùng ứng dụng, vì vậy hãy giữ toàn bộ khóa dịch vụ ở backend.

**Thông báo thời gian thực** dùng địa chỉ riêng. Trong [notification_viewmodel.dart](mobile/lib/viewmodels/notification_viewmodel.dart), đổi `wsUrl` thành `ws://10.0.2.2:8081/ws-notifications` khi dùng Android Emulator. Với điện thoại thật, thay `10.0.2.2` ở cả hai địa chỉ bằng IP của máy chạy API trên cùng mạng LAN.

```powershell
cd mobile
flutter pub get
flutter run
```

## Kiểm tra sau khi cài đặt

1. Đăng nhập bằng hai tài khoản thử nghiệm có vai trò người dùng và bác sĩ.
2. Từ tài khoản người dùng, chọn hồ sơ và gửi yêu cầu đặt lịch. Kiểm tra yêu cầu xuất hiện trong danh sách chờ của bác sĩ.
3. Duyệt yêu cầu từ tài khoản bác sĩ, sau đó kiểm tra trạng thái lịch hẹn và thông báo ở ứng dụng người dùng.
4. Tạo bản ghi khám thử và kiểm tra bản ghi xuất hiện đúng hồ sơ trên dòng thời gian.

[Kiểm thử backend](backend/src/test/java/backend/BackendApplicationTests.java) hiện kiểm tra Spring context với H2. Chạy `.\mvnw.cmd test` trong `backend`. Với Flutter, chạy `flutter analyze` trong `mobile`. [Widget test hiện có](mobile/test/widget_test.dart) vẫn là ví dụ bộ đếm mặc định của Flutter và chưa kiểm tra quy trình đặt lịch.
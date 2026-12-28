# Build APK chỉ bằng điện thoại qua GitHub Actions

## Cấu hình build
- JDK 17
- Gradle 8.2.1
- Android Gradle Plugin 8.2.2
- Android SDK Platform 34 / Build Tools 34.0.0
- APK đầu ra: `app/build/outputs/apk/debug/app-debug.apk`

## Các bước thực hiện trên điện thoại
1. Đăng nhập hoặc tạo tài khoản tại https://github.com.
2. Tạo repository mới, ví dụ `GenshinAutoFarmVN`; có thể chọn Private.
3. Giải nén ZIP dự án trên điện thoại bằng ứng dụng quản lý tệp. Mở repository trên GitHub bằng trình duyệt ở chế độ Trang web cho máy tính.
4. Tải các tệp và thư mục bên trong `GenshinAutoFarmVN` lên repository, giữ nguyên cấu trúc (đặc biệt `.github/workflows/build-apk.yml`). Không tải cả thư mục bọc bên ngoài làm cấp thư mục dư.
5. Mở tab Actions của repository. Chọn workflow `Build Android APK`, bấm `Run workflow` nếu workflow chưa tự chạy.
6. Chờ job hoàn tất màu xanh. Mở lần chạy đó, kéo xuống Artifacts và tải `GenshinAutoFarmVN-debug-apk`.
7. Giải nén artifact ZIP để lấy `app-debug.apk`, sau đó mở APK trên OPPO A58 để cài. Nếu Android hỏi, cho phép trình duyệt/quản lý tệp cài ứng dụng không rõ nguồn gốc.

## Lưu ý
- Workflow này chỉ biên dịch mã nguồn hiện có thành APK debug; không tự thêm chức năng bot điều khiển game.
- Ứng dụng hiện là công cụ theo dõi thủ công và mở bản đồ HoYoLAB theo README của dự án.
- Không đưa mật khẩu, token hoặc khóa tài khoản vào repository hay mã nguồn.
- APK debug phù hợp thử nghiệm cá nhân, chưa phải bản phát hành ký số để phân phối rộng.

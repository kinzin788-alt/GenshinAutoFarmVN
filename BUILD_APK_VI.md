# Cách tạo APK để cài trên OPPO A58

## Yêu cầu
- Android Studio (phiên bản hỗ trợ Android Gradle Plugin 8.2.2)
- JDK 17
- Kết nối Internet lần đầu để Gradle tải plugin và thư viện cần thiết

## Tạo APK
1. Giải nén thư mục `GenshinAutoFarmVN`.
2. Mở Android Studio > Open > chọn thư mục `GenshinAutoFarmVN`.
3. Chờ Gradle Sync hoàn tất.
4. Chọn Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug nằm tại `app/build/outputs/apk/debug/app-debug.apk`.
6. Chép APK sang OPPO A58, cho phép cài ứng dụng từ nguồn bạn dùng nếu Android hỏi, rồi cài đặt.

## Cấu hình dự án
- applicationId: `vn.genfarm.app`
- minSdk: 26 (Android 8.0 trở lên)
- targetSdk: 32
- compileSdk: 34
- versionName: 0.2
- JDK: 17

## Giới hạn
Đây là ứng dụng theo dõi tiến độ do người dùng tự đánh dấu và mở bản đồ HoYoLAB. Nó không tự thao tác trong Genshin Impact, không tự nhặt Thần Đồng/mở rương/nhận nhiệm vụ và không đồng bộ tiến độ với tài khoản game.

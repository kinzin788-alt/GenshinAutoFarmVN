# Genshin Auto Farm VN v0.2 (Android source)

## Thiết bị mục tiêu
- OPPO A58, Android 12, RAM 8 GB (cấu hình mục tiêu; chưa kiểm thử trên thiết bị thật).
- Không yêu cầu root.

## Bốn mục theo dõi
1. Thu thập Thần Đồng (đánh dấu thủ công theo vùng).
2. Chạy nhiệm vụ (danh sách loại nhiệm vụ).
3. Nhiệm vụ ủy thác (đánh dấu các ủy thác và nhận thưởng).
4. Mở rương (đánh dấu theo loại rương).

## Bản đồ HoYoLAB
Trang chủ có nút mở Teyvat Interactive Map chính thức trong WebView. Ứng dụng cần quyền Internet. Việc đăng nhập, cookie, tương thích WebView và ngôn ngữ phụ thuộc HoYoLAB/Android WebView. Nếu bản đồ không tải được, hãy mở trực tiếp: https://act.hoyolab.com/ys/app/interactive-map/index.html

HoYoLAB mô tả bản đồ có các ghim tài nguyên/điểm mục tiêu và tính năng My Pins, tuyến đường. Ứng dụng này không lấy dữ liệu nội bộ hay API riêng của HoYoLAB; người dùng tự đánh dấu tiến độ trong app. Tiến độ của app không tự đồng bộ với trạng thái trong game.

## Giới hạn
Đây là công cụ lập kế hoạch/theo dõi. Không tự điều khiển Genshin, không tự hoàn thành nhiệm vụ, thu thập Thần Đồng hoặc mở rương, không tạo vật phẩm và không can thiệp bộ nhớ/APK/game client. Khi Genshin đóng, game không tiếp tục mô phỏng hoạt động farm.

## Build APK
Mở thư mục dự án bằng Android Studio (bản hỗ trợ Android Gradle Plugin trong build.gradle.kts), đồng bộ Gradle, sau đó chọn Build > Build Bundle(s) / APK(s) > Build APK(s).

- namespace/applicationId: vn.genfarm.app
- minSdk: 26
- targetSdk: 32
- compileSdk: 34
- versionName: 0.2

APK chưa được build hoặc kiểm thử trong môi trường tạo mã nguồn này.

## Build APK bằng điện thoại
Xem `BUILD_APK_PHONE_VI.md` để tải mã nguồn lên GitHub và dùng GitHub Actions biên dịch APK mà không cần cài Android SDK/Gradle trên điện thoại.

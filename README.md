# Auto Fishing (Clash of Critters - Cuộc Thi Câu Cá)

## Cấu trúc
    app/src/main/java/com/autofishing/bot/
      MainActivity.kt             giao diện chính
      FloatingControlService.kt   bảng điều khiển nổi
      ScreenCaptureManager.kt     đọc màn hình
      GameScreenDetector.kt       nhận diện trạng thái
      FishingAutomationEngine.kt  máy trạng thái
      AccessibilityController.kt  thao tác chạm
      BotData.kt                  BotSettings, StatisticsManager
    .github/workflows/build.yml   tự build APK trên GitHub

## Tạo APK
Cách 1 (GitHub): tạo repository, đưa toàn bộ nội dung thư mục này lên (gồm cả .github),
mở tab Actions > Build APK > Run workflow, tải "AutoFishing-APK" ở cuối trang, giải nén.

Cách 2 (Android Studio): Open thư mục này, chờ Gradle sync (Gradle 8.7, JDK 17),
chọn Build Variant "release", Build > Build APK(s).
File nằm tại app/build/outputs/apk/release/app-release.apk

APK ký bằng khóa debug: nếu bản build mới báo không cài đè được, hãy gỡ bản cũ.

## Cài và dùng
1. Mở file APK trên điện thoại, cho phép "Cài ứng dụng không xác định".
2. Trong app: cấp quyền hiển thị nổi, rồi bật Trợ năng > Auto Fishing.
   Android 13+: nếu Trợ năng bị mờ, vào Cài đặt > Ứng dụng > Auto Fishing > ⋮ > Cho phép cài đặt bị hạn chế.
3. Bấm START BOT, chọn chia sẻ TOÀN BỘ màn hình.
4. Mở game đến màn hình câu cá, chọn hệ số mồi, rồi bấm ▶ trên bảng nổi.
   ⏸ tạm dừng, ⛔ dừng hẳn. Đặt bảng nổi xa nút câu và thanh kéo.

## Hiệu chỉnh
- Không nhận ra nút: chỉnh "vùng nút". Không kéo: chỉnh "vùng thanh kéo".
- Kéo bị trễ: tăng "bù độ trễ"; bấm sớm: giảm.

# VoiceMorph AI (Android + Shizuku)

Ứng dụng đổi giọng nói **Nam ↔ Nữ** theo thời gian thực (Pitch Shifting + Formant Tilt) có **bong bóng nổi (Floating Overlay)** để dùng đè lên Messenger, Zalo, Liên Quân và tích hợp **Shizuku**.

## Cách tự động build ra file `.apk` trên GitHub (không cần cài Android Studio)

1. Tạo một repository mới trên GitHub (Public hoặc Private).
2. Giải nén toàn bộ thư mục dự án này và đẩy (upload/push) lên nhánh `main` của repository đó (đảm bảo thư mục `.github/workflows/build-apk.yml` nằm ở thư mục gốc của repo).
3. Vào tab **Actions** trên GitHub → chọn workflow **Build Android Debug APK** → chờ khoảng 1–2 phút.
4. Khi workflow báo xanh (Success), bấm vào lần chạy đó, kéo xuống mục **Artifacts** và tải `VoiceMorphAI-debug-apk.zip` về, giải nén lấy file `app-debug.apk` cài lên điện thoại Android.

## Lưu ý khi sử dụng với Shizuku & app khác
- Bật **Shizuku** trước rồi vào **VoiceMorph AI** bấm **Kết nối Shizuku & Tối ưu quyền** để cấp quyền chạy ngầm và overlay nhanh.
- Trên Android chưa Root, hệ điều hành chặn app thường chèn mic ảo trực tiếp vào `AudioRecord` của app khác. Bạn có thể dùng nút **Thu âm & Phát lại** trên bong bóng nổi cho tin nhắn thoại Zalo/Messenger, hoặc dùng dây chuyển/soundcard loopback cho cuộc gọi & Liên Quân.

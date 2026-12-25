# HG Marketing Android - bản khởi đầu

Ứng dụng Android hỗ trợ chuẩn bị nội dung và quản lý tối đa 100 đường dẫn nhóm Facebook.

## Tính năng hiện có
- Lưu bản nháp bài đăng trên điện thoại.
- Thêm, mở, xóa tối đa 100 nhóm.
- Sao chép nội dung để dán vào nhóm.
- Mở ChatGPT và sao chép prompt để tạo nội dung quảng cáo.
- Không tự động bấm Đăng hoặc đăng hàng loạt.

## Tạo APK bằng GitHub Actions trên điện thoại
1. Giải nén ZIP.
2. Tải toàn bộ nội dung bên trong thư mục `AutoFB_Android` lên repository GitHub `AutoFB` của bạn, nhánh `main`, giữ nguyên cấu trúc thư mục.
3. Mở tab **Actions** của repository.
4. Chọn **Build AutoFB APK** rồi nhấn **Run workflow** (hoặc chờ build tự chạy sau khi push).
5. Khi hoàn tất, mở lần chạy mới nhất, kéo xuống **Artifacts**, tải `AutoFB-debug-apk`.
6. Giải nén artifact để lấy `app-debug.apk`, sau đó cài trên Android.

## Ghi chú
Đây là MVP khởi đầu, chưa phải bản phát hành hoàn chỉnh. Chưa có lịch đăng nền, đồng bộ đám mây, lưu ảnh đính kèm hoặc kết nối API AI trực tiếp. Tính năng AI hiện hỗ trợ tạo prompt và mở ChatGPT.

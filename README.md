# Bóng Đá TV v2 - Giao diện thẻ trận đấu chuẩn Xoilac cho Android TV Box (Android 7.0+)

Phiên bản **v2.0** thiết kế lại toàn bộ ô chọn trận đấu khớp với giao diện web gốc trên màn hình ngang Tivi 16:9:
- **Hàng trên**: Logo + Tên giải đấu (trái), nhãn trạng thái hình thang xanh lá ở mép trên chính giữa (`Hiệp 2: 85'`), khung viền xanh hiển thị giờ & ngày thi đấu (`23:35 - 05.12`).
- **Hàng giữa**: Tên + Logo hai CLB đối xứng qua viên thuốc tỷ số xanh dương (tự động tô vòng tròn tím hồng cho con số của đội đang dẫn bàn).
- **Hàng dưới**: Tỷ số hiệp 1 (`HT`), phạt góc, thẻ vàng (trái) | Avatar tròn viền cam + tên Bình luận viên & số BLV phụ (giữa) | 3 cột thông số tỷ lệ (phải, đã lọc bỏ logo quảng cáo nhà cái).
- **Điều khiển Remote TV**: Di chuyển qua thẻ nào thẻ đó sáng viền đỏ nổi bật; bấm **OK** vào thẳng trình phát video toàn màn hình, tắt sạch bình luận chữ.

## Xuất file `.apk` tự động bằng GitHub Actions
1. Giải nén toàn bộ file trong gói ZIP (giữ nguyên thư mục `.github/workflows/build-apk.yml`).
2. Tải lên Repository trên GitHub -> mở tab **Actions** -> chờ workflow **Build Android TV Box APK** báo tích xanh.
3. Kéo xuống phần **Artifacts** tải `BongDaTV-AndroidBox-v2-APK` để lấy `app-debug.apk`.

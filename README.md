# Aura Hi-Fi — Gói ứng dụng cài đặt điện thoại (PWA)

Đây là gói ứng dụng web tiến bộ (**Progressive Web App**) đầy đủ của **Aura Hi-Fi**, có thể cài trực tiếp lên màn hình chính điện thoại **Android** và **iPhone (iOS)** như một ứng dụng độc lập (chạy toàn màn hình, có biểu tượng riêng, hỗ trợ điều khiển trên màn hình khóa qua Media Session API và lưu đệm chạy ngoại tuyến).

## Cấu trúc thư mục
- `index.html`: Ứng dụng nghe nhạc hoàn chỉnh (Web Audio DSP, EQ 10 băng tần, phổ tần số thời gian thực, tải nhạc FLAC/WAV/MP3/M4A/OGG từ máy).
- `manifest.json`: Khai báo tên app, màu giao diện, chế độ toàn màn hình (`standalone`) và biểu tượng.
- `sw.js`: Service Worker giúp lưu bộ nhớ đệm để mở ứng dụng ngay cả khi mất mạng.
- `icons/`: Biểu tượng ứng dụng `192×192` và `512×512`.
- `covers/`: Ảnh bìa 4 bản nhạc mẫu Hi-Fi đã tối ưu dung lượng.

## Cách cài lên điện thoại (Miễn phí, nhanh nhất)
Service Worker và nút cài app yêu cầu chạy qua **HTTPS**. Bạn chỉ cần đưa thư mục này lên một dịch vụ tĩnh miễn phí:
1. Giải nén file `aura-hifi-mobile-app.zip`.
2. Kéo thả toàn bộ thư mục vào [Netlify Drop](https://app.netlify.com/drop) (hoặc đẩy lên **GitHub Pages** / **Vercel**).
3. Mở đường link HTTPS vừa tạo trên điện thoại:
   - **Android (Chrome):** Bấm nút **Cài app** ở góc trên bên phải hoặc mở menu `⋮` → **Cài đặt ứng dụng / Thêm vào màn hình chính**.
   - **iPhone / iPad (Safari):** Bấm nút **Chia sẻ** (biểu tượng mũi tên hướng lên) → **Thêm vào MH chính** → **Thêm**.

## Tùy chọn đóng gói thành file `.apk` cho Android
Nếu bạn muốn xuất ra file `.apk` để cài không qua trình duyệt hoặc đăng lên cửa hàng ứng dụng:
- **Cách nhanh (không cần cài SDK):** Sau khi đưa lên HTTPS, dán đường link vào [PWABuilder](https://www.pwabuilder.com/) để tạo gói Android (`.apk` / `.aab`).
- **Cách chuyên nghiệp (Capacitor):** Khởi tạo dự án Capacitor, đặt toàn bộ file này vào thư mục `www/`, chạy `npx cap add android` rồi mở bằng Android Studio để build APK.

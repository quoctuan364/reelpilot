# ReelPilot Studio

Công cụ chạy local bằng Node.js (`node:sqlite`, không dùng thư viện npm ngoài) hỗ trợ tạo kịch bản, tải footage dọc 9:16, ghép video `.mp4` bằng FFmpeg và hẹn giờ đăng lên YouTube Shorts / Facebook Page Reels. Có thêm chế độ Dry-Run để chạy thử an toàn và điều khiển từ xa qua Telegram Bot.

![Giao diện ReelPilot Studio](./preview-v2.png)

## Luồng xử lý

1. **Tạo kịch bản & phụ đề `.SRT`:** Gọi Gemini API (`gemini-2.5-flash`) để chia 4–6 cảnh kèm lời thoại, chữ phụ đề và từ khóa tìm video nền (có chế độ offline preview để test khi chưa nhập key).
2. **Tải clip nền 9:16:** Tìm và tải video dọc từ Pexels Video API theo từng cảnh.
3. **Dựng `.MP4` (1080×1920):** Dùng FFmpeg scale/crop 9:16, ghép các cảnh, tạo giọng đọc (Windows `System.Speech`) và gắn phụ đề vào vùng an toàn.
4. **Hẹn giờ & đăng bài:** Bộ lập lịch chạy ngầm mỗi 15 giây, hỗ trợ đăng qua YouTube Data API v3 (OAuth 2.0) và Meta Graph API v21.0 (Facebook Page). Mặc định chạy **Dry-Run** cho đến khi bạn tự bật **Live Publishing**.
5. **Điều khiển qua Telegram (tùy chọn):** Gửi `/make <chủ đề>` cho bot cá nhân để tạo video, sau đó duyệt đăng, hẹn giờ hoặc xóa nháp ngay trên điện thoại.

## Yêu cầu & cách chạy

- **Node.js >= 22.5.0** (tích hợp sẵn `node:sqlite`)
- **FFmpeg** (cần nếu muốn tự động ghép `.mp4`):

```powershell
winget install Gyan.FFmpeg
```

Chạy ứng dụng:

```bash
git clone https://github.com/quoctuan364/reelpilot.git
cd reelpilot
node server/index.js
```

Truy cập `http://localhost:4330` (trên Windows có thể nhấp đúp `start-reelpilot.bat`). Dữ liệu lưu tại `data/reelpilot.sqlite`.

## Cấu hình API (trong tab Kết Nối API & Telegram)

- **Gemini API Key:** Lấy tại Google AI Studio (`aistudio.google.com`) để viết kịch bản.
- **Pexels API Key:** Lấy tại `pexels.com/api` để tải clip dọc 9:16.
- **Telegram Bot:** Tạo bot với `@BotFather`, nhập Bot Token và nhắn `/start` để lấy `Owner Chat ID` khóa quyền sử dụng.
- **YouTube Shorts:** Bật YouTube Data API v3 trên Google Cloud Console, cấu hình Redirect URI `http://localhost:4330/api/oauth/youtube/callback` rồi kết nối OAuth trong app.
- **Facebook Page Reels:** Nhập Page ID và Page Access Token có quyền `pages_manage_posts` và `pages_read_engagement`.

## Ghi chú

- Phần tạo giọng đọc tích hợp hiện gọi `System.Speech` của Windows nên tính năng TTS tự động chỉ chạy trên Windows (trên macOS/Linux vẫn dùng được phần kịch bản, quản lý lịch đăng và ghép clip không giọng đọc).
- Các API key nhập qua giao diện được lưu trong database local `data/reelpilot.sqlite` (đã có trong `.gitignore`).

# Petit Orbit

Overlay cho Petit Planet trên Windows 11 x64, viết bằng Rust. Hỗ trợ tiếng Việt và tiếng Anh.

**[Tải Petit Orbit.exe](https://github.com/TheEndIsKami/Petit-Orbit/releases/latest/download/Petit-Orbit.exe)** · [Xem bản phát hành](https://github.com/TheEndIsKami/Petit-Orbit/releases/latest)

Lưu file EXE vào thư mục bạn có quyền ghi, mở bằng quyền thường và vào Petit Planet ở chế độ cửa sổ. Không cần cài Python, Rust hay giải nén thư viện.

| Phím | Thao tác |
| --- | --- |
| F9 | Mở hoặc thu bảng điều khiển |
| Ctrl+2 / Ctrl+6 | Hàng xóm / Khám phá |
| Ctrl+7 | Cài đặt, kể cả sau khi ẩn hết biểu tượng |
| F10 | Bật hoặc tắt YouTube Shorts |
| ↑ / ↓ | Xem video trước hoặc sau khi Shorts đang mở |
| F12 | Tạm dừng hoặc tiếp tục overlay |
| Ctrl+Shift+P / Ctrl+Shift+Q | Tạm dừng hoặc tiếp tục / Thoát Orbit khi đang trong game |

## Mới trong 1.1.6

- **Thanh công cụ** đổi màu phím tắt và tên khi rê chuột. Biểu tượng giữ nguyên kích thước để tránh làm nháy cả cửa sổ.
- **Thẻ quà tặng** giữ tên hàng xóm tối đa 2 giây khi khung thoại còn hiện nhưng Orbit tạm thời đọc hụt tên. Khi nhận ra người khác, thẻ đổi ngay. Khi khung thoại biến mất liên tục khoảng nửa giây, thẻ tự ẩn.

## Hình ảnh và quay màn hình

- **Khám phá** giữ lại ảnh vừa xem để giảm nháy khi cuộn danh sách. Khi bộ nhớ đệm đầy, Orbit chỉ loại ảnh lâu nhất chưa được dùng lại.
- **Quay và chụp overlay** mặc định tắt. Nhấn **Ctrl+7**, bật **Cho phép quay và chụp overlay**. Orbit ghi nhớ lựa chọn này.

Trong OBS, dùng **Display Capture** và chọn màn hình đang chạy game để ghi cả game lẫn Orbit. **Window Capture** và **Game Capture** có thể bỏ qua overlay. Hãy kiểm tra khung hình trước khi phát trực tiếp vì Display Capture có thể ghi cả thông báo và cửa sổ khác.

## Gợi ý quà tặng

Khi bạn trò chuyện với một trong 10 hàng xóm có trong sổ tay, Orbit đọc tên trên khung thoại và hiện ảnh quà yêu thích, những thứ họ thích và không thích. Thẻ tự ẩn khi hết hội thoại. Nhấn **Ctrl+2** để xem chi tiết. Tính năng này cần bật quét chữ trong Cài đặt và hoạt động cả khi đồng hồ HUD đang tắt.

## Cài đặt

Thanh công cụ mặc định chỉ hiện **Hàng xóm** và **Khám phá**. Mở **Cài đặt** bằng Ctrl+7 hoặc nhấp phải vào biểu tượng ở khay hệ thống để chọn từng biểu tượng và đồng hồ HUD. Orbit tự lưu lựa chọn trên máy.

**Fishing Helper** là thành phần tùy chọn. Khi mở lần đầu, bạn có thể bỏ qua hoặc cho phép Windows cài Helper vào Program Files và đăng ký tác vụ chạy với quyền quản trị theo yêu cầu. Orbit vẫn chạy quyền thường. Nếu bỏ qua, mục hỗ trợ câu cá sẽ bị khóa. Nhấn **Ctrl+7** để cài hoặc gỡ Helper sau này.

**Hỗ trợ câu cá** mặc định tắt. Khi bật, tính năng này có thể gửi thao tác chuột vào game ngay cả khi chuyển cửa sổ. Helper chỉ tự giật với phiên bản game đã xác minh. Sau khi game cập nhật, bạn có thể cần bản Helper mới. Hãy kiểm tra quy định trò chơi trước khi sử dụng.

Khi game ở phía trước, Orbit dùng Windows OCR để nhận diện tiếng Việt hoặc tiếng Anh trên màn hình. Giao diện dùng tiếng Anh khi chưa nhận diện được. Mở màn hình chính của game và bật quét chữ để Orbit nhận diện lại.

Giữ vùng cần câu hiển thị rõ nếu Windows chặn việc đọc game chạy nền. OCR dùng thành phần nhận diện chữ của Windows. Shorts dùng Chrome hoặc Edge có sẵn.

## Cập nhật

Petit Orbit kiểm tra GitHub khi mở và mỗi 6 giờ. Bản mới được tải tự động, kiểm tra chữ ký Ed25519 của thông tin cập nhật và đối chiếu SHA-256 của EXE. Thoát từ khay hệ thống để áp dụng, sau đó mở lại ứng dụng. Không cần tài khoản GitHub.

Dữ liệu cá nhân nằm trong `%LOCALAPPDATA%\PetitOrbit`. Để chia sẻ, chỉ gửi đường dẫn tải EXE.

## English

Version 1.1.6 uses color highlights on hover to keep the toolbar shape stable. Gift cards tolerate brief gaps in name recognition and switch immediately when a different neighbor is recognized.

To record Orbit, enable overlay capture in **Ctrl+7** and select the game monitor in OBS **Display Capture**. This option is off by default. Check the preview for private windows and notifications before streaming.

Download the EXE above to a writable folder and launch as a regular user. Run Petit Planet in windowed mode. Only **Neighbors** and **Explore** appear by default. Use **Ctrl+7** or the system tray to open Settings. Toolbar choices are saved locally. Fishing assist is off by default and only available in Settings. When enabled, it can send mouse input to the game in the background.

Windows OCR reads the foreground game locally to select Vietnamese or English, with English as the fallback. Orbit checks GitHub on launch and every six hours. Exit Orbit to apply verified updates.

During conversations, Orbit shows favorite gifts, likes and dislikes for 10 supported neighbors. Press **Ctrl+2** for details. The optional Fishing Helper requires administrator approval to install in Program Files and register an on-demand elevated task. You can skip setup and install or remove it later via **Ctrl+7**. Automatic reeling requires a verified game build.

Dự án cộng đồng độc lập. Hình minh họa vật phẩm tham khảo từ [GamesDB](https://gamesdb.gg/petit-planet/vi/). Hình ảnh và nhãn hiệu thuộc các chủ sở hữu tương ứng.

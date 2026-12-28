# Petit Orbit

Overlay cho Petit Planet trên Windows 11 x64, viết bằng Rust. Hỗ trợ tiếng Việt và tiếng Anh.

**[Tải Petit Orbit.exe](https://github.com/TheEndIsKami/Petit-Orbit/releases/latest/download/Petit-Orbit.exe)** · [Xem bản phát hành](https://github.com/TheEndIsKami/Petit-Orbit/releases/latest)

Lưu file EXE vào thư mục bạn có quyền ghi, mở bằng quyền thường và vào Petit Planet ở chế độ cửa sổ. Không cần cài Python, Rust hay giải nén thư viện.

| Phím | Thao tác |
| --- | --- |
| F9 | Mở hoặc thu bảng điều khiển |
| Ctrl+1 / Ctrl+2 / Ctrl+3 | Khám phá / Hàng xóm / Hoa |
| Ctrl+4 / Ctrl+5 / Ctrl+6 | Chợ / Hôm nay / Săn bắt |
| Esc | Đóng bảng Orbit đang mở |
| Ctrl+7 | Cài đặt, kể cả sau khi ẩn hết biểu tượng |
| F10 | Bật hoặc tắt YouTube Shorts |
| ↑ / ↓ | Xem video trước hoặc sau khi Shorts đang mở |
| F12 | Tạm dừng hoặc tiếp tục overlay |
| Ctrl+Shift+P / Ctrl+Shift+Q | Tạm dừng hoặc tiếp tục / Thoát Orbit khi đang trong game |

## Mới trong 1.1.18

- **Hỏi đáp Vạn Tượng Hội Quán**. Khi hiện “Đoán xem đó là?”, Orbit đọc tên ba lựa chọn và hiển thị hình theo đúng thứ tự. Viền xanh là gợi ý khi hình khớp rõ. Bạn tự chọn đáp án trong game.
- **Giao diện**. Chữ tiếng Việt dễ đọc hơn, tab Khám phá luôn hiện khi cuộn, ảnh quà và giá trong Chợ rõ hơn.
- **Alt + click**. Mở hoặc đóng bảng ngay từ lần bấm đầu tiên mà vẫn giữ game ở phía trước.
- **Câu cá**. Điều chỉnh vùng nhận diện theo kích thước cửa sổ, gồm cả màn hình siêu rộng. Nếu Ctrl+7 hiện nút **Cập nhật Helper**, hãy bấm nút này để áp dụng thay đổi cho Helper.

## Chợ

Chọn biểu tượng **Glenn** hoặc nhấn **Ctrl+4**. Orbit vẽ bảng Chợ, ảnh vật phẩm, bộ lọc và thẻ giá bằng Rust. Bấm ô tìm kiếm khi cần nhập chữ.

Nhấn **Ctrl+4** để mở [Chợ Xanh](https://gameta.gg/petit-planet/vi/greenmarket/), [Tiệm Glenn](https://gameta.gg/petit-planet/vi/glenns-goods/) hoặc [Giao dịch](https://gameta.gg/petit-planet/vi/trading/) ngay trong Orbit. Chọn đúng máy chủ rồi lọc mặt hàng, so giá và sao chép Mã Trời Sao. WebView2 đọc nội dung công khai của Gameta ở nền khi mở Chợ. Chọn **Đăng / chia sẻ trên Gameta** để mở trang tương ứng trong trình duyệt. Nếu kết quả cũ hoặc trang thay đổi, nhấn **Tải lại**. Các mục trực tuyến cần mạng. **Giá đã lưu** dùng dữ liệu trên máy và vẫn xem được khi ngoại tuyến.

Nhấn **Esc** để đóng bảng hiện tại. **Săn bắt** chuyển sang Ctrl+6.

## Cây lai hoa

Trong **Ctrl+3 → Hoa**, chọn màu đích rồi đọc cây từ trên xuống. Hai hoa nối với nhau tạo ra màu bên dưới. Với Hoa Chuông Sao Giăng, chọn Cách 1 hoặc Cách 2 để xem từng nhánh.

## Cẩm nang Hoa

Nhấn **Ctrl+3 → Hoa** rồi chọn loài để xem từng cặp hoa bố mẹ và màu có thể lai được. Cẩm nang có 49 cách phối cho 13 loài theo [Gameta](https://gameta.gg/petit-planet/vi/flowers/breeding/), dùng được cả khi ngoại tuyến. Bạn có thể ẩn biểu tượng Hoa trong Ctrl+7.

## Mã đổi

Mở **Ctrl+1 → Mã đổi** để xem phần thưởng, hạn đổi theo giờ máy và các mã mới từ [Gameta](https://gameta.gg/petit-planet/vi/codes/). Chấm đỏ trên biểu tượng Khám phá và tab Mã đổi báo còn mã mới chưa đổi. Nhấn **Sao chép** để chép mã và tự đánh dấu **Đã đổi** trên hành tinh hiện tại. Bạn vẫn cần dán mã trong game ở **Cài đặt → Tài khoản → Mã đổi**. Nếu đổi chưa thành công, hãy bỏ dấu **Đã đổi**.

Orbit đọc trang công khai khi mở, khi đổi ngôn ngữ và mỗi 6 giờ. Nhấn **Làm mới** để kiểm tra ngay. Khi mất kết nối, Orbit giữ danh sách gần nhất và thử lại sau 15 phút. Dấu đã đổi được lưu trên máy. Tình trạng mã thực tế do game xác nhận.

## Giao diện

- Sửa viền đen ở các góc bảng và điều chỉnh độ bo góc theo tỷ lệ hiển thị Windows.
- Giữ viền vàng liền mạch khi nội dung rộng hơn bảng. Cập nhật vùng hiển thị biểu tượng khi chuyển bảng để tránh sót vệt đen.

## Hiển thị

Sửa lỗi bảng và biểu tượng Orbit đôi lúc chuyển đen trong một khung hình khi rê chuột hoặc cuộn danh sách. Orbit vẽ giao diện vào bộ đệm riêng trước khi hiển thị khung hình hoàn chỉnh.

## Ngôn ngữ và thanh công cụ

- Nhấn **Ctrl+7 → Ngôn ngữ Orbit** để chọn **Tự động**, **Tiếng Việt** hoặc **English**. Lựa chọn được lưu trên máy.
- Ở chế độ Tự động, Orbit đọc tối đa 5 mẫu đầu tiên khi game ở phía trước. Khi 3 mẫu cùng kết quả, Orbit chốt sớm và ngừng nhận diện ngôn ngữ đến hết phiên. Nếu hai ngôn ngữ có số phiếu bằng nhau hoặc không có tín hiệu, Orbit dùng tiếng Anh.
- Đã ẩn Quét hình và bỏ Sổ tay. Chợ Xanh vẫn có trong Khám phá. Dữ liệu cũ được giữ trên máy.
- Ảnh quà và vật phẩm giữ nguyên kích thước khi rê chuột. Chú thích tên bị cắt chỉ hiện khi dừng chuột trên ô.

## Hàng xóm

Nhấn **Ctrl+2** và chọn chân dung hàng xóm để xem mức thân thiết, quà yêu thích, sở thích và những món nên tránh. Bảng mới bỏ ô tìm kiếm, thông tin túi đồ và các nút đánh dấu thủ công.

Khi trò chuyện, Orbit tìm bình tim trong cửa sổ game và đọc số trên bình cùng tên hàng xóm. Bật **quét chữ** trong Cài đặt và để cửa sổ game ở phía trước. Nếu chưa đọc được, tim sẽ có màu xám. Nếu đã đọc được, Orbit nhớ kết quả gần nhất cho từng hàng xóm trên từng hành tinh. Bình tim có thể chỉ xuất hiện ở một số lựa chọn hội thoại.

## Tự động cập nhật

Từ bản 1.1.7, khi tải và xác minh xong bản mới, Orbit tự thay tệp EXE đang chạy rồi mở lại từ đúng đường dẫn đó. Tên tệp giữ nguyên, kể cả khi bạn đã đổi tên. Nếu có nhiều bản ở các thư mục khác nhau, chỉ bản đang chạy được cập nhật.

**Nếu đang dùng 1.1.6 trở về trước**, hãy thoát Orbit sau khi tải xong và mở lại cùng tệp để hoàn tất lần chuyển sang 1.1.7. Các lần sau Orbit sẽ tự mở lại.

## Thanh công cụ và hội thoại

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

Để nhận diện lại trong cùng phiên, mở màn hình chính của game, bật quét chữ, chọn một ngôn ngữ cụ thể rồi chọn lại **Tự động**. Bạn có thể chọn Tiếng Việt hoặc English ngay cả khi đã tắt quét chữ. Các tính năng đọc hội thoại và tiến độ vẫn dùng OCR độc lập với lựa chọn ngôn ngữ.

Giữ vùng cần câu hiển thị rõ nếu Windows chặn việc đọc game chạy nền. OCR dùng thành phần nhận diện chữ của Windows. Shorts dùng Chrome hoặc Edge có sẵn.

## Cập nhật

Petit Orbit kiểm tra GitHub khi mở và mỗi 6 giờ. Orbit kiểm tra chữ ký Ed25519 của thông tin cập nhật và đối chiếu SHA-256 của EXE trước khi tự khởi động lại. Hãy chạy ứng dụng bằng quyền thường trong thư mục bạn có quyền ghi. Không cần tài khoản GitHub.

Dữ liệu cá nhân nằm trong `%LOCALAPPDATA%\PetitOrbit`. Để chia sẻ, chỉ gửi đường dẫn tải EXE.

## English

Select a target color in Flowers to follow its family tree from top to bottom. Starlace Bellflower has two routes.

Hold Alt and click a toolbar icon once to open or close its panel while keeping keyboard focus in Petit Planet.

Use Ctrl+1 for Explore, Ctrl+2 for Neighbors, Ctrl+3 for the illustrated [flower breeding guide](https://gameta.gg/petit-planet/flowers/breeding/), Ctrl+4 for Market, Ctrl+5 for Today and Ctrl+6 for Hunting. Esc closes the panel. Orbit renders Market in Rust and reads public listings from Gameta in the background using WebView2. Posting and sharing open in your browser. Saved prices are also available offline.

Open **Ctrl+1 → Codes** to see [Gameta's active codes](https://gameta.gg/petit-planet/codes/), rewards and local expiration times. **Copy** marks a code as claimed on the current planet. Paste it in the game's **Settings → Account → Redemption Code** and uncheck **Claimed** if redemption fails. Orbit refreshes on startup and every six hours, with manual refresh and an offline cache.

Version 1.1.11 fixes black corners at different Windows display scales, keeps panel borders intact when content overflows, and updates icon outlines when switching panels.

Version 1.1.10 fixes brief black flashes while hovering or scrolling. Orbit now renders each frame off-screen before displaying it.

In 1.1.9, choose **Auto**, **Tiếng Việt** or **English** under **Ctrl+7 → Orbit language**. Auto uses up to five initial samples, then keeps the language for the session. Scan is hidden, Notebook has been removed. Greenmarket remains in Explore.

In 1.1.8, press **Ctrl+2** and select a portrait to see friendship and gift preferences. With OCR enabled and the game in focus, Orbit reads the number on the heart bottle during conversations. Gray hearts indicate an unknown level. Orbit remembers the latest successful reading per neighbor and planet.

Starting with 1.1.7, Orbit replaces the running EXE and restarts automatically at the same path after verifying the update. Other copies stay unchanged. For versions through 1.1.6, exit and reopen the same file once after the download completes.

To record Orbit, enable overlay capture in **Ctrl+7** and select the game monitor in OBS **Display Capture**. This option is off by default. Check the preview for private windows and notifications before streaming.

Download the EXE above to a writable folder and launch as a regular user. Run Petit Planet in windowed mode. Only **Neighbors** and **Explore** appear by default. Use **Ctrl+7** or the system tray to open Settings. Toolbar choices are saved locally. Fishing assist is off by default and only available in Settings. When enabled, it can send mouse input to the game in the background.

Windows OCR reads the foreground game locally to select Vietnamese or English, with English as the fallback. Orbit checks GitHub on launch and every six hours.

During conversations, Orbit shows favorite gifts, likes and dislikes for 10 supported neighbors. Press **Ctrl+2** for details. The optional Fishing Helper requires administrator approval to install in Program Files and register an on-demand elevated task. You can skip setup and install or remove it later via **Ctrl+7**. Automatic reeling requires a verified game build.

Dự án cộng đồng độc lập. Hình minh họa vật phẩm tham khảo từ [GamesDB](https://gamesdb.gg/petit-planet/vi/). Hình ảnh và nhãn hiệu thuộc các chủ sở hữu tương ứng.

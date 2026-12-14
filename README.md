<a id="vi"></a>

<p align="center">
  <b>Tiếng Việt</b>
  &nbsp;|&nbsp;
  <a href="#en">English</a>
  &nbsp;|&nbsp;
  <a href="#th">ภาษาไทย</a>
  &nbsp;|&nbsp;
  <a href="#zh">中文</a>
  &nbsp;|&nbsp;
  <a href="#ja">日本語</a>
  &nbsp;|&nbsp;
  <a href="#ko">한국어</a>
</p>

# Nhật ký cây (PWA chạy trên GitHub Pages)

Ứng dụng web để chụp ảnh, đo chiều cao và theo dõi sinh trưởng của cây mỗi ngày. Không có server riêng: giao diện chạy trên GitHub Pages, ảnh và dữ liệu lưu thẳng trong repo GitHub.

## Thông tin của tôi (điền khi dùng)

| Mục | Giá trị |
|---|---|
| Tài khoản GitHub | |
| Repo app (có `index.html`) | |
| Link app | `https://<tài-khoản>.github.io/<repo-app>/` |
| Repo ảnh đang dùng | |
| Các repo ảnh cũ | |
| Token hết hạn ngày | |
| Trang thống kê lượt xem | https://mothai3shigo.goatcounter.com (cần đăng nhập) |
| Ngày bắt đầu dùng | |

Không ghi token hay API key vào file này.

## Chức năng

- Thêm cây: tên, loài, ngày trồng. Cây cùng loài được gom nhóm.
- Chụp ảnh bằng camera điện thoại (mở app Camera của máy nên lấy nét do máy xử lý), hoặc chọn ảnh có sẵn trong máy. App tự thu nhỏ theo mục Chất lượng ảnh trong Cài đặt: Tiết kiệm 1280 px, Cân bằng 1600 px (mặc định), Nét hơn 2000 px. Thumbnail 400 px. Chọn cây ở ô Cây có thể làm trước hoặc sau khi chụp: ô này mặc định để trống, chưa chọn mà bấm Lưu thì app nhắc và giữ nguyên ảnh đang làm dở (tải lại hoặc đóng trang trước khi Lưu thì mất, phải chụp lại).
- Đo chiều cao: chạm 2 điểm trên vật chuẩn (vd thước cuộn) và nhập khoảng cách thật, rồi chạm gốc và ngọn cây. Có thể gõ tay số cm.
- Hiện "Day N" tính từ ngày trồng. Sửa ngày trồng thì mọi ảnh cũ tự đổi theo.
- AI (Gemini, tùy chọn): đoán loài, giai đoạn, đọc số trên thước và gợi ý thẻ đặc điểm. Kết quả chỉ để tham khảo, tôi xác nhận trước khi lưu. Có thể bật tự động phân tích ngay khi chụp (tab Cài đặt). Khi bật tự động, AI còn tự chọn nhóm cây: loài trùng với loài đã có thì chọn cây đó (nhiều cây cùng loài thì chọn cây chụp gần nhất), loài mới thì tạo nhóm và cây mới tên theo loài (ngày trồng đặt là ngày chụp, sửa lại ở tab Cây), không nhận ra loài thì cho vào nhóm "Chưa rõ loài". AI báo lỗi thì không tự tạo gì, chọn cây bằng tay. App gửi kèm danh sách loài đã có để AI trả đúng tên, tránh tạo trùng. Có thể đổi lại ở ô Cây trước khi Lưu. Nút "AI phân tích" bấm tay chỉ hiện kết quả, không tự đổi nhóm.
- Chẩn đoán sâu bệnh bằng AI (cháy lá, vàng lá, rệp, bọ trĩ...): liệt kê tối đa 3 khả năng, cách kiểm tra thêm và hướng xử lý ưu tiên không dùng hóa chất. Chỉ để tham khảo, không nêu tên thuốc hay liều. Kết quả lưu theo từng ảnh và tìm kiếm được.
- Thẻ đặc điểm khi chụp: Lá non, Lá héo, Vàng lá, Ra nụ, Nở hoa, Ra quả, Sâu bệnh, hoặc gõ thẻ khác. Dùng để tìm kiếm sau này.
- Tìm kiếm trong tab Nhật ký: theo từ khóa (ghi chú, thẻ, loài, kết quả AI, sự kiện; không cần gõ dấu) và theo khoảng ngày, trong tất cả cây hoặc một cây. Dưới ô tìm có các thẻ hay dùng (kèm số lần), chạm vào để tìm nhanh khi chỉ nhớ mang máng.
- Ghi sự kiện bón phân, phun thuốc theo ngày (có thể áp dụng cho mọi cây cùng loài). Chỉ ghi khi bấm Lưu sự kiện.
- Các mốc cùng một cây và cùng một ngày (ảnh, bón phân, phun thuốc) nằm cùng một phía, ảnh xếp trước sự kiện.
- Nhật ký: timeline zig-zag theo từng cây (ảnh một bên trục, ngày, Day, chiều cao, ghi chú bên kia), nhóm theo loài (thân) rồi cây (nhánh). Có biểu đồ chiều cao kèm vạch bón phân, phun thuốc.
- Trình xem ảnh toàn màn hình có zoom, kéo.
- Chạy mượt khi nhiều ảnh: ảnh tải lười, chỉ dựng cây đang mở, mỗi cây hiện 30 mốc gần nhất (nút Xem thêm để tải thêm).
- Tạo video timelapse, mỗi khung có nhãn Day N ở góc trên bên trái.
- Xóa mềm: nút Xóa chỉ chuyển ảnh hoặc cây vào **Thùng rác** (tab Cài đặt), file vẫn còn trong repo. Từ thùng rác bấm Khôi phục để đưa lại, hoặc Xóa hẳn để xóa file khỏi repo (trang Pages nhẹ đi, nhưng dung lượng repo không giảm vì file vẫn nằm trong lịch sử commit). Sửa cây vẫn có như cũ.
- Khôi phục ảnh đã xóa cứng hoặc bị mất khỏi nhật ký: tab Cài đặt, Khôi phục ảnh đã xóa, Tìm. App quét lịch sử commit (các file ảnh đã bị xóa, tối đa khoảng 40 commit gần nhất mỗi repo) và các file ảnh còn trong repo nhưng không có trong `data.json`. Ảnh dựng lại từ tên file có thể mất chiều cao, ghi chú, thẻ nếu không tìm thấy bản `data.json` cũ.
- Tab Cài đặt có khung Mã nguồn: link GitHub, tải ZIP, sao chép lệnh clone và link các repo chứa ảnh khác (để người xem muốn clone thì tiện).
- Nhiều repo ảnh: khi repo đầy thì chuyển sang repo mới, ảnh cũ vẫn hiện.
- Giao diện 6 ngôn ngữ: Việt, Anh, Thái, Trung, Nhật, Hàn (tiếng Nhật thêm ở bản 1.20.0, tiếng Hàn ở bản 1.21.0).
- Lịch chăm sóc theo loại cây và ngày trồng: thẻ Việc cần làm (Xong, hoãn 3 ngày), xuất file `.ics`, thông báo khi mở app. Sửa được ngày mốc, chu kỳ, bật/tắt từng việc (mở chi tiết cây ở tab Cây).
- Danh mục giống hoa ly, lọc theo chiều cao, mùi thơm, dạng hoa.
- Khu vực trồng (gồm California, Arkansas, British Columbia...) và độ cao: gợi ý mùa trồng, che nắng, chống rét. Chỉ là ước lượng để tham khảo.
- Trình chỉnh video: chữ trên ảnh, font, màu cây, sơ đồ nhánh, lưu profile cấu hình.
- Chu kỳ đã sửa và khu vực mặc định được đồng bộ vào `data.json`. File này công khai nên người khác xem được khu vực và độ cao bạn chọn.
- Cảnh báo thời tiết 7 ngày (dữ liệu Open-Meteo, gửi tọa độ khu vực hoặc tên vùng tự chọn). Chỉnh cỡ chữ, vị trí cho đoạn so sánh, cuộn (bản 1.15.0). Lịch sử việc đã Xong (1.16.0). Bảng 7 ngày hiện sẵn, không cần bấm mở (1.18.0).
- Cây chết hoặc bị phá (chuột, mèo, chó cắn mầm...): ghi sự kiện "Cây chết / kết thúc" hoặc gắn thẻ "Cây chết" khi chụp ảnh để kết thúc vòng đời cây. Cây đó hết nhắc việc và hết tính thời tiết, nhật ký và ảnh cũ vẫn giữ, có nút Mở lại (1.18.0).

Chưa làm: mã QR làm vật chuẩn, nhận diện loài bằng Pl@ntNet, nắn lại góc chụp, gắn thẻ AI hàng loạt cho ảnh cũ, nhận diện offline bằng mô hình CLIP chạy trong trình duyệt.

## Các file trong repo app

| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ app (giao diện và code) |
| `manifest.webmanifest` | Để cài app ra màn hình chính |
| `sw.js` | Service worker, giúp mở lại khi mất mạng |
| `data.json` | Danh sách cây và mốc nhật ký. App tự ghi, đừng sửa tay |
| `icon-192.png`, `icon-512.png` | Biểu tượng app |

Repo ảnh chỉ cần README lúc tạo. Thư mục `photos/` do app tự tạo.

## Cách hoạt động

```
Điện thoại (app)  --token-->  GitHub API
   |                              |
   | lưu tạm ảnh chờ gửi           +--> repo app:   data.json
   | (IndexedDB)                   +--> repo ảnh:   photos/<cây>/<năm-tháng>/<id>.jpg
   |                                                photos/.../<id>_t.jpg (thumbnail)
   +--> mở trang xem công khai (GitHub Pages) -> đọc data.json và ảnh
```

- Chụp và Lưu: ảnh nằm trên máy (đang ghi "chờ đồng bộ"). Bấm **Đồng bộ** thì đẩy lên GitHub trong một commit.
- Ghi lên GitHub cần token. Xem ảnh công khai thì không cần đăng nhập gì.
- Mỗi mốc ảnh có trường `rp` ghi tên repo chứa ảnh. Ảnh cũ không có `rp` thì app hiểu là nằm cùng repo app.
- Cấu trúc `data.json`: `plants` (id, n tên, s loài, d ngày trồng, u thời điểm sửa) và `entries` (ảnh: id, plantId, ts, h chiều cao, note, tg thẻ, ai kết quả AI, dx chẩn đoán sâu bệnh, img, th, rp; sự kiện: thêm `ev`). Ngoài ra có `edprof` (profile video), `careed` (chu kỳ đã sửa), `rg` (khu vực mặc định).

## Cài đặt từ đầu

1. Tạo repo app (Public, tích Add a README).
2. Upload 6 file vào repo. Settings, Pages, Deploy from a branch, nhánh `main`, thư mục `/ (root)`.
3. Tạo fine-grained token: chỉ chọn các repo cần, quyền **Contents = Read and write**, đặt hạn dùng.
4. Mở link app trên điện thoại, tab **Cài đặt**: kiểm tra tài khoản, tên repo, nhánh. Dán token, Lưu.
5. (Tùy chọn) Dán Gemini API key lấy ở Google AI Studio. Không bật billing nếu muốn dùng gói free. Tích ô tự động phân tích nếu muốn AI chạy ngay khi chụp.
6. Thêm vào màn hình chính: Android dùng Chrome (Cài đặt ứng dụng), iPhone dùng Safari (Chia sẻ, Thêm vào MH chính).

Token và API key lưu trong trình duyệt của từng điện thoại, nhập một lần cho mỗi máy.

## Khi repo ảnh sắp đầy (chuyển sang repo mới)

1. Tạo repo mới (Public, tích Add a README). Không upload `index.html` vào đó.
2. Bật Pages cho repo mới (`main`, `/ (root)`).
3. Sửa token ở GitHub: thêm repo mới vào Repository access, giữ Contents = Read and write.
4. Trong app, Cài đặt, ô **Repo lưu ảnh** điền tên repo mới, Lưu.
5. Chụp và đồng bộ như bình thường. Ảnh cũ vẫn hiện.
6. Giữ Pages bật ở mọi repo từng chứa ảnh, và đừng xóa repo cũ.

Nút **Kiểm tra dung lượng** trong Cài đặt cho biết repo ảnh đã dùng bao nhiêu MB. App nhắc khi vượt khoảng 800 MB.

## Thống kê lượt xem (GoatCounter)

- Script GoatCounter nằm ở cuối `index.html`, ngay trước `</body>`. Dịch vụ miễn phí cho mục đích phi thương mại, đếm lượt xem và quốc gia, không dùng cookie, không hiện IP.
- Xem số liệu ở trang thống kê của tôi (xem bảng thông tin ở đầu file).
- Bỏ qua lượt xem của chính mình: mở link app kèm `#toggle-goatcounter` ở cuối, làm riêng cho từng trình duyệt hoặc điện thoại.
- Trình chặn quảng cáo có thể chặn script nên số liệu thường thấp hơn thực tế.

## Giới hạn cần nhớ

- Site GitHub Pages tối đa 1 GB, băng thông giới hạn mềm 100 GB/tháng, giới hạn mềm khoảng 10 lần build mỗi giờ. Vì vậy app gom cả ngày vào một commit.
- Repo nên dưới 1 GB (dưới 5 GB là mức khuyến nghị mạnh). Ảnh đã xóa vẫn còn trong lịch sử git, dung lượng không giảm.
- Ảnh khoảng 150–300 KB thì mỗi repo dùng được khoảng 2–3 năm với 5 cây, mỗi cây một ảnh mỗi ngày.
- Ảnh công khai: ai biết đường dẫn đều xem được. Token chỉ chặn người lạ ghi, không chặn xem.
- GitHub Pages không dùng cho dịch vụ thương mại.

## Xử lý sự cố

| Triệu chứng | Cách xử lý |
|---|---|
| Đồng bộ báo 401 hoặc 403 | Token sai, hết hạn, hoặc chưa có quyền Contents ở đúng repo. Tạo lại hoặc sửa token |
| Báo 422 "Update is not a fast forward" | GitHub vừa có commit mới nên app đọc phải bản cũ. Bản app mới đã tắt cache và tự thử lại. Nếu vẫn gặp, chờ khoảng 1 phút rồi bấm lại |
| Đồng bộ báo 404 | Sai tên tài khoản, repo hoặc nhánh trong Cài đặt, hoặc token chưa gồm repo đó |
| Đồng bộ báo 409 hoặc repo trống | Repo chưa có commit nào. Tạo README rồi thử lại |
| Ảnh vừa đồng bộ chưa hiện trên mạng | Chờ 1–2 phút để Pages build xong rồi tải lại |
| Bấm Lưu báo "Chưa chọn cây" | Chọn cây ở ô Cây phía trên rồi bấm Lưu lại, ảnh vẫn còn. Chưa có cây thì thêm ở tab Cây rồi quay lại Lưu |
| AI tạo nhóm mới dù loài đã có, hoặc chọn nhầm cây | AI đặt tên loài lệch so với tên đã lưu. Chọn lại cây ở ô Cây trước khi Lưu. Cây tạo nhầm thì sửa tên loài hoặc xóa ở tab Cây |
| Hiện "Day ?" | Cây chưa có ngày trồng. Vào tab Cây, Sửa |
| Ảnh cũ không tìm thấy bằng từ khóa | Ảnh cũ chưa có thẻ hoặc ghi chú. Chỉ tìm được qua ghi chú hoặc kết quả AI nếu từng chạy |
| Timelapse nhiều ảnh chạy lâu | Video quay theo thời gian thực. Giữ màn hình sáng, đừng chuyển app khác |
| AI báo lỗi model | Sửa tên model Gemini trong Cài đặt thành model Flash hiện có |
| Đổi điện thoại, mất token | Tạo token mới và dán lại. Ảnh đã đồng bộ không mất |
| Ảnh "chờ đồng bộ" biến mất | Đã xóa dữ liệu trình duyệt trước khi đồng bộ. Đừng xóa khi còn ảnh chờ |

## Bảo mật

- Giữ kín token, không gửi hay đăng lên mạng. Nghi bị lộ thì xóa (revoke) ở GitHub Settings, Fine-grained tokens, rồi tạo cái mới.
- Gói free của Gemini cho phép Google dùng dữ liệu để cải thiện sản phẩm. Không muốn gửi ảnh thì tắt tự động phân tích và đừng bấm nút AI.
- Gemini key không để trong code hay commit lên repo. Nghi lộ thì xóa key ở AI Studio và tạo key mới.

## Backup

- Ảnh và dữ liệu nằm trong repo GitHub. Định kỳ tải về bằng Code, Download ZIP của từng repo (repo app và các repo ảnh).

## Nhật ký thay đổi của tôi

- (ghi ngày, việc đã làm: tạo repo, đổi repo ảnh, đổi token...)
- 03/12/2026: README cập nhật theo bản app có tìm kiếm, thẻ đặc điểm, tự động AI khi chụp, nhiều repo ảnh.
- 03/12/2026: Chụp ảnh không còn bắt buộc chọn cây trước (chọn sau khi chụp được). Bật tự động AI thì tự chọn cây theo loài, loài mới thì tự tạo nhóm. Đã sửa `index.html`, upload đè vào repo app.
- 14/12/2026: Bản 1.14.0: thêm vùng và độ cao, sửa chu kỳ chăm sóc, đồng bộ cài đặt. Upload đè `index.html`.
- 14/12/2026: Bản 1.18.0: bảng thời tiết 7 ngày mở sẵn; thêm sự kiện/thẻ "Cây chết" để kết thúc vòng đời cây (có nút Mở lại). Upload đè `index.html`.
- 14/12/2026: Bản 1.19.0: thêm vùng Nhật Bản: Osaka/Kansai, Sapporo/Hokkaido, Fukuoka/Kyushu, Matsuyama/Shikoku. Upload đè `index.html`.
- 14/12/2026: Bản 1.20.0: thêm giao diện tiếng Nhật (chọn ở ô ngôn ngữ). Upload đè `index.html`.
- 14/12/2026: Bản 1.21.0: thêm giao diện tiếng Hàn (chọn ở ô ngôn ngữ) và phần README tiếng Hàn. Upload đè `index.html`.


---

<a id="en"></a>

<p align="center">
  <a href="#vi">Tiếng Việt</a>
  &nbsp;|&nbsp;
  <b>English</b>
  &nbsp;|&nbsp;
  <a href="#th">ภาษาไทย</a>
  &nbsp;|&nbsp;
  <a href="#zh">中文</a>
  &nbsp;|&nbsp;
  <a href="#ja">日本語</a>
  &nbsp;|&nbsp;
  <a href="#ko">한국어</a>
</p>

# Plant Journal (PWA running on GitHub Pages)

A web app for taking photos, measuring height and tracking plant growth every day. There is no separate server: the interface runs on GitHub Pages, and photos and data are stored directly in GitHub repos.

> The app interface supports Vietnamese, English, Thai, Chinese, Japanese and Korean. Button and tab names below are given in English with the Vietnamese label in parentheses on first use.

| Vietnamese label | English |
|---|---|
| Cây | Plants (tab) |
| Nhật ký | Journal (tab) |
| Cài đặt | Settings (tab) |
| Đồng bộ | Sync |
| Lưu | Save |
| Lưu sự kiện | Save event |
| Sửa | Edit |
| Xóa / Xóa hẳn | Delete / Delete permanently |
| Khôi phục | Restore |
| Thùng rác | Trash |
| Xem thêm | Show more |
| AI phân tích | AI analyze |
| Chất lượng ảnh | Photo quality |
| Repo lưu ảnh | Photo repo |
| Kiểm tra dung lượng | Check storage |
| Khôi phục ảnh đã xóa | Recover deleted photos |
| Mã nguồn | Source code |

## My information (fill in when using)

| Item | Value |
|---|---|
| GitHub account | |
| App repo (has `index.html`) | |
| App link | `https://<account>.github.io/<app-repo>/` |
| Photo repo currently in use | |
| Old photo repos | |
| Token expires on | |
| View statistics page | https://mothai3shigo.goatcounter.com (login required) |
| Start date | |

Do not write tokens or API keys in this file.

## Features

- Add a plant: name, species, planting date. Plants of the same species are grouped together.
- Take photos with the phone camera (opens the phone's Camera app, so focusing is handled by the device), or pick an existing photo from the phone. The app automatically downsizes by the Photo quality setting in Settings: Economy 1280 px, Balanced 1600 px (default), Sharper 2000 px. Thumbnail 400 px. Choosing the plant in the Plant box can be done before or after taking the photo: the box is empty by default, and if you tap Save without choosing, the app reminds you and keeps the photo you are working on (if you reload or close the page before saving, it is lost and you must retake it).
- Measure height: tap 2 points on a reference object (e.g. a tape measure) and enter the real distance, then tap the base and the tip of the plant. You can also type the cm value by hand.
- Shows "Day N" counted from the planting date. If you edit the planting date, all old photos update automatically.
- AI (Gemini, optional): guesses the species and growth stage, reads the numbers on the ruler and suggests feature tags. Results are for reference only, and I confirm before saving. You can enable automatic analysis right when taking a photo (Settings tab). When automatic mode is on, the AI also picks the plant group by itself: if the species matches an existing one, it selects that plant (if several plants share the species, it picks the one photographed most recently); a new species creates a new group and plant named after the species (planting date set to the photo date, fix it later in the Plants tab); if the species is not recognized, it goes into the "Chưa rõ loài" (Unknown species) group. If the AI reports an error, nothing is created automatically and you choose the plant by hand. The app sends the list of existing species along so the AI returns exact names and avoids duplicates. You can change the plant in the Plant box before saving. The manual "AI analyze" button only shows the result and does not change the group.
- AI pest and disease diagnosis (leaf scorch, yellowing, aphids, thrips...): lists up to 3 possibilities, how to check further and treatment directions, preferring non-chemical methods. For reference only, and it does not name products or doses. Results are saved per photo and are searchable.
- Feature tags when taking a photo: Young leaves, Wilting leaves, Yellowing, Budding, Flowering, Fruiting, Pests/disease, or type your own tag. Used for searching later.
- Search in the Journal tab: by keyword (notes, tags, species, AI results, events; no need to type accents) and by date range, across all plants or a single plant. Below the search box are frequently used tags (with counts); tap one to search quickly when you only vaguely remember.
- Log fertilizing and spraying events by date (can apply to all plants of the same species). Recorded only when you tap Save event.
- Entries for the same plant on the same day (photo, fertilizing, spraying) sit on the same side, with the photo placed before the events.
- Journal: a zig-zag timeline per plant (photo on one side of the axis; date, Day, height and notes on the other), grouped by species (trunk) then plant (branch). Includes a height chart with fertilizing and spraying markers.
- Full-screen photo viewer with zoom and drag.
- Smooth with many photos: lazy-loaded images, only the opened plant is built, and each plant shows its 30 most recent entries (Show more loads more).
- Create a timelapse video, each frame labeled Day N in the top-left corner.
- Soft delete: Delete only moves a photo or plant to the **Trash** (Settings tab), and the files stay in the repo. From the Trash, tap Restore to bring it back, or Delete permanently to remove the files from the repo (the Pages site gets lighter, but repo size does not shrink because the files remain in commit history). Editing a plant works as before.
- Recover photos that were hard-deleted or lost from the journal: Settings tab, Recover deleted photos, Search. The app scans commit history (deleted image files, up to about the 40 most recent commits per repo) and image files that are still in the repo but not in `data.json`. Photos rebuilt from file names may lose height, notes and tags if no older copy of `data.json` is found.
- The Settings tab has a Source code panel: GitHub link, ZIP download, copy the clone command, and links to the other repos holding photos (handy for viewers who want to clone).
- Multiple photo repos: when a repo is full, switch to a new one, and old photos still show.
- Interface in 6 languages: Vietnamese, English, Thai, Chinese, Japanese, Korean (Japanese added in 1.20.0, Korean in 1.21.0).
- Care schedule by plant type and planting date: to-do card (Done, snooze 3 days), `.ics` export, notification when the app opens. Start day, repeat interval and each task's on/off can be edited (open the plant's details in the Plants tab).
- Lily variety catalog, filtered by height, scent and flower form.
- Growing region (including California, Arkansas, British Columbia...) and elevation: tips on season, shade and cold protection. Estimates for reference only.
- Video editor: text on photos, fonts, plant colors, branch diagram, saved setting profiles.
- Edited schedules and the default region sync to `data.json`. That file is public, so others can see your region and elevation.
- 7-day weather alerts (Open-Meteo data; sends region coordinates or your custom region name). Text size and position for compare and scroll (1.15.0). History of completed care tasks (1.16.0). The 7-day table is shown open by default (1.18.0).
- Plant died or was destroyed (rodents, cats, dogs biting off seedlings...): log the event "Plant died / ended" or add the "Plant died" tag when taking a photo to end that plant's lifecycle. It stops care reminders and weather checks, keeps its journal and photos, and has a Reopen button (1.18.0).

Not done yet: QR code as a reference object, species recognition with Pl@ntNet, perspective correction of the shot, bulk AI tagging for old photos, offline recognition with a CLIP model running in the browser.

## Files in the app repo

| File | Role |
|---|---|
| `index.html` | The whole app (interface and code) |
| `manifest.webmanifest` | For installing the app to the home screen |
| `sw.js` | Service worker, helps reopen the app when offline |
| `data.json` | List of plants and journal entries. The app writes it itself, do not edit by hand |
| `icon-192.png`, `icon-512.png` | App icons |

The photo repo only needs a README when created. The `photos/` folder is created by the app.

## How it works

```
Phone (app)  --token-->  GitHub API
   |                         |
   | temporarily stores      +--> app repo:   data.json
   | photos awaiting sync    +--> photo repo: photos/<plant>/<year-month>/<id>.jpg
   | (IndexedDB)                              photos/.../<id>_t.jpg (thumbnail)
   |
   +--> open public viewing page (GitHub Pages) -> reads data.json and photos
```

- Take a photo and Save: the photo stays on the phone (marked "waiting to sync"). Tap **Sync** to push everything to GitHub in one commit.
- Writing to GitHub needs a token. Viewing photos publicly needs no login.
- Each photo entry has an `rp` field with the name of the repo holding the photo. Old photos without `rp` are understood to be in the same repo as the app.
- `data.json` structure: `plants` (id, n name, s species, d planting date, u last edited time) and `entries` (photo: id, plantId, ts, h height, note, tg tags, ai AI result, dx pest/disease diagnosis, img, th, rp; event: adds `ev`). Also `edprof` (video profiles), `careed` (edited schedules), `rg` (default region).

## Setup from scratch

1. Create the app repo (Public, tick Add a README).
2. Upload the 6 files to the repo. Settings, Pages, Deploy from a branch, branch `main`, folder `/ (root)`.
3. Create a fine-grained token: select only the needed repos, permission **Contents = Read and write**, and set an expiry.
4. Open the app link on the phone, **Settings** tab: check the account, repo name and branch. Paste the token, Save.
5. (Optional) Paste a Gemini API key from Google AI Studio. Do not enable billing if you want to stay on the free tier. Tick the automatic analysis box if you want the AI to run right when you take a photo.
6. Add to the home screen: on Android use Chrome (Install app), on iPhone use Safari (Share, Add to Home Screen).

The token and API key are stored in each phone's browser, entered once per device.

## When the photo repo is nearly full (switch to a new repo)

1. Create a new repo (Public, tick Add a README). Do not upload `index.html` into it.
2. Enable Pages for the new repo (`main`, `/ (root)`).
3. Edit the token on GitHub: add the new repo under Repository access, keeping Contents = Read and write.
4. In the app, Settings, fill the **Photo repo** box with the new repo name, Save.
5. Take photos and sync as usual. Old photos still show.
6. Keep Pages enabled on every repo that ever held photos, and do not delete old repos.

The **Check storage** button in Settings shows how many MB the photo repo uses. The app warns when it goes over about 800 MB.

## View statistics (GoatCounter)

- The GoatCounter script is at the end of `index.html`, right before `</body>`. The service is free for non-commercial use, counts views and countries, uses no cookies and shows no IPs.
- View the numbers on my statistics page (see the information table at the top).
- To exclude your own visits: open the app link with `#toggle-goatcounter` at the end, done separately for each browser or phone.
- Ad blockers may block the script, so the numbers are often lower than reality.

## Limits to remember

- A GitHub Pages site is at most 1 GB, bandwidth has a soft limit of 100 GB/month, and there is a soft limit of about 10 builds per hour. That is why the app batches a whole day into one commit.
- A repo should stay under 1 GB (under 5 GB is the strongly recommended ceiling). Deleted photos remain in git history, so size does not shrink.
- At about 150–300 KB per photo, each repo lasts about 2–3 years with 5 plants and one photo per plant per day.
- Photos are public: anyone who knows the path can view them. The token only blocks strangers from writing, not from viewing.
- GitHub Pages must not be used for commercial services.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Sync reports 401 or 403 | Token is wrong, expired, or lacks Contents permission on the right repo. Recreate or edit the token |
| Reports 422 "Update is not a fast forward" | GitHub just got a new commit so the app read an old copy. The newer app has caching off and retries automatically. If it still happens, wait about 1 minute and tap again |
| Sync reports 404 | Wrong account, repo or branch name in Settings, or the token does not include that repo |
| Sync reports 409 or the repo is empty | The repo has no commits yet. Create a README, then try again |
| A just-synced photo does not show online yet | Wait 1–2 minutes for the Pages build to finish, then reload |
| Tapping Save reports "Chưa chọn cây" (no plant chosen) | Choose a plant in the Plant box above, then tap Save again; the photo is still there. If there are no plants yet, add one in the Plants tab, then come back and Save |
| AI creates a new group even though the species exists, or picks the wrong plant | The AI named the species differently from the stored name. Choose the plant again in the Plant box before saving. If a plant was created by mistake, fix its species name or delete it in the Plants tab |
| Shows "Day ?" | The plant has no planting date. Go to the Plants tab, Edit |
| Old photos are not found by keyword | Old photos have no tags or notes. They can only be found through notes or AI results if the AI was ever run on them |
| Timelapse with many photos takes long | The video records in real time. Keep the screen on and do not switch to another app |
| AI reports a model error | Change the Gemini model name in Settings to a currently available Flash model |
| Changed phone, lost the token | Create a new token and paste it again. Photos already synced are not lost |
| Photos "waiting to sync" disappeared | Browser data was cleared before syncing. Do not clear it while photos are waiting |

## Security

- Keep the token secret, do not send or post it online. If you suspect it leaked, revoke it at GitHub Settings, Fine-grained tokens, then create a new one.
- The free Gemini tier lets Google use the data to improve its products. If you do not want to send photos, turn off automatic analysis and do not tap the AI button.
- Do not put the Gemini key in code or commit it to a repo. If you suspect it leaked, delete the key in AI Studio and create a new one.

## Backup

- Photos and data live in GitHub repos. Download them regularly with Code, Download ZIP for each repo (the app repo and the photo repos).

## My change log

- (write the date and what was done: created repo, changed photo repo, changed token...)
- 03/12/2026: README updated for the app version with search, feature tags, automatic AI on capture, multiple photo repos.
- 03/12/2026: Taking a photo no longer requires choosing a plant first (you can choose after taking it). With automatic AI on, the plant is picked by species, and a new species creates a new group automatically. `index.html` was edited, upload it over the one in the app repo.
- 14/12/2026: Version 1.14.0: new regions and elevation, editable care schedule, settings sync. Upload `index.html` over the old one.
- 14/12/2026: Version 1.18.0: 7-day weather table open by default; new "Plant died / ended" event and tag to end a plant's lifecycle (with Reopen). Upload `index.html` over the old one.
- 14/12/2026: Version 1.19.0: new Japan regions: Osaka/Kansai, Sapporo/Hokkaido, Fukuoka/Kyushu, Matsuyama/Shikoku. Upload `index.html` over the old one.
- 14/12/2026: Version 1.20.0: added a Japanese interface (pick it in the language box). Upload `index.html` over the old one.
- 14/12/2026: Version 1.21.0: added a Korean interface (pick it in the language box) and a Korean README section. Upload `index.html` over the old one.


---

<a id="th"></a>

<p align="center">
  <a href="#vi">Tiếng Việt</a>
  &nbsp;|&nbsp;
  <a href="#en">English</a>
  &nbsp;|&nbsp;
  <b>ภาษาไทย</b>
  &nbsp;|&nbsp;
  <a href="#zh">中文</a>
  &nbsp;|&nbsp;
  <a href="#ja">日本語</a>
  &nbsp;|&nbsp;
  <a href="#ko">한국어</a>
</p>

# บันทึกต้นไม้ (PWA ที่รันบน GitHub Pages)

เว็บแอปสำหรับถ่ายภาพ วัดความสูง และติดตามการเจริญเติบโตของต้นไม้ทุกวัน ไม่มีเซิร์ฟเวอร์แยกต่างหาก: หน้าจอทำงานบน GitHub Pages ส่วนรูปภาพและข้อมูลเก็บไว้ใน repo ของ GitHub โดยตรง

> แอปรองรับ 6 ภาษา (เวียดนาม อังกฤษ ไทย จีน ญี่ปุ่น เกาหลี) ชื่อปุ่มและแท็บด้านล่างเขียนเป็นภาษาไทยพร้อมป้ายภาษาเวียดนามในวงเล็บตามตารางนี้

| ป้ายในแอป (เวียดนาม) | ภาษาไทย |
|---|---|
| Cây | ต้นไม้ (แท็บ) |
| Nhật ký | บันทึก (แท็บ) |
| Cài đặt | ตั้งค่า (แท็บ) |
| Đồng bộ | ซิงค์ |
| Lưu | บันทึก |
| Lưu sự kiện | บันทึกกิจกรรม |
| Sửa | แก้ไข |
| Xóa / Xóa hẳn | ลบ / ลบถาวร |
| Khôi phục | กู้คืน |
| Thùng rác | ถังขยะ |
| Xem thêm | ดูเพิ่ม |
| AI phân tích | AI วิเคราะห์ |
| Chất lượng ảnh | คุณภาพรูป |
| Repo lưu ảnh | Repo เก็บรูป |
| Kiểm tra dung lượng | ตรวจสอบพื้นที่ |
| Khôi phục ảnh đã xóa | กู้คืนรูปที่ลบแล้ว |
| Mã nguồn | ซอร์สโค้ด |

## ข้อมูลของฉัน (กรอกเมื่อใช้งาน)

| รายการ | ค่า |
|---|---|
| บัญชี GitHub | |
| Repo ของแอป (มี `index.html`) | |
| ลิงก์แอป | `https://<บัญชี>.github.io/<repo-แอป>/` |
| Repo รูปที่ใช้อยู่ | |
| Repo รูปเก่า | |
| โทเค็นหมดอายุวันที่ | |
| หน้าสถิติการเข้าชม | https://mothai3shigo.goatcounter.com (ต้องเข้าสู่ระบบ) |
| วันที่เริ่มใช้ | |

อย่าเขียนโทเค็นหรือ API key ลงในไฟล์นี้

## ฟีเจอร์

- เพิ่มต้นไม้: ชื่อ ชนิดพืช วันที่ปลูก ต้นไม้ชนิดเดียวกันจะถูกจัดเป็นกลุ่มเดียวกัน
- ถ่ายภาพด้วยกล้องโทรศัพท์ (เปิดแอปกล้องของเครื่อง การโฟกัสจึงเป็นหน้าที่ของเครื่อง) หรือเลือกรูปที่มีอยู่ในเครื่อง แอปย่อรูปอัตโนมัติตามหัวข้อคุณภาพรูปในตั้งค่า: ประหยัด 1280 px, สมดุล 1600 px (ค่าเริ่มต้น), คมชัดขึ้น 2000 px ภาพย่อ 400 px การเลือกต้นไม้ในช่องต้นไม้ทำก่อนหรือหลังถ่ายภาพก็ได้: ช่องนี้ว่างเป็นค่าเริ่มต้น หากกดบันทึกโดยยังไม่เลือก แอปจะเตือนและเก็บรูปที่กำลังทำอยู่ไว้ (ถ้ารีโหลดหรือปิดหน้าก่อนบันทึกจะหายและต้องถ่ายใหม่)
- วัดความสูง: แตะ 2 จุดบนวัตถุอ้างอิง (เช่น ตลับเมตร) แล้วกรอกระยะจริง จากนั้นแตะที่โคนและยอดของต้นไม้ หรือพิมพ์ค่า cm เองก็ได้
- แสดง "Day N" นับจากวันที่ปลูก ถ้าแก้วันที่ปลูก รูปเก่าทุกรูปจะเปลี่ยนตามอัตโนมัติ
- AI (Gemini, ไม่บังคับ): เดาชนิดพืชและระยะการเจริญเติบโต อ่านตัวเลขบนไม้บรรทัด และแนะนำแท็บลักษณะ ผลลัพธ์ใช้อ้างอิงเท่านั้น และฉันยืนยันก่อนบันทึกเสมอ เปิดการวิเคราะห์อัตโนมัติทันทีที่ถ่ายภาพได้ (แท็บตั้งค่า) เมื่อเปิดโหมดอัตโนมัติ AI จะเลือกกลุ่มต้นไม้ให้ด้วย: ถ้าชนิดพืชตรงกับที่มีอยู่แล้วจะเลือกต้นนั้น (ถ้ามีหลายต้นชนิดเดียวกันจะเลือกต้นที่ถ่ายล่าสุด) ถ้าเป็นชนิดใหม่จะสร้างกลุ่มและต้นไม้ใหม่ตั้งชื่อตามชนิดพืช (วันที่ปลูกตั้งเป็นวันที่ถ่าย แก้ภายหลังได้ในแท็บต้นไม้) ถ้าจำแนกชนิดไม่ได้จะใส่ในกลุ่ม "Chưa rõ loài" (ไม่ทราบชนิด) ถ้า AI รายงานข้อผิดพลาดจะไม่สร้างอะไรเอง ให้เลือกต้นไม้ด้วยตนเอง แอปส่งรายการชนิดพืชที่มีอยู่ไปให้ AI ด้วย เพื่อให้ตอบชื่อตรงกันและไม่สร้างซ้ำ สามารถเปลี่ยนต้นไม้ในช่องต้นไม้ได้ก่อนบันทึก ปุ่ม "AI วิเคราะห์" ที่กดเองจะแสดงผลลัพธ์เท่านั้น ไม่เปลี่ยนกลุ่ม
- วินิจฉัยศัตรูพืชและโรคด้วย AI (ใบไหม้ ใบเหลือง เพลี้ยอ่อน เพลี้ยไฟ...): แสดงความเป็นไปได้สูงสุด 3 ข้อ วิธีตรวจเพิ่มเติม และแนวทางจัดการ โดยให้ความสำคัญกับวิธีที่ไม่ใช้สารเคมีก่อน ใช้อ้างอิงเท่านั้น ไม่ระบุชื่อยาหรือปริมาณ ผลลัพธ์บันทึกแยกตามรูป และค้นหาได้
- แท็กลักษณะตอนถ่ายภาพ: ใบอ่อน ใบเหี่ยว ใบเหลือง ออกตา ออกดอก ออกผล ศัตรูพืช/โรค หรือพิมพ์แท็กอื่นเอง ใช้สำหรับค้นหาภายหลัง
- ค้นหาในแท็บบันทึก: ตามคำสำคัญ (บันทึกย่อ แท็ก ชนิดพืช ผลลัพธ์ AI กิจกรรม; ไม่ต้องพิมพ์วรรณยุกต์/เครื่องหมายกำกับ) และตามช่วงวันที่ ในต้นไม้ทั้งหมดหรือต้นเดียว ใต้ช่องค้นหามีแท็กที่ใช้บ่อย (พร้อมจำนวนครั้ง) แตะเพื่อค้นหาเร็วเมื่อจำได้แค่ลาง ๆ
- บันทึกกิจกรรมใส่ปุ๋ยและพ่นยาตามวันที่ (ใช้กับต้นไม้ทุกต้นชนิดเดียวกันได้) บันทึกเมื่อกดบันทึกกิจกรรมเท่านั้น
- รายการของต้นไม้ต้นเดียวกันในวันเดียวกัน (รูป ใส่ปุ๋ย พ่นยา) จะอยู่ด้านเดียวกัน โดยรูปอยู่ก่อนกิจกรรม
- บันทึก: ไทม์ไลน์แบบซิกแซกต่อต้นไม้ (รูปอยู่ด้านหนึ่งของแกน วันที่ Day ความสูง และบันทึกย่ออยู่อีกด้าน) จัดกลุ่มตามชนิดพืช (ลำต้น) แล้วตามต้นไม้ (กิ่ง) มีกราฟความสูงพร้อมเส้นแสดงการใส่ปุ๋ยและพ่นยา
- ตัวดูรูปเต็มจอ ซูมและลากได้
- ลื่นไหลแม้มีรูปจำนวนมาก: โหลดรูปแบบ lazy สร้างเฉพาะต้นไม้ที่เปิดอยู่ และแต่ละต้นแสดง 30 รายการล่าสุด (ปุ่มดูเพิ่มเพื่อโหลดเพิ่ม)
- สร้างวิดีโอไทม์แลปส์ ทุกเฟรมมีป้าย Day N ที่มุมซ้ายบน
- ลบแบบอ่อน: ปุ่มลบเพียงย้ายรูปหรือต้นไม้ไปที่ **ถังขยะ** (แท็บตั้งค่า) ไฟล์ยังอยู่ใน repo จากถังขยะกดกู้คืนเพื่อนำกลับมา หรือลบถาวรเพื่อลบไฟล์ออกจาก repo (หน้า Pages เบาลง แต่ขนาด repo ไม่ลดเพราะไฟล์ยังอยู่ในประวัติ commit) การแก้ไขต้นไม้ยังใช้ได้เหมือนเดิม
- กู้คืนรูปที่ถูกลบถาวรหรือหายจากบันทึก: แท็บตั้งค่า กู้คืนรูปที่ลบแล้ว ค้นหา แอปสแกนประวัติ commit (ไฟล์รูปที่ถูกลบ สูงสุดประมาณ 40 commit ล่าสุดต่อ repo) และไฟล์รูปที่ยังอยู่ใน repo แต่ไม่มีใน `data.json` รูปที่สร้างกลับจากชื่อไฟล์อาจสูญเสียความสูง บันทึกย่อ และแท็ก หากไม่พบ `data.json` ฉบับเก่า
- แท็บตั้งค่ามีกรอบซอร์สโค้ด: ลิงก์ GitHub ดาวน์โหลด ZIP คัดลอกคำสั่ง clone และลิงก์ repo อื่นที่เก็บรูป (สะดวกสำหรับผู้ชมที่อยากทำ clone)
- หลาย repo รูป: เมื่อ repo เต็มให้เปลี่ยนไปใช้ repo ใหม่ รูปเก่ายังแสดงได้
- หน้าจอ 6 ภาษา: เวียดนาม อังกฤษ ไทย จีน ญี่ปุ่น เกาหลี (เพิ่มภาษาญี่ปุ่นในเวอร์ชัน 1.20.0 และภาษาเกาหลีในเวอร์ชัน 1.21.0)
- ตารางดูแลตามชนิดต้นไม้และวันปลูก: การ์ดงานที่ต้องทำ (เสร็จ เลื่อน 3 วัน) ส่งออกไฟล์ `.ics` และแจ้งเตือนเมื่อเปิดแอป แก้วันเริ่ม รอบทำซ้ำ และเปิด/ปิดแต่ละงานได้ (เปิดรายละเอียดต้นไม้ในแท็บต้นไม้)
- รายการพันธุ์ลิลลี่ กรองตามความสูง กลิ่น และรูปดอก
- พื้นที่ปลูก (รวมแคลิฟอร์เนีย อาร์คันซอ บริติชโคลัมเบีย...) และความสูง: คำแนะนำฤดูปลูก การพรางแสง และกันหนาว เป็นค่าประมาณเพื่ออ้างอิง
- ตัวตัดต่อวิดีโอ: ข้อความบนรูป ฟอนต์ สีต้นไม้ แผนภาพกิ่ง และโปรไฟล์การตั้งค่า
- รอบดูแลที่แก้ไขและพื้นที่เริ่มต้นจะซิงค์ไปที่ `data.json` ซึ่งเป็นสาธารณะ ผู้อื่นจึงเห็นพื้นที่และความสูงที่เลือก
- เตือนสภาพอากาศ 7 วัน (ข้อมูล Open-Meteo ส่งพิกัดพื้นที่หรือชื่อพื้นที่ที่กำหนดเอง) ปรับขนาดและตำแหน่งข้อความในส่วนเปรียบเทียบ เลื่อน (1.15.0) ประวัติงานที่ทำแล้ว (1.16.0) ตาราง 7 วันแสดงเปิดไว้เลย (1.18.0)
- ต้นไม้ตายหรือถูกทำลาย (หนู แมว สุนัขกัดต้นอ่อน...): บันทึกเหตุการณ์ "ต้นไม้ตาย / สิ้นสุด" หรือใส่แท็ก "ต้นไม้ตาย" ตอนถ่ายภาพ เพื่อจบวงจรชีวิตต้นนั้น จะไม่มีการเตือนงานดูแลและไม่นับอากาศอีก บันทึกและรูปเก่ายังอยู่ และมีปุ่มเปิดใหม่ (1.18.0)

ยังไม่ได้ทำ: QR code เป็นวัตถุอ้างอิง การจำแนกชนิดพืชด้วย Pl@ntNet การปรับมุมภาพให้ตรง การติดแท็ก AI ให้รูปเก่าเป็นชุด การจำแนกแบบออฟไลน์ด้วยโมเดล CLIP ที่รันในเบราว์เซอร์

## ไฟล์ใน repo ของแอป

| ไฟล์ | หน้าที่ |
|---|---|
| `index.html` | แอปทั้งหมด (หน้าจอและโค้ด) |
| `manifest.webmanifest` | สำหรับติดตั้งแอปบนหน้าจอหลัก |
| `sw.js` | Service worker ช่วยให้เปิดซ้ำได้เมื่อไม่มีเน็ต |
| `data.json` | รายการต้นไม้และรายการบันทึก แอปเขียนเอง ห้ามแก้ด้วยมือ |
| `icon-192.png`, `icon-512.png` | ไอคอนแอป |

Repo รูปต้องการแค่ README ตอนสร้าง โฟลเดอร์ `photos/` แอปสร้างเอง

## หลักการทำงาน

```
โทรศัพท์ (แอป)  --โทเค็น-->  GitHub API
   |                            |
   | เก็บรูปที่รอซิงค์ชั่วคราว    +--> repo แอป:    data.json
   | (IndexedDB)                +--> repo รูป:    photos/<ต้นไม้>/<ปี-เดือน>/<id>.jpg
   |                                              photos/.../<id>_t.jpg (ภาพย่อ)
   |
   +--> เปิดหน้าดูสาธารณะ (GitHub Pages) -> อ่าน data.json และรูป
```

- ถ่ายภาพแล้วบันทึก: รูปอยู่ในเครื่อง (ระบุว่า "รอซิงค์") กด **ซิงค์** เพื่อส่งขึ้น GitHub ใน commit เดียว
- การเขียนลง GitHub ต้องใช้โทเค็น การดูรูปแบบสาธารณะไม่ต้องเข้าสู่ระบบ
- รายการรูปแต่ละรายการมีฟิลด์ `rp` ระบุชื่อ repo ที่เก็บรูป รูปเก่าที่ไม่มี `rp` แอปถือว่าอยู่ใน repo เดียวกับแอป
- โครงสร้าง `data.json`: `plants` (id, n ชื่อ, s ชนิดพืช, d วันที่ปลูก, u เวลาที่แก้ไข) และ `entries` (รูป: id, plantId, ts, h ความสูง, note, tg แท็ก, ai ผลลัพธ์ AI, dx ผลวินิจฉัยศัตรูพืช/โรค, img, th, rp; กิจกรรม: เพิ่ม `ev`) และมี `edprof`, `careed`, `rg` (โปรไฟล์วิดีโอ รอบที่แก้ไข พื้นที่เริ่มต้น)

## ติดตั้งตั้งแต่ต้น

1. สร้าง repo แอป (Public, ติ๊ก Add a README)
2. อัปโหลดไฟล์ 6 ไฟล์ลง repo Settings, Pages, Deploy from a branch, สาขา `main`, โฟลเดอร์ `/ (root)`
3. สร้าง fine-grained token: เลือกเฉพาะ repo ที่ต้องใช้ สิทธิ์ **Contents = Read and write** และกำหนดวันหมดอายุ
4. เปิดลิงก์แอปบนโทรศัพท์ แท็บ **ตั้งค่า**: ตรวจสอบบัญชี ชื่อ repo และสาขา วางโทเค็น แล้วบันทึก
5. (ไม่บังคับ) วาง Gemini API key ที่ขอจาก Google AI Studio อย่าเปิด billing หากต้องการใช้แพ็กเกจฟรี ติ๊กช่องวิเคราะห์อัตโนมัติหากต้องการให้ AI ทำงานทันทีที่ถ่ายภาพ
6. เพิ่มลงหน้าจอหลัก: Android ใช้ Chrome (ติดตั้งแอป), iPhone ใช้ Safari (แชร์, เพิ่มลงหน้าจอโฮม)

โทเค็นและ API key เก็บในเบราว์เซอร์ของแต่ละเครื่อง กรอกครั้งเดียวต่อเครื่อง

## เมื่อ repo รูปใกล้เต็ม (เปลี่ยนไป repo ใหม่)

1. สร้าง repo ใหม่ (Public, ติ๊ก Add a README) อย่าอัปโหลด `index.html` เข้าไป
2. เปิด Pages ให้ repo ใหม่ (`main`, `/ (root)`)
3. แก้โทเค็นบน GitHub: เพิ่ม repo ใหม่ใน Repository access โดยคงสิทธิ์ Contents = Read and write
4. ในแอป ตั้งค่า กรอกชื่อ repo ใหม่ในช่อง **Repo เก็บรูป** แล้วบันทึก
5. ถ่ายภาพและซิงค์ตามปกติ รูปเก่ายังแสดงอยู่
6. เปิด Pages ไว้ในทุก repo ที่เคยเก็บรูป และอย่าลบ repo เก่า

ปุ่ม **ตรวจสอบพื้นที่** ในตั้งค่าแสดงว่า repo รูปใช้ไปกี่ MB แอปเตือนเมื่อเกินประมาณ 800 MB

## สถิติการเข้าชม (GoatCounter)

- สคริปต์ GoatCounter อยู่ท้ายสุดของ `index.html` ก่อน `</body>` บริการฟรีสำหรับการใช้งานที่ไม่ใช่เชิงพาณิชย์ นับจำนวนการเข้าชมและประเทศ ไม่ใช้คุกกี้ และไม่แสดง IP
- ดูตัวเลขที่หน้าสถิติของฉัน (ดูตารางข้อมูลด้านบนของไฟล์)
- ไม่นับการเข้าชมของตัวเอง: เปิดลิงก์แอปพร้อมต่อท้าย `#toggle-goatcounter` ทำแยกสำหรับแต่ละเบราว์เซอร์หรือโทรศัพท์
- โปรแกรมบล็อกโฆษณาอาจบล็อกสคริปต์ ตัวเลขจึงมักต่ำกว่าความเป็นจริง

## ข้อจำกัดที่ต้องจำ

- ไซต์ GitHub Pages ใหญ่สุด 1 GB แบนด์วิดท์มีขีดจำกัดแบบยืดหยุ่น 100 GB/เดือน และขีดจำกัดแบบยืดหยุ่นประมาณ 10 บิลด์ต่อชั่วโมง ด้วยเหตุนี้แอปจึงรวมทั้งวันไว้ใน commit เดียว
- Repo ควรมีขนาดต่ำกว่า 1 GB (ต่ำกว่า 5 GB คือระดับที่แนะนำอย่างยิ่ง) รูปที่ลบแล้วยังอยู่ในประวัติ git ขนาดจึงไม่ลดลง
- รูปขนาดประมาณ 150–300 KB ใช้ได้ประมาณ 2–3 ปีต่อ repo เมื่อมี 5 ต้น ต้นละ 1 รูปต่อวัน
- รูปเป็นสาธารณะ: ใครรู้พาธก็ดูได้ โทเค็นกันเฉพาะคนแปลกหน้าไม่ให้เขียน ไม่ได้กันไม่ให้ดู
- ห้ามใช้ GitHub Pages สำหรับบริการเชิงพาณิชย์

## แก้ปัญหา

| อาการ | วิธีแก้ |
|---|---|
| ซิงค์แจ้ง 401 หรือ 403 | โทเค็นผิด หมดอายุ หรือไม่มีสิทธิ์ Contents ใน repo ที่ถูกต้อง สร้างใหม่หรือแก้โทเค็น |
| แจ้ง 422 "Update is not a fast forward" | GitHub เพิ่งมี commit ใหม่ แอปจึงอ่านได้ฉบับเก่า แอปเวอร์ชันใหม่ปิดแคชและลองใหม่อัตโนมัติ ถ้ายังเจอ ให้รอประมาณ 1 นาทีแล้วกดอีกครั้ง |
| ซิงค์แจ้ง 404 | ชื่อบัญชี repo หรือสาขาในตั้งค่าไม่ถูกต้อง หรือโทเค็นไม่ครอบคลุม repo นั้น |
| ซิงค์แจ้ง 409 หรือ repo ว่าง | Repo ยังไม่มี commit สร้าง README แล้วลองใหม่ |
| รูปที่เพิ่งซิงค์ยังไม่ขึ้นบนเว็บ | รอ 1–2 นาทีให้ Pages บิลด์เสร็จแล้วโหลดหน้าใหม่ |
| กดบันทึกแล้วแจ้ง "Chưa chọn cây" (ยังไม่ได้เลือกต้นไม้) | เลือกต้นไม้ในช่องต้นไม้ด้านบนแล้วกดบันทึกอีกครั้ง รูปยังอยู่ ถ้ายังไม่มีต้นไม้ ให้เพิ่มในแท็บต้นไม้ แล้วกลับมากดบันทึก |
| AI สร้างกลุ่มใหม่ทั้งที่มีชนิดพืชนั้นอยู่แล้ว หรือเลือกต้นผิด | AI ตั้งชื่อชนิดพืชไม่ตรงกับชื่อที่เก็บไว้ ให้เลือกต้นไม้ใหม่ในช่องต้นไม้ก่อนบันทึก หากสร้างต้นผิดพลาด ให้แก้ชื่อชนิดพืชหรือลบในแท็บต้นไม้ |
| แสดง "Day ?" | ต้นไม้ยังไม่มีวันที่ปลูก ไปที่แท็บต้นไม้ แก้ไข |
| ค้นหารูปเก่าด้วยคำสำคัญไม่เจอ | รูปเก่ายังไม่มีแท็กหรือบันทึกย่อ ค้นเจอได้ผ่านบันทึกย่อหรือผลลัพธ์ AI ก็ต่อเมื่อเคยรัน AI |
| ไทม์แลปส์รูปเยอะใช้เวลานาน | วิดีโอบันทึกแบบเรียลไทม์ ให้เปิดหน้าจอค้างไว้และอย่าสลับไปแอปอื่น |
| AI แจ้งข้อผิดพลาดของโมเดล | เปลี่ยนชื่อโมเดล Gemini ในตั้งค่าเป็นโมเดล Flash ที่ใช้ได้ในปัจจุบัน |
| เปลี่ยนโทรศัพท์ โทเค็นหาย | สร้างโทเค็นใหม่แล้ววางอีกครั้ง รูปที่ซิงค์แล้วไม่หาย |
| รูปที่ "รอซิงค์" หายไป | ล้างข้อมูลเบราว์เซอร์ก่อนซิงค์ อย่าล้างขณะยังมีรูปรอซิงค์ |

## ความปลอดภัย

- เก็บโทเค็นเป็นความลับ อย่าส่งหรือโพสต์ลงอินเทอร์เน็ต หากสงสัยว่ารั่ว ให้ยกเลิก (revoke) ที่ GitHub Settings, Fine-grained tokens แล้วสร้างใหม่
- แพ็กเกจฟรีของ Gemini อนุญาตให้ Google นำข้อมูลไปปรับปรุงผลิตภัณฑ์ หากไม่ต้องการส่งรูป ให้ปิดการวิเคราะห์อัตโนมัติและอย่ากดปุ่ม AI
- อย่าใส่ Gemini key ในโค้ดหรือ commit ขึ้น repo หากสงสัยว่ารั่ว ให้ลบ key ใน AI Studio แล้วสร้างใหม่

## สำรองข้อมูล

- รูปและข้อมูลอยู่ใน repo GitHub ดาวน์โหลดเป็นระยะด้วย Code, Download ZIP ของแต่ละ repo (repo แอปและ repo รูป)

## บันทึกการเปลี่ยนแปลงของฉัน

- (เขียนวันที่และสิ่งที่ทำ: สร้าง repo เปลี่ยน repo รูป เปลี่ยนโทเค็น...)
- 03/12/2026: อัปเดต README ตามแอปเวอร์ชันที่มีการค้นหา แท็กลักษณะ AI อัตโนมัติตอนถ่ายภาพ และหลาย repo รูป
- 03/12/2026: ถ่ายภาพไม่ต้องเลือกต้นไม้ก่อนอีกต่อไป (เลือกหลังถ่ายได้) เมื่อเปิด AI อัตโนมัติ จะเลือกต้นไม้ตามชนิดพืช และถ้าเป็นชนิดใหม่จะสร้างกลุ่มใหม่ให้เอง แก้ไข `index.html` แล้ว ให้อัปโหลดทับไฟล์ใน repo แอป
- 14/12/2026: เวอร์ชัน 1.14.0: เพิ่มพื้นที่และความสูง แก้รอบดูแลได้ ซิงค์การตั้งค่า อัปโหลด `index.html` ทับ
- 14/12/2026: เวอร์ชัน 1.18.0: ตารางอากาศ 7 วันเปิดไว้เลย เพิ่มเหตุการณ์/แท็ก "ต้นไม้ตาย" เพื่อจบวงจรชีวิตต้นไม้ (มีปุ่มเปิดใหม่) อัปโหลด `index.html` ทับ
- 14/12/2026: เวอร์ชัน 1.19.0: เพิ่มพื้นที่ในญี่ปุ่น: โอซากะ/คันไซ ซัปโปโร/ฮอกไกโด ฟุกุโอกะ/คิวชู มัตสึยามะ/ชิโกกุ อัปโหลด `index.html` ทับ
- 14/12/2026: เวอร์ชัน 1.20.0: เพิ่มหน้าจอภาษาญี่ปุ่น (เลือกในช่องภาษา) อัปโหลด `index.html` ทับ
- 14/12/2026: เวอร์ชัน 1.21.0: เพิ่มหน้าจอภาษาเกาหลี (เลือกในช่องภาษา) และส่วน README ภาษาเกาหลี อัปโหลด `index.html` ทับ


---

<a id="zh"></a>

<p align="center">
  <a href="#vi">Tiếng Việt</a>
  &nbsp;|&nbsp;
  <a href="#en">English</a>
  &nbsp;|&nbsp;
  <a href="#th">ภาษาไทย</a>
  &nbsp;|&nbsp;
  <b>中文</b>
  &nbsp;|&nbsp;
  <a href="#ja">日本語</a>
  &nbsp;|&nbsp;
  <a href="#ko">한국어</a>
</p>

# 植物日记（运行在 GitHub Pages 上的 PWA）

一个用来拍照、测量高度并每天记录植物生长情况的网页应用。没有独立服务器：界面运行在 GitHub Pages 上，照片和数据直接存放在 GitHub 仓库中。

> 应用支持 6 种语言（越南语、英语、泰语、中文、日语、韩语）。下表列出应用内标签与中文的对照，下文的按钮和标签名称均使用中文。

| 应用内标签（越南语） | 中文 |
|---|---|
| Cây | 植物（标签页） |
| Nhật ký | 日记（标签页） |
| Cài đặt | 设置（标签页） |
| Đồng bộ | 同步 |
| Lưu | 保存 |
| Lưu sự kiện | 保存事件 |
| Sửa | 编辑 |
| Xóa / Xóa hẳn | 删除 / 彻底删除 |
| Khôi phục | 恢复 |
| Thùng rác | 回收站 |
| Xem thêm | 查看更多 |
| AI phân tích | AI 分析 |
| Chất lượng ảnh | 照片质量 |
| Repo lưu ảnh | 照片仓库 |
| Kiểm tra dung lượng | 检查容量 |
| Khôi phục ảnh đã xóa | 恢复已删除的照片 |
| Mã nguồn | 源代码 |

## 我的信息（使用时填写）

| 项目 | 内容 |
|---|---|
| GitHub 账号 | |
| 应用仓库（含 `index.html`） | |
| 应用链接 | `https://<账号>.github.io/<应用仓库>/` |
| 当前使用的照片仓库 | |
| 旧的照片仓库 | |
| 令牌到期日 | |
| 访问统计页面 | https://mothai3shigo.goatcounter.com （需要登录） |
| 开始使用日期 | |

请勿把令牌或 API key 写进此文件。

## 功能

- 添加植物：名称、品种、种植日期。同品种的植物会归为一组。
- 用手机相机拍照（会打开手机自带的相机应用，对焦由手机处理），或从手机里选择已有照片。应用会按设置中的照片质量自动缩小：节省 1280 px，均衡 1600 px（默认），更清晰 2000 px。缩略图 400 px。在“植物”框中选择植物，可以在拍照之前或之后进行：该框默认为空，如果没选就点保存，应用会提醒并保留正在处理的照片（如果保存前刷新或关闭页面，照片会丢失，需要重拍）。
- 测量高度：在参照物（例如卷尺）上点两个点并输入实际距离，然后点植物的根部和顶端。也可以手动输入厘米数。
- 显示从种植日期起算的“Day N”。修改种植日期后，所有旧照片会自动跟着更新。
- AI（Gemini，可选）：猜测品种和生长阶段，读取尺子上的数字，并建议特征标签。结果仅供参考，保存前由我确认。可以在设置标签页中开启拍照时自动分析。开启自动模式后，AI 还会自己选择植物分组：品种与已有的相同就选中那株植物（同品种有多株时选最近拍过的那株）；新品种则新建一个以品种命名的分组和植物（种植日期设为拍照日期，之后可在植物标签页修改）；识别不出品种则归入“Chưa rõ loài”（品种不明）组。如果 AI 报错，不会自动创建任何东西，请手动选择植物。应用会把已有品种的列表一并发给 AI，让它返回完全一致的名称，避免重复。保存前可以在“植物”框中更改。手动点“AI 分析”按钮只显示结果，不会改变分组。
- AI 病虫害诊断（叶片灼伤、发黄、蚜虫、蓟马……）：最多列出 3 种可能、进一步检查的方法和处理方向，优先不使用化学药剂。仅供参考，不给出药品名称或剂量。结果按每张照片保存，可以搜索。
- 拍照时的特征标签：嫩叶、叶片萎蔫、发黄、现蕾、开花、结果、病虫害，也可以自己输入标签。用于日后搜索。
- 在日记标签页搜索：可按关键词（备注、标签、品种、AI 结果、事件；无需输入越南语声调符号）和日期范围，在所有植物或单株植物中搜索。搜索框下方有常用标签（附次数），只记得大概时点一下就能快速搜索。
- 按日期记录施肥、喷药事件（可应用于同品种的所有植物）。只有点击保存事件才会记录。
- 同一株植物同一天的记录（照片、施肥、喷药）位于同一侧，照片排在事件之前。
- 日记：每株植物一条之字形时间线（照片在轴的一侧，日期、Day、高度和备注在另一侧），按品种（树干）再按植物（树枝）分组。带有高度曲线图，并标出施肥和喷药的位置。
- 全屏照片查看器，支持缩放和拖动。
- 照片很多时也流畅：图片懒加载，只构建当前展开的植物，每株植物显示最近 30 条记录（点“查看更多”加载更多）。
- 生成延时摄影视频，每一帧左上角带有 Day N 标签。
- 软删除：点删除只会把照片或植物移入**回收站**（设置标签页），文件仍留在仓库里。在回收站中点恢复即可找回，或点彻底删除把文件从仓库中删去（Pages 站点会变轻，但仓库体积不会减少，因为文件仍在提交历史中）。编辑植物的功能与以前相同。
- 恢复被彻底删除或从日记中丢失的照片：设置标签页，恢复已删除的照片，搜索。应用会扫描提交历史（已被删除的图片文件，每个仓库最多约最近 40 次提交），以及仍在仓库里但不在 `data.json` 中的图片文件。如果找不到旧版 `data.json`，根据文件名重建的照片可能会丢失高度、备注和标签。
- 设置标签页有源代码面板：GitHub 链接、下载 ZIP、复制 clone 命令，以及其他存放照片的仓库链接（方便想 clone 的访客）。
- 多个照片仓库：仓库满了就换到新仓库，旧照片仍然可以显示。
- 界面支持 6 种语言：越南语、英语、泰语、中文、日语、韩语（1.20.0 版新增日语，1.21.0 版新增韩语）。
- 按植物类型和种植日期的养护日程：待办卡片（完成、推迟 3 天）、导出 `.ics`、打开应用时通知。可修改起始天数、重复间隔、开关每项任务（在植物标签页展开植物详情）。
- 百合品种目录，可按高度、香味、花型筛选。
- 种植地区（含加利福尼亚、阿肯色、不列颠哥伦比亚等）和海拔：给出种植季节、遮阳、防寒建议，仅为估算参考。
- 视频编辑器：照片文字、字体、植物颜色、分支图、配置档案。
- 修改后的周期和默认地区会同步到 `data.json`。该文件是公开的，他人可以看到你选的地区和海拔。
- 7 天天气预警（Open-Meteo 数据；会发送地区坐标或自定义地区名）。对比、滚动可调文字大小和位置（1.15.0）。已完成养护任务记录（1.16.0）。7 天表格默认展开（1.18.0）。
- 植株死亡或被破坏（老鼠、猫、狗咬断幼苗等）：记录事件“植株死亡 / 结束”，或拍照时加上“植株死亡”标签，即可结束该植株的生命周期。之后不再提醒养护、不再计入天气，日记和旧照片保留，并有“重新开启”按钮（1.18.0）。

尚未实现：二维码作为参照物、用 Pl@ntNet 识别品种、拍摄角度校正、为旧照片批量添加 AI 标签、用在浏览器中运行的 CLIP 模型进行离线识别。

## 应用仓库中的文件

| 文件 | 作用 |
|---|---|
| `index.html` | 整个应用（界面和代码） |
| `manifest.webmanifest` | 用于把应用安装到主屏幕 |
| `sw.js` | Service worker，帮助断网时重新打开 |
| `data.json` | 植物和日记记录列表。由应用自己写入，不要手动修改 |
| `icon-192.png`、`icon-512.png` | 应用图标 |

照片仓库创建时只需要一个 README。`photos/` 文件夹由应用自动创建。

## 工作原理

```
手机（应用）  --令牌-->  GitHub API
   |                        |
   | 临时保存待同步的照片    +--> 应用仓库:  data.json
   | (IndexedDB)            +--> 照片仓库:  photos/<植物>/<年-月>/<id>.jpg
   |                                        photos/.../<id>_t.jpg（缩略图）
   |
   +--> 打开公开查看页面（GitHub Pages）-> 读取 data.json 和照片
```

- 拍照并保存：照片先留在手机上（标记为“待同步”）。点**同步**，会把所有内容用一次提交推送到 GitHub。
- 写入 GitHub 需要令牌。公开查看照片不需要登录。
- 每条照片记录有 `rp` 字段，写明存放照片的仓库名。没有 `rp` 的旧照片，应用认为它们与应用在同一个仓库。
- `data.json` 结构：`plants`（id、n 名称、s 品种、d 种植日期、u 最后修改时间）和 `entries`（照片：id、plantId、ts、h 高度、note、tg 标签、ai AI 结果、dx 病虫害诊断、img、th、rp；事件：增加 `ev`）。另有 `edprof`（视频配置）、`careed`（修改过的周期）、`rg`（默认地区）。

## 从零开始安装

1. 创建应用仓库（Public，勾选 Add a README）。
2. 把 6 个文件上传到仓库。Settings，Pages，Deploy from a branch，分支 `main`，目录 `/ (root)`。
3. 创建 fine-grained token：只选需要的仓库，权限 **Contents = Read and write**，并设置有效期。
4. 在手机上打开应用链接，进入**设置**标签页：检查账号、仓库名和分支。粘贴令牌，保存。
5. （可选）粘贴从 Google AI Studio 获取的 Gemini API key。如果想使用免费额度，请不要开启 billing。如果希望拍照时 AI 立即运行，请勾选自动分析。
6. 添加到主屏幕：Android 用 Chrome（安装应用），iPhone 用 Safari（分享，添加到主屏幕）。

令牌和 API key 保存在每部手机的浏览器中，每台设备输入一次。

## 照片仓库快满时（换到新仓库）

1. 创建新仓库（Public，勾选 Add a README）。不要把 `index.html` 上传进去。
2. 为新仓库开启 Pages（`main`，`/ (root)`）。
3. 在 GitHub 上修改令牌：在 Repository access 中加入新仓库，保持 Contents = Read and write。
4. 在应用中进入设置，在**照片仓库**框中填入新仓库名，保存。
5. 照常拍照和同步。旧照片仍然可以显示。
6. 所有存放过照片的仓库都要保持 Pages 开启，不要删除旧仓库。

设置中的**检查容量**按钮会显示照片仓库已用多少 MB。超过约 800 MB 时应用会提醒。

## 访问统计（GoatCounter）

- GoatCounter 脚本位于 `index.html` 末尾，紧挨 `</body>` 之前。该服务对非商业用途免费，统计访问量和国家，不使用 cookie，也不显示 IP。
- 在我的统计页面查看数据（见本文件开头的信息表）。
- 不统计自己的访问：打开应用链接并在末尾加上 `#toggle-goatcounter`，每个浏览器或手机都要单独做一次。
- 广告拦截器可能拦截该脚本，所以数据往往低于实际情况。

## 需要记住的限制

- GitHub Pages 站点最大 1 GB，带宽软限制为每月 100 GB，构建软限制约为每小时 10 次。因此应用会把一整天的内容合并成一次提交。
- 仓库应保持在 1 GB 以下（5 GB 以下是强烈建议的上限）。已删除的照片仍保留在 git 历史中，所以体积不会减少。
- 照片约 150–300 KB 时，按 5 株植物、每株每天一张计算，每个仓库大约可用 2–3 年。
- 照片是公开的：知道路径的人都能查看。令牌只能阻止陌生人写入，不能阻止查看。
- GitHub Pages 不得用于商业服务。

## 故障排除

| 现象 | 处理方法 |
|---|---|
| 同步报 401 或 403 | 令牌错误、已过期，或在对应仓库上没有 Contents 权限。重新创建或修改令牌 |
| 报 422 "Update is not a fast forward" | GitHub 刚有了新提交，应用读到了旧版本。新版应用已关闭缓存并会自动重试。如果仍然出现，等约 1 分钟再点一次 |
| 同步报 404 | 设置里的账号、仓库或分支名称有误，或令牌不包含该仓库 |
| 同步报 409 或仓库为空 | 仓库还没有任何提交。创建一个 README 后再试 |
| 刚同步的照片在网上还没显示 | 等 1–2 分钟让 Pages 构建完成，然后刷新 |
| 点保存时提示“Chưa chọn cây”（未选择植物） | 在上方的“植物”框中选择植物，再点一次保存，照片仍在。如果还没有植物，先在植物标签页添加，再回来保存 |
| 品种已存在但 AI 仍新建了分组，或选错了植物 | AI 给出的品种名与已保存的名称不一致。保存前在“植物”框中重新选择。如果误建了植物，可在植物标签页修改品种名或删除 |
| 显示“Day ?” | 该植物没有种植日期。进入植物标签页，编辑 |
| 用关键词搜不到旧照片 | 旧照片没有标签或备注。只有运行过 AI 的才能通过备注或 AI 结果找到 |
| 照片很多时延时摄影耗时很长 | 视频是实时录制的。请保持屏幕常亮，不要切换到其他应用 |
| AI 报模型错误 | 把设置中的 Gemini 模型名改成当前可用的 Flash 模型 |
| 换了手机，令牌丢了 | 创建新令牌并重新粘贴。已同步的照片不会丢失 |
| “待同步”的照片消失了 | 同步前清除了浏览器数据。还有照片待同步时请不要清除 |

## 安全

- 令牌要保密，不要发送或发布到网上。怀疑泄露时，在 GitHub Settings，Fine-grained tokens 中撤销（revoke），然后创建新的。
- Gemini 免费版允许 Google 使用数据来改进其产品。如果不想发送照片，请关闭自动分析，也不要点 AI 按钮。
- 不要把 Gemini key 放进代码或提交到仓库。怀疑泄露时，在 AI Studio 删除该 key 并创建新的。

## 备份

- 照片和数据都在 GitHub 仓库中。请定期通过 Code，Download ZIP 下载每个仓库（应用仓库和照片仓库）。

## 我的修改记录

- （写下日期和所做的事：创建仓库、更换照片仓库、更换令牌……）
- 03/12/2026：根据带有搜索、特征标签、拍照时自动 AI、多个照片仓库的应用版本更新 README。
- 03/12/2026：拍照不再要求先选择植物（拍完再选也可以）。开启自动 AI 后，会按品种选择植物，新品种会自动新建分组。已修改 `index.html`，请上传覆盖应用仓库中的文件。
- 14/12/2026：1.14.0 版：新增地区和海拔、可修改养护周期、同步设置。请上传覆盖 `index.html`。
- 14/12/2026：1.18.0 版：7 天天气表默认展开；新增“植株死亡”事件和标签，用于结束植株生命周期（可重新开启）。请上传覆盖 `index.html`。
- 14/12/2026：1.19.0 版：新增日本地区：大阪/关西、札幌/北海道、福冈/九州、松山/四国。请上传覆盖 `index.html`。
- 14/12/2026：1.20.0 版：新增日语界面（在语言框中选择）。请上传覆盖 `index.html`。
- 14/12/2026：1.21.0 版：新增韩语界面（在语言框中选择）和韩语 README 部分。请上传覆盖 `index.html`。


---

<a id="ja"></a>

<p align="center">
  <a href="#vi">Tiếng Việt</a>
  &nbsp;|&nbsp;
  <a href="#en">English</a>
  &nbsp;|&nbsp;
  <a href="#th">ภาษาไทย</a>
  &nbsp;|&nbsp;
  <a href="#zh">中文</a>
  &nbsp;|&nbsp;
  <b>日本語</b>
  &nbsp;|&nbsp;
  <a href="#ko">한국어</a>
</p>

# 植物日記（GitHub Pagesで動くPWA）

写真を撮り、高さを測り、植物の成長を毎日記録するWebアプリです。専用のサーバーはありません。画面はGitHub Pagesで動き、写真とデータはGitHubのリポジトリに直接保存されます。

> アプリの画面はベトナム語・英語・タイ語・中国語・日本語・韓国語に対応しています。以下のボタン名やタブ名は、アプリを日本語表示にしたときの名称で、初出のみ括弧内にベトナム語の表記を添えています。

| ベトナム語の表記 | 日本語 |
|---|---|
| Cây | 植物（タブ） |
| Nhật ký | 日記（タブ） |
| Cài đặt | 設定（タブ） |
| Đồng bộ | 同期 |
| Lưu | 保存 |
| Lưu sự kiện | イベントを保存 |
| Sửa | 編集 |
| Xóa / Xóa hẳn | 削除 / 完全に削除 |
| Khôi phục | 復元 |
| Thùng rác | ごみ箱 |
| Xem thêm | さらに表示 |
| AI phân tích | AI分析 |
| Chất lượng ảnh | 写真の画質 |
| Repo lưu ảnh | 写真用リポジトリ |
| Kiểm tra dung lượng | 容量を確認 |
| Khôi phục ảnh đã xóa | 削除した写真を復元 |
| Mã nguồn | ソースコード |

## 自分の情報（使うときに記入）

| 項目 | 内容 |
|---|---|
| GitHubアカウント | |
| アプリのリポジトリ（`index.html`があるもの） | |
| アプリのリンク | `https://<アカウント>.github.io/<アプリのリポジトリ>/` |
| 現在使用中の写真用リポジトリ | |
| 過去の写真用リポジトリ | |
| トークンの有効期限 | |
| アクセス統計ページ | https://mothai3shigo.goatcounter.com（ログインが必要） |
| 開始日 | |

このファイルにトークンやAPIキーを書かないでください。

## 機能

- 植物の追加：名前、種類、植え付け日。同じ種類の植物はまとめて表示されます。
- スマホのカメラで撮影（スマホのカメラアプリが開くので、ピント合わせは端末に任せられます）、またはスマホ内の写真を選択。設定の「写真の画質」に合わせて自動で縮小されます：節約 1280 px、標準 1600 px（デフォルト）、高画質 2000 px。サムネイルは 400 px。「植物」欄での植物の選択は、撮影の前でも後でもかまいません。欄は最初は空で、選ばずに「保存」を押すと案内が出て、作業中の写真はそのまま残ります（保存前にページを再読み込みしたり閉じたりすると失われるので、撮り直しが必要です）。
- 高さの計測：メジャーなどの基準物の2点をタップして実際の距離を入力し、次に植物の根元と先端をタップします。cmの値を手入力することもできます。
- 植え付け日から数えた「N日目」を表示します。植え付け日を修正すると、過去のすべての写真が自動で更新されます。
- AI（Gemini、任意）：種類と生育段階の推定、定規の目盛りの読み取り、特徴タグの提案を行います。結果は参考用で、保存前に私が確認します。撮影直後に自動で分析するよう設定できます（設定タブ）。自動モードでは、AIが植物のグループも自分で選びます。種類が既存のものと一致すればその植物を選択し（同じ種類の植物が複数ある場合は、最後に撮影したものを選びます）、新しい種類なら種類名の新しいグループと植物を作成し（植え付け日は撮影日になるので、あとで「植物」タブで修正してください）、種類を判別できない場合は「種類不明」グループに入ります。AIがエラーを返した場合は何も自動作成されず、植物を手動で選びます。アプリは既存の種類のリストを一緒に送るので、AIは正確な名前を返し、重複を避けられます。保存前に「植物」欄で植物を変更することもできます。手動の「AI分析」ボタンは結果を表示するだけで、グループは変更しません。
- AIによる病害虫の診断（葉焼け、黄変、アブラムシ、アザミウマなど）：可能性を最大3つ、追加の確認方法、対処の方向性を、農薬以外の方法を優先して示します。参考用で、製品名や使用量は挙げません。結果は写真ごとに保存され、検索できます。
- 撮影時の特徴タグ：新芽、しおれた葉、黄変、つぼみ、開花、結実、病害虫、または自分でタグを入力。あとで検索するときに使います。
- 「日記」タブでの検索：キーワード（メモ、タグ、種類、AIの結果、イベント。ベトナム語の声調記号は入力不要）と期間で、全植物または1つの植物を対象に検索できます。検索欄の下に、よく使うタグ（件数付き）が並び、うろ覚えのときはタップですばやく検索できます。
- 施肥と散布のイベントを日付つきで記録（同じ種類のすべての植物に適用可能）。「イベントを保存」を押したときだけ記録されます。
- 同じ植物の同じ日の記録（写真、施肥、散布）は同じ側に並び、写真がイベントより先に置かれます。
- 日記：植物ごとのジグザグのタイムライン（軸の片側に写真、反対側に日付・Day・高さ・メモ）。種類（幹）、植物（枝）の順にグループ化されます。施肥と散布のマーカー付きの高さグラフもあります。
- 拡大・ドラッグができる全画面の写真ビューア。
- 写真が多くても快適：画像の遅延読み込み、開いた植物だけを構築、各植物は最新30件を表示（「さらに表示」で追加読み込み）。
- タイムラプス動画を作成。各フレームの左上に「N日目」が入ります。
- ソフト削除：「削除」は写真や植物を**ごみ箱**（設定タブ）に移すだけで、ファイルはリポジトリに残ります。ごみ箱で「復元」を押すと元に戻り、「完全に削除」を押すとリポジトリからファイルが消えます（Pagesサイトは軽くなりますが、ファイルはコミット履歴に残るため、リポジトリのサイズは小さくなりません）。植物の編集はこれまでどおりです。
- 完全に削除された写真や、日記から消えた写真の復元：設定タブ → 削除した写真を復元 → 検索。アプリはコミット履歴（リポジトリごとに直近40コミットほど）から削除された画像ファイルと、リポジトリには残っているが `data.json` にない画像ファイルを調べます。ファイル名から再構築した写真は、`data.json` の古いコピーが見つからない場合、高さ・メモ・タグが失われることがあります。
- 設定タブに「ソースコード」パネルがあります：GitHubへのリンク、ZIPのダウンロード、cloneコマンドのコピー、写真を保管している他のリポジトリへのリンク（cloneしたい閲覧者に便利です）。
- 複数の写真用リポジトリ：リポジトリがいっぱいになったら新しいものに切り替えられ、過去の写真もそのまま表示されます。
- 6言語の画面：ベトナム語、英語、タイ語、中国語、日本語、韓国語（日本語は1.20.0、韓国語は1.21.0で追加）。
- 植物のタイプと植え付け日に応じたお世話スケジュール：やることカード（完了、3日延期）、`.ics`書き出し、アプリを開いたときの通知。開始日、繰り返し間隔、各作業のオン／オフを編集できます（「植物」タブで植物の詳細を開く）。
- ユリの品種カタログ（高さ・香り・花の形で絞り込み）。
- 栽培地域（カリフォルニア、アーカンソー、ブリティッシュコロンビアなど）と標高：時期、遮光、防寒のヒントを表示します。あくまで参考用の推定値です。
- 動画エディタ：写真上の文字、フォント、植物の色、ブランチ図、設定プロファイルの保存。
- 編集したスケジュールとデフォルト地域は `data.json` に同期されます。このファイルは公開されているため、選んだ地域と標高は他の人にも見えます。
- 7日間の天気警報（Open-Meteoのデータ。地域の座標または自分で入力した地域名を送信します）。比較・スクロール部分の文字サイズと位置の調整（1.15.0）。完了したお世話作業の履歴（1.16.0）。7日間の表は最初から開いた状態で表示されます（1.18.0）。
- 植物が枯れた・壊された場合（ネズミ、猫、犬に若芽をかじられたなど）：イベント「枯死 / 終了」を記録するか、撮影時に「枯死」タグをつけると、その植物のライフサイクルが終了します。お世話リマインダーと天気のチェックは止まり、日記と写真は残り、「再開」ボタンがあります（1.18.0）。

未対応：基準物としてのQRコード、Pl@ntNetによる種類の判別、撮影角度の補正、過去の写真へのAIタグ一括付与、ブラウザで動くCLIPモデルによるオフライン判別。

## アプリのリポジトリにあるファイル

| ファイル | 役割 |
|---|---|
| `index.html` | アプリ全体（画面とコード） |
| `manifest.webmanifest` | ホーム画面へのインストール用 |
| `sw.js` | Service Worker。オフラインでもアプリを開き直せるようにします |
| `data.json` | 植物リストと日記の記録。アプリが自分で書き込むので、手で編集しないでください |
| `icon-192.png`, `icon-512.png` | アプリのアイコン |

写真用リポジトリは、作成時にREADMEがあれば十分です。`photos/` フォルダはアプリが作成します。

## 仕組み

```
スマホ（アプリ）  --トークン-->  GitHub API
   |                              |
   | 同期待ちの写真を             +--> アプリのリポジトリ： data.json
   | 一時的に保存                 +--> 写真用リポジトリ： photos/<植物>/<年-月>/<id>.jpg
   | （IndexedDB）                                        photos/.../<id>_t.jpg（サムネイル）
   |
   +--> 公開の閲覧ページ（GitHub Pages）を開く -> data.jsonと写真を読み込む
```

- 写真を撮って「保存」すると、写真はスマホに残ります（「同期待ち」と表示）。**同期**を押すと、すべてが1回のコミットでGitHubに送られます。
- GitHubへの書き込みにはトークンが必要です。写真の公開閲覧にはログインは不要です。
- 各写真の記録には、写真を保管しているリポジトリ名を入れた `rp` フィールドがあります。`rp` のない古い写真は、アプリと同じリポジトリにあるものとして扱われます。
- `data.json` の構造：`plants`（id、n 名前、s 種類、d 植え付け日、u 最終編集時刻）と `entries`（写真：id、plantId、ts、h 高さ、note、tg タグ、ai AIの結果、dx 病害虫診断、img、th、rp。イベント：`ev` が加わる）。ほかに `edprof`（動画プロファイル）、`careed`（編集したスケジュール）、`rg`（デフォルト地域）があります。

## ゼロからのセットアップ

1. アプリ用のリポジトリを作成します（Public、「Add a README」にチェック）。
2. 6つのファイルをリポジトリにアップロードします。Settings → Pages → Deploy from a branch、ブランチは `main`、フォルダは `/ (root)`。
3. fine-grained tokenを作成します。必要なリポジトリだけを選び、権限は **Contents = Read and write**、有効期限を設定します。
4. スマホでアプリのリンクを開き、**設定**タブでアカウント、リポジトリ名、ブランチを確認します。トークンを貼り付けて「保存」。
5. （任意）Google AI StudioのGemini APIキーを貼り付けます。無料枠のままにしたい場合は課金を有効にしないでください。撮影直後にAIを動かしたい場合は、自動分析のチェックボックスをオンにします。
6. ホーム画面に追加：AndroidはChromeで「アプリをインストール」、iPhoneはSafariで「共有」→「ホーム画面に追加」。

トークンとAPIキーは各スマホのブラウザに保存されるため、端末ごとに一度入力します。

## 写真用リポジトリがいっぱいになりそうなとき（新しいリポジトリへ切り替え）

1. 新しいリポジトリを作成します（Public、「Add a README」にチェック）。`index.html` はアップロードしないでください。
2. 新しいリポジトリでPagesを有効にします（`main`、`/ (root)`）。
3. GitHubでトークンを編集し、Repository accessに新しいリポジトリを追加します（Contents = Read and write のまま）。
4. アプリの「設定」で、**写真用リポジトリ**欄に新しいリポジトリ名を入れて「保存」。
5. これまでどおり撮影して同期します。過去の写真もそのまま表示されます。
6. 写真を保管したことのあるすべてのリポジトリでPagesを有効のままにし、古いリポジトリは削除しないでください。

設定の**容量を確認**ボタンで、写真用リポジトリの使用量（MB）が分かります。約800 MBを超えるとアプリが警告します。

## アクセス統計（GoatCounter）

- GoatCounterのスクリプトは `index.html` の末尾、`</body>` の直前にあります。非商用なら無料で、表示回数と国をカウントし、Cookieは使わず、IPアドレスも表示しません。
- 数値は自分の統計ページで見られます（上部の情報表を参照）。
- 自分のアクセスを除外するには、アプリのリンクの末尾に `#toggle-goatcounter` を付けて開きます。ブラウザやスマホごとに個別に行います。
- 広告ブロッカーがスクリプトをブロックすることがあり、数値は実際より少なくなりがちです。

## 知っておくべき制限

- GitHub Pagesのサイトは最大1 GB、帯域は月100 GBがソフトリミット、ビルドは1時間あたり約10回がソフトリミットです。そのため、アプリは1日分をまとめて1回のコミットにしています。
- リポジトリは1 GB未満に保つのが目安です（5 GB未満が強く推奨される上限）。削除した写真もgit履歴に残るため、サイズは減りません。
- 写真1枚が約150〜300 KBの場合、5つの植物を1日1枚ずつ撮ると、1つのリポジトリで約2〜3年もちます。
- 写真は公開されています：パスを知っていれば誰でも見られます。トークンは第三者の書き込みを防ぐだけで、閲覧は防ぎません。
- GitHub Pagesは商用サービスに使ってはいけません。

## トラブルシューティング

| 症状 | 対処 |
|---|---|
| 同期で401または403と出る | トークンが間違っている、期限切れ、または対象のリポジトリにContents権限がありません。トークンを作り直すか編集してください |
| 422「Update is not a fast forward」と出る | GitHubに新しいコミットがあったのに、アプリが古いコピーを読んでいました。新しいアプリはキャッシュをオフにして自動で再試行します。それでも出る場合は、約1分待ってからもう一度押してください |
| 同期で404と出る | 設定のアカウント、リポジトリ、ブランチ名が違うか、トークンにそのリポジトリが含まれていません |
| 同期で409と出る、またはリポジトリが空 | リポジトリにまだコミットがありません。READMEを作成してから再度試してください |
| 同期したばかりの写真がオンラインにまだ表示されない | Pagesのビルドが終わるまで1〜2分待ってから、再読み込みしてください |
| 「保存」を押すと「植物が選択されていません」と出る | 上の「植物」欄で植物を選び、もう一度「保存」を押してください。写真は残っています。まだ植物がなければ「植物」タブで追加し、戻って「保存」を押してください |
| 種類が既にあるのにAIが新しいグループを作る、または違う植物を選ぶ | AIが保存済みの名前と違う表記で種類名を返しています。保存前に「植物」欄で植物を選び直してください。誤って作られた植物は、「植物」タブで種類名を直すか削除してください |
| 「Day ?」と表示される | その植物に植え付け日がありません。「植物」タブで「編集」を押して入力してください |
| 古い写真がキーワードで見つからない | 古い写真にはタグやメモがありません。AIを実行したことがある場合に限り、メモやAIの結果から見つけられます |
| 写真が多いとタイムラプスに時間がかかる | 動画はリアルタイムで録画されます。画面をつけたままにし、別のアプリに切り替えないでください |
| AIがモデルのエラーを返す | 設定でGeminiのモデル名を、現在使えるFlash系のモデルに変更してください |
| 機種変更でトークンをなくした | 新しいトークンを作成して貼り付け直してください。同期済みの写真は失われません |
| 「同期待ち」の写真が消えた | 同期前にブラウザのデータが消去されました。写真が同期待ちの間は消去しないでください |

## セキュリティ

- トークンは秘密にし、送ったりオンラインに投稿したりしないでください。漏れた疑いがあれば、GitHubのSettings → Fine-grained tokensで無効化し、新しく作成してください。
- Geminiの無料枠では、Googleがデータをサービス改善に使うことがあります。写真を送りたくない場合は、自動分析をオフにし、AIボタンを押さないでください。
- Geminiのキーをコードに書いたり、リポジトリにコミットしたりしないでください。漏れた疑いがあれば、AI Studioでキーを削除して新しく作成してください。

## バックアップ

- 写真とデータはGitHubのリポジトリにあります。リポジトリごと（アプリのリポジトリと写真用リポジトリ）に、Code → Download ZIPで定期的にダウンロードしてください。

## 自分の変更履歴

- （日付と実施内容を書く：リポジトリ作成、写真用リポジトリの変更、トークンの変更など）
- 03/12/2026：検索、特徴タグ、撮影時の自動AI、複数の写真用リポジトリに対応したアプリのバージョンに合わせてREADMEを更新。
- 03/12/2026：写真を撮る前に植物を選ぶ必要がなくなりました（撮影後に選べます）。自動AIをオンにすると種類で植物が選ばれ、新しい種類なら新しいグループが自動で作られます。`index.html` を修正したので、アプリのリポジトリのファイルに上書きアップロードしてください。
- 14/12/2026：1.14.0版：地域と標高の追加、お世話スケジュールの編集、設定の同期。`index.html` を上書きアップロード。
- 14/12/2026：1.18.0版：7日間の天気表を最初から開いた状態に。植物のライフサイクルを終了する「枯死 / 終了」イベントとタグを追加（再開ボタン付き）。`index.html` を上書きアップロード。
- 14/12/2026：1.19.0版：日本の地域を追加：大阪/関西、札幌/北海道、福岡/九州、松山/四国。`index.html` を上書きアップロード。
- 14/12/2026：1.20.0版：日本語の画面を追加（言語欄で選択）。`index.html` を上書きアップロード。
- 14/12/2026：READMEに日本語版を追加。
- 14/12/2026：1.21.0版：韓国語の画面を追加（言語欄で選択）し、READMEに韓国語版を追加。`index.html` を上書きアップロード。


---

<a id="ko"></a>

<p align="center">
  <a href="#vi">Tiếng Việt</a>
  &nbsp;|&nbsp;
  <a href="#en">English</a>
  &nbsp;|&nbsp;
  <a href="#th">ภาษาไทย</a>
  &nbsp;|&nbsp;
  <a href="#zh">中文</a>
  &nbsp;|&nbsp;
  <a href="#ja">日本語</a>
  &nbsp;|&nbsp;
  <b>한국어</b>
</p>

# 식물 일기 (GitHub Pages에서 돌아가는 PWA)

사진을 찍고, 키를 재고, 식물의 성장을 매일 기록하는 웹 앱입니다. 별도의 서버는 없습니다. 화면은 GitHub Pages에서 실행되고, 사진과 데이터는 GitHub 저장소에 직접 저장됩니다.

> 앱 화면은 베트남어, 영어, 태국어, 중국어, 일본어, 한국어를 지원합니다. 아래의 버튼과 탭 이름은 앱을 한국어로 표시했을 때의 이름이며, 처음 나올 때 괄호 안에 베트남어 표기를 함께 적었습니다.

| 베트남어 표기 | 한국어 |
|---|---|
| Cây | 식물 (탭) |
| Nhật ký | 일기 (탭) |
| Cài đặt | 설정 (탭) |
| Đồng bộ | 동기화 |
| Lưu | 저장 |
| Lưu sự kiện | 이벤트 저장 |
| Sửa | 편집 |
| Xóa / Xóa hẳn | 삭제 / 완전 삭제 |
| Khôi phục | 복원 |
| Thùng rác | 휴지통 |
| Xem thêm | 더 보기 |
| AI phân tích | AI 분석 |
| Chất lượng ảnh | 사진 화질 |
| Repo lưu ảnh | 사진 저장소 |
| Kiểm tra dung lượng | 용량 확인 |
| Khôi phục ảnh đã xóa | 삭제한 사진 복구 |
| Mã nguồn | 소스 코드 |

## 내 정보 (사용할 때 입력)

| 항목 | 값 |
|---|---|
| GitHub 계정 | |
| 앱 저장소 (`index.html`이 있는 곳) | |
| 앱 링크 | `https://<계정>.github.io/<앱 저장소>/` |
| 현재 사용 중인 사진 저장소 | |
| 이전 사진 저장소 | |
| 토큰 만료일 | |
| 접속 통계 페이지 | https://mothai3shigo.goatcounter.com (로그인 필요) |
| 시작일 | |

이 파일에 토큰이나 API 키를 적지 마세요.

## 기능

- 식물 추가: 이름, 종류, 심은 날짜. 같은 종류의 식물은 함께 묶입니다.
- 휴대폰 카메라로 촬영(휴대폰의 카메라 앱이 열리므로 초점은 기기가 맞춰 줍니다)하거나 휴대폰에 있는 사진을 선택합니다. 설정의 사진 화질에 따라 자동으로 줄입니다: 절약 1280 px, 균형 1600 px(기본), 선명하게 2000 px. 썸네일은 400 px. 식물 칸에서 식물을 고르는 것은 촬영 전에 해도 되고 후에 해도 됩니다. 칸은 처음에는 비어 있고, 고르지 않고 저장을 누르면 앱이 안내해 주며 작업 중인 사진은 그대로 남습니다(저장하기 전에 새로고침하거나 닫으면 사라지므로 다시 찍어야 합니다).
- 키 측정: 줄자 같은 기준 물체의 두 점을 탭해 실제 거리를 입력한 다음, 식물의 밑동과 끝을 탭합니다. cm 값을 직접 입력할 수도 있습니다.
- 심은 날짜부터 센 "N일째"를 표시합니다. 심은 날짜를 고치면 이전의 모든 사진이 자동으로 갱신됩니다.
- AI(Gemini, 선택): 종류와 생육 단계를 추정하고, 자의 눈금을 읽고, 특징 태그를 제안합니다. 결과는 참고용이며 저장하기 전에 제가 확인합니다. 촬영 직후 자동으로 분석하도록 설정할 수 있습니다(설정 탭). 자동 모드를 켜면 AI가 식물 그룹도 스스로 고릅니다. 종류가 기존 것과 일치하면 그 식물을 선택하고(같은 종류의 식물이 여러 개면 가장 최근에 촬영한 것을 고릅니다), 새 종류이면 그 종류 이름의 새 그룹과 식물을 만들며(심은 날짜는 촬영일로 설정되므로 나중에 식물 탭에서 고치세요), 종류를 알아보지 못하면 "종류 미상" 그룹에 들어갑니다. AI가 오류를 알리면 아무것도 자동으로 만들지 않고 식물을 직접 고릅니다. 앱은 기존 종류 목록을 함께 보내므로 AI가 정확한 이름을 돌려주고 중복을 피할 수 있습니다. 저장하기 전에 식물 칸에서 식물을 바꿀 수도 있습니다. 수동 "AI 분석" 버튼은 결과만 보여 주며 그룹은 바꾸지 않습니다.
- AI 병해충 진단(잎 타들어감, 노랗게 변함, 진딧물, 총채벌레 등): 가능성을 최대 3개, 추가 확인 방법, 대처 방향을 농약이 아닌 방법을 우선하여 알려 줍니다. 참고용이며 제품명이나 사용량은 말하지 않습니다. 결과는 사진별로 저장되고 검색할 수 있습니다.
- 촬영할 때의 특징 태그: 새잎, 시든 잎, 잎 노랗게 변함, 꽃눈, 개화, 결실, 병해충, 또는 직접 입력한 태그. 나중에 검색할 때 씁니다.
- 일기 탭의 검색: 키워드(메모, 태그, 종류, AI 결과, 이벤트. 베트남어 성조 기호는 입력하지 않아도 됩니다)와 기간으로, 모든 식물 또는 한 식물을 대상으로 검색합니다. 검색창 아래에 자주 쓰는 태그(개수 포함)가 있어, 기억이 가물가물할 때 탭하면 빠르게 검색됩니다.
- 비료 주기와 약제 살포 이벤트를 날짜와 함께 기록합니다(같은 종류의 모든 식물에 적용 가능). 이벤트 저장을 눌렀을 때만 기록됩니다.
- 같은 식물의 같은 날 기록(사진, 비료, 살포)은 같은 쪽에 놓이며 사진이 이벤트보다 앞에 옵니다.
- 일기: 식물별 지그재그 타임라인(축의 한쪽에 사진, 다른 쪽에 날짜·Day·키·메모). 종류(줄기), 식물(가지) 순으로 묶입니다. 비료와 살포 표시가 있는 키 그래프도 있습니다.
- 확대와 드래그가 되는 전체 화면 사진 뷰어.
- 사진이 많아도 부드럽게: 이미지 지연 로딩, 연 식물만 구성, 식물마다 최근 30개 항목만 표시(더 보기로 추가 로딩).
- 타임랩스 동영상 만들기. 각 프레임 왼쪽 위에 "N일째"가 들어갑니다.
- 소프트 삭제: 삭제는 사진이나 식물을 **휴지통**(설정 탭)으로 옮길 뿐이고 파일은 저장소에 남습니다. 휴지통에서 복원을 누르면 되돌아오고, 완전 삭제를 누르면 저장소에서 파일이 지워집니다(Pages 사이트는 가벼워지지만 파일이 커밋 기록에 남으므로 저장소 크기는 줄지 않습니다). 식물 편집은 이전과 같습니다.
- 완전히 삭제되었거나 일기에서 사라진 사진 복구: 설정 탭 → 삭제한 사진 복구 → 검색. 앱은 커밋 기록(저장소당 최근 40개 커밋 정도)에서 삭제된 이미지 파일과, 저장소에는 남아 있지만 `data.json`에 없는 이미지 파일을 찾아봅니다. 파일 이름으로 다시 만든 사진은 `data.json`의 이전 사본을 찾지 못하면 키, 메모, 태그를 잃을 수 있습니다.
- 설정 탭에 소스 코드 패널이 있습니다: GitHub 링크, ZIP 다운로드, clone 명령 복사, 사진을 보관 중인 다른 저장소로 가는 링크(clone하려는 열람자에게 편리합니다).
- 여러 사진 저장소: 저장소가 가득 차면 새 저장소로 바꿀 수 있고 이전 사진도 그대로 표시됩니다.
- 6개 언어 화면: 베트남어, 영어, 태국어, 중국어, 일본어, 한국어(한국어는 1.21.0에서 추가).
- 식물 유형과 심은 날짜에 따른 관리 일정: 할 일 카드(완료, 3일 미루기), `.ics` 내보내기, 앱을 열 때 알림. 시작일, 반복 주기, 각 작업의 켜기/끄기를 편집할 수 있습니다(식물 탭에서 식물 상세를 엽니다).
- 백합 품종 카탈로그. 키, 향기, 꽃 모양으로 필터링합니다.
- 재배 지역(캘리포니아, 아칸소, 브리티시컬럼비아 등)과 고도: 시기, 차광, 방한 팁을 보여 줍니다. 참고용 추정치입니다.
- 동영상 편집기: 사진 위 글자, 글꼴, 식물 색, 가지 다이어그램, 설정 프로필 저장.
- 편집한 일정과 기본 지역은 `data.json`에 동기화됩니다. 이 파일은 공개이므로 선택한 지역과 고도가 다른 사람에게도 보입니다.
- 7일 날씨 경보(Open-Meteo 데이터. 지역 좌표 또는 직접 입력한 지역 이름을 보냅니다). 비교·스크롤 부분의 글자 크기와 위치 조정(1.15.0). 완료한 관리 작업 기록(1.16.0). 7일 표가 처음부터 펼쳐져 표시됩니다(1.18.0).
- 식물이 죽거나 훼손된 경우(쥐, 고양이, 개가 새싹을 물어뜯음 등): "식물 죽음 / 종료" 이벤트를 기록하거나 촬영할 때 "식물 죽음" 태그를 붙이면 그 식물의 생애 주기가 종료됩니다. 관리 알림과 날씨 확인이 멈추고, 일기와 사진은 남으며, "다시 열기" 버튼이 있습니다(1.18.0).
- 일본 지역 추가: 오사카/간사이, 삿포로/홋카이도, 후쿠오카/규슈, 마쓰야마/시코쿠(1.19.0).

아직 안 한 것: 기준 물체로서의 QR 코드, Pl@ntNet을 이용한 종류 인식, 촬영 각도 보정, 이전 사진에 대한 AI 태그 일괄 부여, 브라우저에서 돌아가는 CLIP 모델로 하는 오프라인 인식.

## 앱 저장소에 있는 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 앱 전체(화면과 코드) |
| `manifest.webmanifest` | 홈 화면에 앱을 설치하기 위한 파일 |
| `sw.js` | 서비스 워커. 오프라인에서도 앱을 다시 열 수 있게 도와 줍니다 |
| `data.json` | 식물 목록과 일기 기록. 앱이 직접 쓰므로 손으로 편집하지 마세요 |
| `icon-192.png`, `icon-512.png` | 앱 아이콘 |

사진 저장소는 만들 때 README만 있으면 충분합니다. `photos/` 폴더는 앱이 만듭니다.

## 작동 방식

```
휴대폰 (앱)  --토큰-->  GitHub API
   |                       |
   | 동기화 대기 중인       +--> 앱 저장소:    data.json
   | 사진을 임시 보관       +--> 사진 저장소:  photos/<식물>/<연-월>/<id>.jpg
   | (IndexedDB)                              photos/.../<id>_t.jpg (썸네일)
   |
   +--> 공개 열람 페이지(GitHub Pages) 열기 -> data.json과 사진을 읽음
```

- 사진을 찍고 저장하면 사진은 휴대폰에 남습니다("동기화 대기 중"으로 표시). **동기화**를 누르면 모든 것이 한 번의 커밋으로 GitHub에 올라갑니다.
- GitHub에 쓰려면 토큰이 필요합니다. 사진을 공개로 보는 데는 로그인이 필요 없습니다.
- 각 사진 기록에는 사진을 보관 중인 저장소 이름을 담은 `rp` 필드가 있습니다. `rp`가 없는 이전 사진은 앱과 같은 저장소에 있는 것으로 간주됩니다.
- `data.json` 구조: `plants`(id, n 이름, s 종류, d 심은 날짜, u 마지막 편집 시각)와 `entries`(사진: id, plantId, ts, h 키, note, tg 태그, ai AI 결과, dx 병해충 진단, img, th, rp. 이벤트: `ev`가 추가됨). 그 밖에 `edprof`(동영상 프로필), `careed`(편집한 일정), `rg`(기본 지역)가 있습니다.

## 처음부터 설정하기

1. 앱용 저장소를 만듭니다(Public, "Add a README" 체크).
2. 6개 파일을 저장소에 업로드합니다. Settings → Pages → Deploy from a branch, 브랜치 `main`, 폴더 `/ (root)`.
3. fine-grained token을 만듭니다. 필요한 저장소만 선택하고, 권한은 **Contents = Read and write**, 만료일을 설정합니다.
4. 휴대폰에서 앱 링크를 열고 **설정** 탭에서 계정, 저장소 이름, 브랜치를 확인합니다. 토큰을 붙여 넣고 저장합니다.
5. (선택) Google AI Studio의 Gemini API 키를 붙여 넣습니다. 무료 한도를 유지하려면 결제를 켜지 마세요. 촬영 직후 AI를 실행하려면 자동 분석 체크박스를 켭니다.
6. 홈 화면에 추가: Android는 Chrome에서 "앱 설치", iPhone은 Safari에서 "공유" → "홈 화면에 추가".

토큰과 API 키는 각 휴대폰의 브라우저에 저장되므로 기기마다 한 번씩 입력합니다.

## 사진 저장소가 거의 찼을 때 (새 저장소로 전환)

1. 새 저장소를 만듭니다(Public, "Add a README" 체크). `index.html`은 올리지 마세요.
2. 새 저장소에서 Pages를 켭니다(`main`, `/ (root)`).
3. GitHub에서 토큰을 편집하여 Repository access에 새 저장소를 추가합니다(Contents = Read and write 유지).
4. 앱의 설정에서 **사진 저장소** 칸에 새 저장소 이름을 넣고 저장합니다.
5. 평소처럼 촬영하고 동기화합니다. 이전 사진도 그대로 표시됩니다.
6. 사진을 보관한 적이 있는 모든 저장소에서 Pages를 켜 둔 채로 두고, 이전 저장소는 삭제하지 마세요.

설정의 **용량 확인** 버튼은 사진 저장소가 사용하는 용량(MB)을 보여 줍니다. 약 800 MB를 넘으면 앱이 경고합니다.

## 접속 통계 (GoatCounter)

- GoatCounter 스크립트는 `index.html` 맨 끝, `</body>` 바로 앞에 있습니다. 비영리 용도는 무료이고, 조회수와 국가를 세며, 쿠키를 쓰지 않고 IP도 보여 주지 않습니다.
- 수치는 제 통계 페이지에서 볼 수 있습니다(위의 정보 표 참고).
- 내 방문을 제외하려면 앱 링크 끝에 `#toggle-goatcounter`를 붙여서 엽니다. 브라우저나 휴대폰마다 따로 해야 합니다.
- 광고 차단기가 스크립트를 막을 수 있어서 수치가 실제보다 낮게 나오는 경우가 많습니다.

## 알아 두어야 할 한계

- GitHub Pages 사이트는 최대 1 GB이고, 대역폭은 월 100 GB가 소프트 한도이며, 빌드는 시간당 약 10회가 소프트 한도입니다. 그래서 앱은 하루치를 한 번의 커밋으로 묶습니다.
- 저장소는 1 GB 미만으로 유지하는 것이 좋습니다(5 GB 미만이 강력히 권장되는 상한). 삭제한 사진도 git 기록에 남으므로 크기는 줄지 않습니다.
- 사진 한 장이 약 150~300 KB일 때, 식물 5그루를 하루에 한 장씩 찍으면 저장소 하나로 약 2~3년을 쓸 수 있습니다.
- 사진은 공개입니다: 경로를 아는 사람은 누구나 볼 수 있습니다. 토큰은 낯선 사람의 쓰기만 막을 뿐 열람은 막지 않습니다.
- GitHub Pages는 상업적 서비스에 쓰면 안 됩니다.

## 문제 해결

| 증상 | 해결 |
|---|---|
| 동기화에서 401 또는 403이 나옴 | 토큰이 틀렸거나 만료되었거나 해당 저장소의 Contents 권한이 없습니다. 토큰을 다시 만들거나 편집하세요 |
| 422 "Update is not a fast forward"가 나옴 | GitHub에 새 커밋이 막 생겨서 앱이 이전 사본을 읽었습니다. 새 앱은 캐시를 끄고 자동으로 다시 시도합니다. 그래도 나오면 약 1분 기다렸다가 다시 누르세요 |
| 동기화에서 404가 나옴 | 설정의 계정, 저장소, 브랜치 이름이 틀렸거나 토큰에 해당 저장소가 포함되어 있지 않습니다 |
| 동기화에서 409가 나오거나 저장소가 비어 있음 | 저장소에 아직 커밋이 없습니다. README를 만든 다음 다시 시도하세요 |
| 방금 동기화한 사진이 온라인에 아직 안 보임 | Pages 빌드가 끝나도록 1~2분 기다렸다가 새로고침하세요 |
| 저장을 누르면 "식물이 선택되지 않았습니다"가 나옴 | 위의 식물 칸에서 식물을 고른 뒤 저장을 다시 누르세요. 사진은 그대로 있습니다. 식물이 아직 없으면 식물 탭에서 추가한 다음 돌아와서 저장하세요 |
| 종류가 이미 있는데도 AI가 새 그룹을 만들거나 엉뚱한 식물을 고름 | AI가 저장된 이름과 다르게 종류를 표기했습니다. 저장하기 전에 식물 칸에서 식물을 다시 고르세요. 실수로 만들어진 식물은 식물 탭에서 종류 이름을 고치거나 삭제하세요 |
| "Day ?"로 표시됨 | 그 식물에 심은 날짜가 없습니다. 식물 탭에서 편집을 눌러 입력하세요 |
| 이전 사진이 키워드로 검색되지 않음 | 이전 사진에는 태그나 메모가 없습니다. AI를 실행한 적이 있는 경우에 한해 메모나 AI 결과로 찾을 수 있습니다 |
| 사진이 많으면 타임랩스가 오래 걸림 | 동영상은 실시간으로 녹화됩니다. 화면을 켜 두고 다른 앱으로 전환하지 마세요 |
| AI가 모델 오류를 알림 | 설정에서 Gemini 모델 이름을 현재 사용 가능한 Flash 계열 모델로 바꾸세요 |
| 휴대폰을 바꿔서 토큰을 잃어버림 | 새 토큰을 만들어 다시 붙여 넣으세요. 이미 동기화한 사진은 사라지지 않습니다 |
| "동기화 대기 중" 사진이 사라짐 | 동기화하기 전에 브라우저 데이터가 지워졌습니다. 사진이 동기화 대기 중일 때는 지우지 마세요 |

## 보안

- 토큰은 비밀로 하고 온라인에 보내거나 올리지 마세요. 유출이 의심되면 GitHub Settings → Fine-grained tokens에서 폐기하고 새로 만드세요.
- Gemini 무료 한도에서는 Google이 데이터를 서비스 개선에 사용할 수 있습니다. 사진을 보내고 싶지 않다면 자동 분석을 끄고 AI 버튼을 누르지 마세요.
- Gemini 키를 코드에 넣거나 저장소에 커밋하지 마세요. 유출이 의심되면 AI Studio에서 키를 삭제하고 새로 만드세요.

## 백업

- 사진과 데이터는 GitHub 저장소에 있습니다. 저장소마다(앱 저장소와 사진 저장소) Code → Download ZIP으로 주기적으로 내려받으세요.

## 내 변경 기록

- (날짜와 한 일을 적기: 저장소 생성, 사진 저장소 변경, 토큰 변경 등)
- 03/12/2026: 검색, 특징 태그, 촬영 시 자동 AI, 여러 사진 저장소를 지원하는 앱 버전에 맞춰 README를 갱신했습니다.
- 03/12/2026: 사진을 찍기 전에 식물을 고르지 않아도 됩니다(촬영 후에 고를 수 있습니다). 자동 AI를 켜면 종류에 따라 식물이 선택되고, 새 종류이면 새 그룹이 자동으로 만들어집니다. `index.html`을 수정했으니 앱 저장소의 파일 위에 덮어 업로드하세요.
- 14/12/2026: 1.14.0 버전: 지역과 고도 추가, 관리 일정 편집, 설정 동기화. `index.html`을 덮어 업로드.
- 14/12/2026: 1.18.0 버전: 7일 날씨 표를 처음부터 펼침. 식물의 생애 주기를 종료하는 "식물 죽음 / 종료" 이벤트와 태그 추가(다시 열기 버튼 포함). `index.html`을 덮어 업로드.
- 14/12/2026: 1.19.0 버전: 일본 지역 추가: 오사카/간사이, 삿포로/홋카이도, 후쿠오카/규슈, 마쓰야마/시코쿠. `index.html`을 덮어 업로드.
- 14/12/2026: 1.20.0 버전: 일본어 화면 추가(언어 칸에서 선택). `index.html`을 덮어 업로드.
- 14/12/2026: README에 일본어 판 추가.
- 14/12/2026: 1.21.0 버전: 한국어 화면 추가(언어 칸에서 선택). README에 한국어 판 추가. `index.html`을 덮어 업로드.

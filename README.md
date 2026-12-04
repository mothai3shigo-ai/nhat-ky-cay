**Ngôn ngữ / Language / ภาษา:** bấm vào tên ngôn ngữ bên dưới để mở hoặc đóng. Click a language below to expand or collapse. คลิกชื่อภาษาด้านล่างเพื่อเปิดหรือปิด

<details open>
<summary><h2 style="display:inline">🇻🇳 Tiếng Việt</h2></summary>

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
- Cấu trúc `data.json`: `plants` (id, n tên, s loài, d ngày trồng, u thời điểm sửa) và `entries` (ảnh: id, plantId, ts, h chiều cao, note, tg thẻ, ai kết quả AI, dx chẩn đoán sâu bệnh, img, th, rp; sự kiện: thêm `ev`).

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

</details>

<details>
<summary><h2 style="display:inline">🇬🇧 English</h2></summary>

# Plant Journal (PWA running on GitHub Pages)

A web app for taking photos, measuring height and tracking plant growth every day. There is no separate server: the interface runs on GitHub Pages, and photos and data are stored directly in GitHub repos.

> The app interface is currently in Vietnamese. Button and tab names below are given in English with the Vietnamese label in parentheses on first use.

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
- `data.json` structure: `plants` (id, n name, s species, d planting date, u last edited time) and `entries` (photo: id, plantId, ts, h height, note, tg tags, ai AI result, dx pest/disease diagnosis, img, th, rp; event: adds `ev`).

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

</details>

<details>
<summary><h2 style="display:inline">🇹🇭 ภาษาไทย</h2></summary>

# บันทึกต้นไม้ (PWA ที่รันบน GitHub Pages)

เว็บแอปสำหรับถ่ายภาพ วัดความสูง และติดตามการเจริญเติบโตของต้นไม้ทุกวัน ไม่มีเซิร์ฟเวอร์แยกต่างหาก: หน้าจอทำงานบน GitHub Pages ส่วนรูปภาพและข้อมูลเก็บไว้ใน repo ของ GitHub โดยตรง

> ปัจจุบันหน้าจอของแอปเป็นภาษาเวียดนาม ชื่อปุ่มและแท็บด้านล่างจึงเขียนเป็นภาษาไทยพร้อมป้ายภาษาเวียดนามในวงเล็บตามตารางนี้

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
- โครงสร้าง `data.json`: `plants` (id, n ชื่อ, s ชนิดพืช, d วันที่ปลูก, u เวลาที่แก้ไข) และ `entries` (รูป: id, plantId, ts, h ความสูง, note, tg แท็ก, ai ผลลัพธ์ AI, dx ผลวินิจฉัยศัตรูพืช/โรค, img, th, rp; กิจกรรม: เพิ่ม `ev`)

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

</details>

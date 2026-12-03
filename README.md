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

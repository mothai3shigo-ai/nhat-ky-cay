<!doctype html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nhật ký cây - README</title>
<style>
:root{--bg:#fff;--fg:#1f2328;--mut:#656d76;--bd:#d0d7de;--ac:#2da44e;--code:#f6f8fa}
@media (prefers-color-scheme:dark){:root{--bg:#0d1117;--fg:#e6edf3;--mut:#8b949e;--bd:#30363d;--ac:#3fb950;--code:#161b22}}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.6 system-ui,-apple-system,"Segoe UI",sans-serif}
nav{position:sticky;top:0;background:var(--bg);border-bottom:1px solid var(--bd);padding:10px;text-align:center;z-index:5}
nav button{font:inherit;padding:6px 14px;margin:0 3px;border:1px solid var(--bd);border-radius:6px;background:var(--bg);color:var(--fg);cursor:pointer}
nav button.on{background:var(--ac);border-color:var(--ac);color:#fff;font-weight:600}
main{max-width:900px;margin:0 auto;padding:16px 16px 60px}
h1,h2{border-bottom:1px solid var(--bd);padding-bottom:.3em}
table{border-collapse:collapse;display:block;overflow-x:auto;max-width:100%}
th,td{border:1px solid var(--bd);padding:6px 12px;text-align:left;vertical-align:top}
code{background:var(--code);padding:.15em .35em;border-radius:4px;font-size:90%}
pre{background:var(--code);padding:12px;border-radius:6px;overflow-x:auto}
pre code{padding:0;background:none}
blockquote{margin:0;padding:0 1em;color:var(--mut);border-left:4px solid var(--bd)}
a{color:var(--ac)}
</style>
</head>
<body>
<nav><button type="button" data-l="vi">Tiếng Việt</button><button type="button" data-l="en">English</button><button type="button" data-l="th">ภาษาไทย</button><button type="button" data-l="zh">中文</button></nav>
<main>
<section id="s-vi" lang="vi" hidden>
<h1>Nhật ký cây (PWA chạy trên GitHub Pages)</h1>
<p>Ứng dụng web để chụp ảnh, đo chiều cao và theo dõi sinh trưởng của cây mỗi ngày. Không có server riêng: giao diện chạy trên GitHub Pages, ảnh và dữ liệu lưu thẳng trong repo GitHub.</p>
<h2>Thông tin của tôi (điền khi dùng)</h2>
<table>
<thead>
<tr>
<th>Mục</th>
<th>Giá trị</th>
</tr>
</thead>
<tbody>
<tr>
<td>Tài khoản GitHub</td>
<td></td>
</tr>
<tr>
<td>Repo app (có <code>index.html</code>)</td>
<td></td>
</tr>
<tr>
<td>Link app</td>
<td><code>https://&lt;tài-khoản&gt;.github.io/&lt;repo-app&gt;/</code></td>
</tr>
<tr>
<td>Repo ảnh đang dùng</td>
<td></td>
</tr>
<tr>
<td>Các repo ảnh cũ</td>
<td></td>
</tr>
<tr>
<td>Token hết hạn ngày</td>
<td></td>
</tr>
<tr>
<td>Trang thống kê lượt xem</td>
<td>https://mothai3shigo.goatcounter.com (cần đăng nhập)</td>
</tr>
<tr>
<td>Ngày bắt đầu dùng</td>
<td></td>
</tr>
</tbody>
</table>
<p>Không ghi token hay API key vào file này.</p>
<h2>Chức năng</h2>
<ul>
<li>Thêm cây: tên, loài, ngày trồng. Cây cùng loài được gom nhóm.</li>
<li>Chụp ảnh bằng camera điện thoại (mở app Camera của máy nên lấy nét do máy xử lý), hoặc chọn ảnh có sẵn trong máy. App tự thu nhỏ theo mục Chất lượng ảnh trong Cài đặt: Tiết kiệm 1280 px, Cân bằng 1600 px (mặc định), Nét hơn 2000 px. Thumbnail 400 px. Chọn cây ở ô Cây có thể làm trước hoặc sau khi chụp: ô này mặc định để trống, chưa chọn mà bấm Lưu thì app nhắc và giữ nguyên ảnh đang làm dở (tải lại hoặc đóng trang trước khi Lưu thì mất, phải chụp lại).</li>
<li>Đo chiều cao: chạm 2 điểm trên vật chuẩn (vd thước cuộn) và nhập khoảng cách thật, rồi chạm gốc và ngọn cây. Có thể gõ tay số cm.</li>
<li>Hiện "Day N" tính từ ngày trồng. Sửa ngày trồng thì mọi ảnh cũ tự đổi theo.</li>
<li>AI (Gemini, tùy chọn): đoán loài, giai đoạn, đọc số trên thước và gợi ý thẻ đặc điểm. Kết quả chỉ để tham khảo, tôi xác nhận trước khi lưu. Có thể bật tự động phân tích ngay khi chụp (tab Cài đặt). Khi bật tự động, AI còn tự chọn nhóm cây: loài trùng với loài đã có thì chọn cây đó (nhiều cây cùng loài thì chọn cây chụp gần nhất), loài mới thì tạo nhóm và cây mới tên theo loài (ngày trồng đặt là ngày chụp, sửa lại ở tab Cây), không nhận ra loài thì cho vào nhóm "Chưa rõ loài". AI báo lỗi thì không tự tạo gì, chọn cây bằng tay. App gửi kèm danh sách loài đã có để AI trả đúng tên, tránh tạo trùng. Có thể đổi lại ở ô Cây trước khi Lưu. Nút "AI phân tích" bấm tay chỉ hiện kết quả, không tự đổi nhóm.</li>
<li>Chẩn đoán sâu bệnh bằng AI (cháy lá, vàng lá, rệp, bọ trĩ...): liệt kê tối đa 3 khả năng, cách kiểm tra thêm và hướng xử lý ưu tiên không dùng hóa chất. Chỉ để tham khảo, không nêu tên thuốc hay liều. Kết quả lưu theo từng ảnh và tìm kiếm được.</li>
<li>Thẻ đặc điểm khi chụp: Lá non, Lá héo, Vàng lá, Ra nụ, Nở hoa, Ra quả, Sâu bệnh, hoặc gõ thẻ khác. Dùng để tìm kiếm sau này.</li>
<li>Tìm kiếm trong tab Nhật ký: theo từ khóa (ghi chú, thẻ, loài, kết quả AI, sự kiện; không cần gõ dấu) và theo khoảng ngày, trong tất cả cây hoặc một cây. Dưới ô tìm có các thẻ hay dùng (kèm số lần), chạm vào để tìm nhanh khi chỉ nhớ mang máng.</li>
<li>Ghi sự kiện bón phân, phun thuốc theo ngày (có thể áp dụng cho mọi cây cùng loài). Chỉ ghi khi bấm Lưu sự kiện.</li>
<li>Các mốc cùng một cây và cùng một ngày (ảnh, bón phân, phun thuốc) nằm cùng một phía, ảnh xếp trước sự kiện.</li>
<li>Nhật ký: timeline zig-zag theo từng cây (ảnh một bên trục, ngày, Day, chiều cao, ghi chú bên kia), nhóm theo loài (thân) rồi cây (nhánh). Có biểu đồ chiều cao kèm vạch bón phân, phun thuốc.</li>
<li>Trình xem ảnh toàn màn hình có zoom, kéo.</li>
<li>Chạy mượt khi nhiều ảnh: ảnh tải lười, chỉ dựng cây đang mở, mỗi cây hiện 30 mốc gần nhất (nút Xem thêm để tải thêm).</li>
<li>Tạo video timelapse, mỗi khung có nhãn Day N ở góc trên bên trái.</li>
<li>Xóa mềm: nút Xóa chỉ chuyển ảnh hoặc cây vào <strong>Thùng rác</strong> (tab Cài đặt), file vẫn còn trong repo. Từ thùng rác bấm Khôi phục để đưa lại, hoặc Xóa hẳn để xóa file khỏi repo (trang Pages nhẹ đi, nhưng dung lượng repo không giảm vì file vẫn nằm trong lịch sử commit). Sửa cây vẫn có như cũ.</li>
<li>Khôi phục ảnh đã xóa cứng hoặc bị mất khỏi nhật ký: tab Cài đặt, Khôi phục ảnh đã xóa, Tìm. App quét lịch sử commit (các file ảnh đã bị xóa, tối đa khoảng 40 commit gần nhất mỗi repo) và các file ảnh còn trong repo nhưng không có trong <code>data.json</code>. Ảnh dựng lại từ tên file có thể mất chiều cao, ghi chú, thẻ nếu không tìm thấy bản <code>data.json</code> cũ.</li>
<li>Tab Cài đặt có khung Mã nguồn: link GitHub, tải ZIP, sao chép lệnh clone và link các repo chứa ảnh khác (để người xem muốn clone thì tiện).</li>
<li>Nhiều repo ảnh: khi repo đầy thì chuyển sang repo mới, ảnh cũ vẫn hiện.</li>
</ul>
<p>Chưa làm: mã QR làm vật chuẩn, nhận diện loài bằng Pl@ntNet, nắn lại góc chụp, gắn thẻ AI hàng loạt cho ảnh cũ, nhận diện offline bằng mô hình CLIP chạy trong trình duyệt.</p>
<h2>Các file trong repo app</h2>
<table>
<thead>
<tr>
<th>File</th>
<th>Vai trò</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>index.html</code></td>
<td>Toàn bộ app (giao diện và code)</td>
</tr>
<tr>
<td><code>manifest.webmanifest</code></td>
<td>Để cài app ra màn hình chính</td>
</tr>
<tr>
<td><code>sw.js</code></td>
<td>Service worker, giúp mở lại khi mất mạng</td>
</tr>
<tr>
<td><code>data.json</code></td>
<td>Danh sách cây và mốc nhật ký. App tự ghi, đừng sửa tay</td>
</tr>
<tr>
<td><code>icon-192.png</code>, <code>icon-512.png</code></td>
<td>Biểu tượng app</td>
</tr>
</tbody>
</table>
<p>Repo ảnh chỉ cần README lúc tạo. Thư mục <code>photos/</code> do app tự tạo.</p>
<h2>Cách hoạt động</h2>
<pre><code>Điện thoại (app)  --token--&gt;  GitHub API
   |                              |
   | lưu tạm ảnh chờ gửi           +--&gt; repo app:   data.json
   | (IndexedDB)                   +--&gt; repo ảnh:   photos/&lt;cây&gt;/&lt;năm-tháng&gt;/&lt;id&gt;.jpg
   |                                                photos/.../&lt;id&gt;_t.jpg (thumbnail)
   +--&gt; mở trang xem công khai (GitHub Pages) -&gt; đọc data.json và ảnh
</code></pre>
<ul>
<li>Chụp và Lưu: ảnh nằm trên máy (đang ghi "chờ đồng bộ"). Bấm <strong>Đồng bộ</strong> thì đẩy lên GitHub trong một commit.</li>
<li>Ghi lên GitHub cần token. Xem ảnh công khai thì không cần đăng nhập gì.</li>
<li>Mỗi mốc ảnh có trường <code>rp</code> ghi tên repo chứa ảnh. Ảnh cũ không có <code>rp</code> thì app hiểu là nằm cùng repo app.</li>
<li>Cấu trúc <code>data.json</code>: <code>plants</code> (id, n tên, s loài, d ngày trồng, u thời điểm sửa) và <code>entries</code> (ảnh: id, plantId, ts, h chiều cao, note, tg thẻ, ai kết quả AI, dx chẩn đoán sâu bệnh, img, th, rp; sự kiện: thêm <code>ev</code>).</li>
</ul>
<h2>Cài đặt từ đầu</h2>
<ol>
<li>Tạo repo app (Public, tích Add a README).</li>
<li>Upload 6 file vào repo. Settings, Pages, Deploy from a branch, nhánh <code>main</code>, thư mục <code>/ (root)</code>.</li>
<li>Tạo fine-grained token: chỉ chọn các repo cần, quyền <strong>Contents = Read and write</strong>, đặt hạn dùng.</li>
<li>Mở link app trên điện thoại, tab <strong>Cài đặt</strong>: kiểm tra tài khoản, tên repo, nhánh. Dán token, Lưu.</li>
<li>(Tùy chọn) Dán Gemini API key lấy ở Google AI Studio. Không bật billing nếu muốn dùng gói free. Tích ô tự động phân tích nếu muốn AI chạy ngay khi chụp.</li>
<li>Thêm vào màn hình chính: Android dùng Chrome (Cài đặt ứng dụng), iPhone dùng Safari (Chia sẻ, Thêm vào MH chính).</li>
</ol>
<p>Token và API key lưu trong trình duyệt của từng điện thoại, nhập một lần cho mỗi máy.</p>
<h2>Khi repo ảnh sắp đầy (chuyển sang repo mới)</h2>
<ol>
<li>Tạo repo mới (Public, tích Add a README). Không upload <code>index.html</code> vào đó.</li>
<li>Bật Pages cho repo mới (<code>main</code>, <code>/ (root)</code>).</li>
<li>Sửa token ở GitHub: thêm repo mới vào Repository access, giữ Contents = Read and write.</li>
<li>Trong app, Cài đặt, ô <strong>Repo lưu ảnh</strong> điền tên repo mới, Lưu.</li>
<li>Chụp và đồng bộ như bình thường. Ảnh cũ vẫn hiện.</li>
<li>Giữ Pages bật ở mọi repo từng chứa ảnh, và đừng xóa repo cũ.</li>
</ol>
<p>Nút <strong>Kiểm tra dung lượng</strong> trong Cài đặt cho biết repo ảnh đã dùng bao nhiêu MB. App nhắc khi vượt khoảng 800 MB.</p>
<h2>Thống kê lượt xem (GoatCounter)</h2>
<ul>
<li>Script GoatCounter nằm ở cuối <code>index.html</code>, ngay trước <code>&lt;/body&gt;</code>. Dịch vụ miễn phí cho mục đích phi thương mại, đếm lượt xem và quốc gia, không dùng cookie, không hiện IP.</li>
<li>Xem số liệu ở trang thống kê của tôi (xem bảng thông tin ở đầu file).</li>
<li>Bỏ qua lượt xem của chính mình: mở link app kèm <code>#toggle-goatcounter</code> ở cuối, làm riêng cho từng trình duyệt hoặc điện thoại.</li>
<li>Trình chặn quảng cáo có thể chặn script nên số liệu thường thấp hơn thực tế.</li>
</ul>
<h2>Giới hạn cần nhớ</h2>
<ul>
<li>Site GitHub Pages tối đa 1 GB, băng thông giới hạn mềm 100 GB/tháng, giới hạn mềm khoảng 10 lần build mỗi giờ. Vì vậy app gom cả ngày vào một commit.</li>
<li>Repo nên dưới 1 GB (dưới 5 GB là mức khuyến nghị mạnh). Ảnh đã xóa vẫn còn trong lịch sử git, dung lượng không giảm.</li>
<li>Ảnh khoảng 150–300 KB thì mỗi repo dùng được khoảng 2–3 năm với 5 cây, mỗi cây một ảnh mỗi ngày.</li>
<li>Ảnh công khai: ai biết đường dẫn đều xem được. Token chỉ chặn người lạ ghi, không chặn xem.</li>
<li>GitHub Pages không dùng cho dịch vụ thương mại.</li>
</ul>
<h2>Xử lý sự cố</h2>
<table>
<thead>
<tr>
<th>Triệu chứng</th>
<th>Cách xử lý</th>
</tr>
</thead>
<tbody>
<tr>
<td>Đồng bộ báo 401 hoặc 403</td>
<td>Token sai, hết hạn, hoặc chưa có quyền Contents ở đúng repo. Tạo lại hoặc sửa token</td>
</tr>
<tr>
<td>Báo 422 "Update is not a fast forward"</td>
<td>GitHub vừa có commit mới nên app đọc phải bản cũ. Bản app mới đã tắt cache và tự thử lại. Nếu vẫn gặp, chờ khoảng 1 phút rồi bấm lại</td>
</tr>
<tr>
<td>Đồng bộ báo 404</td>
<td>Sai tên tài khoản, repo hoặc nhánh trong Cài đặt, hoặc token chưa gồm repo đó</td>
</tr>
<tr>
<td>Đồng bộ báo 409 hoặc repo trống</td>
<td>Repo chưa có commit nào. Tạo README rồi thử lại</td>
</tr>
<tr>
<td>Ảnh vừa đồng bộ chưa hiện trên mạng</td>
<td>Chờ 1–2 phút để Pages build xong rồi tải lại</td>
</tr>
<tr>
<td>Bấm Lưu báo "Chưa chọn cây"</td>
<td>Chọn cây ở ô Cây phía trên rồi bấm Lưu lại, ảnh vẫn còn. Chưa có cây thì thêm ở tab Cây rồi quay lại Lưu</td>
</tr>
<tr>
<td>AI tạo nhóm mới dù loài đã có, hoặc chọn nhầm cây</td>
<td>AI đặt tên loài lệch so với tên đã lưu. Chọn lại cây ở ô Cây trước khi Lưu. Cây tạo nhầm thì sửa tên loài hoặc xóa ở tab Cây</td>
</tr>
<tr>
<td>Hiện "Day ?"</td>
<td>Cây chưa có ngày trồng. Vào tab Cây, Sửa</td>
</tr>
<tr>
<td>Ảnh cũ không tìm thấy bằng từ khóa</td>
<td>Ảnh cũ chưa có thẻ hoặc ghi chú. Chỉ tìm được qua ghi chú hoặc kết quả AI nếu từng chạy</td>
</tr>
<tr>
<td>Timelapse nhiều ảnh chạy lâu</td>
<td>Video quay theo thời gian thực. Giữ màn hình sáng, đừng chuyển app khác</td>
</tr>
<tr>
<td>AI báo lỗi model</td>
<td>Sửa tên model Gemini trong Cài đặt thành model Flash hiện có</td>
</tr>
<tr>
<td>Đổi điện thoại, mất token</td>
<td>Tạo token mới và dán lại. Ảnh đã đồng bộ không mất</td>
</tr>
<tr>
<td>Ảnh "chờ đồng bộ" biến mất</td>
<td>Đã xóa dữ liệu trình duyệt trước khi đồng bộ. Đừng xóa khi còn ảnh chờ</td>
</tr>
</tbody>
</table>
<h2>Bảo mật</h2>
<ul>
<li>Giữ kín token, không gửi hay đăng lên mạng. Nghi bị lộ thì xóa (revoke) ở GitHub Settings, Fine-grained tokens, rồi tạo cái mới.</li>
<li>Gói free của Gemini cho phép Google dùng dữ liệu để cải thiện sản phẩm. Không muốn gửi ảnh thì tắt tự động phân tích và đừng bấm nút AI.</li>
<li>Gemini key không để trong code hay commit lên repo. Nghi lộ thì xóa key ở AI Studio và tạo key mới.</li>
</ul>
<h2>Backup</h2>
<ul>
<li>Ảnh và dữ liệu nằm trong repo GitHub. Định kỳ tải về bằng Code, Download ZIP của từng repo (repo app và các repo ảnh).</li>
</ul>
<h2>Nhật ký thay đổi của tôi</h2>
<ul>
<li>(ghi ngày, việc đã làm: tạo repo, đổi repo ảnh, đổi token...)</li>
<li>03/12/2026: README cập nhật theo bản app có tìm kiếm, thẻ đặc điểm, tự động AI khi chụp, nhiều repo ảnh.</li>
<li>03/12/2026: Chụp ảnh không còn bắt buộc chọn cây trước (chọn sau khi chụp được). Bật tự động AI thì tự chọn cây theo loài, loài mới thì tự tạo nhóm. Đã sửa <code>index.html</code>, upload đè vào repo app.</li>
</ul>
</section>
<section id="s-en" lang="en" hidden>
<h1>Plant Journal (PWA running on GitHub Pages)</h1>
<p>A web app for taking photos, measuring height and tracking plant growth every day. There is no separate server: the interface runs on GitHub Pages, and photos and data are stored directly in GitHub repos.</p>
<blockquote>
<p>The app interface is currently in Vietnamese. Button and tab names below are given in English with the Vietnamese label in parentheses on first use.</p>
</blockquote>
<table>
<thead>
<tr>
<th>Vietnamese label</th>
<th>English</th>
</tr>
</thead>
<tbody>
<tr>
<td>Cây</td>
<td>Plants (tab)</td>
</tr>
<tr>
<td>Nhật ký</td>
<td>Journal (tab)</td>
</tr>
<tr>
<td>Cài đặt</td>
<td>Settings (tab)</td>
</tr>
<tr>
<td>Đồng bộ</td>
<td>Sync</td>
</tr>
<tr>
<td>Lưu</td>
<td>Save</td>
</tr>
<tr>
<td>Lưu sự kiện</td>
<td>Save event</td>
</tr>
<tr>
<td>Sửa</td>
<td>Edit</td>
</tr>
<tr>
<td>Xóa / Xóa hẳn</td>
<td>Delete / Delete permanently</td>
</tr>
<tr>
<td>Khôi phục</td>
<td>Restore</td>
</tr>
<tr>
<td>Thùng rác</td>
<td>Trash</td>
</tr>
<tr>
<td>Xem thêm</td>
<td>Show more</td>
</tr>
<tr>
<td>AI phân tích</td>
<td>AI analyze</td>
</tr>
<tr>
<td>Chất lượng ảnh</td>
<td>Photo quality</td>
</tr>
<tr>
<td>Repo lưu ảnh</td>
<td>Photo repo</td>
</tr>
<tr>
<td>Kiểm tra dung lượng</td>
<td>Check storage</td>
</tr>
<tr>
<td>Khôi phục ảnh đã xóa</td>
<td>Recover deleted photos</td>
</tr>
<tr>
<td>Mã nguồn</td>
<td>Source code</td>
</tr>
</tbody>
</table>
<h2>My information (fill in when using)</h2>
<table>
<thead>
<tr>
<th>Item</th>
<th>Value</th>
</tr>
</thead>
<tbody>
<tr>
<td>GitHub account</td>
<td></td>
</tr>
<tr>
<td>App repo (has <code>index.html</code>)</td>
<td></td>
</tr>
<tr>
<td>App link</td>
<td><code>https://&lt;account&gt;.github.io/&lt;app-repo&gt;/</code></td>
</tr>
<tr>
<td>Photo repo currently in use</td>
<td></td>
</tr>
<tr>
<td>Old photo repos</td>
<td></td>
</tr>
<tr>
<td>Token expires on</td>
<td></td>
</tr>
<tr>
<td>View statistics page</td>
<td>https://mothai3shigo.goatcounter.com (login required)</td>
</tr>
<tr>
<td>Start date</td>
<td></td>
</tr>
</tbody>
</table>
<p>Do not write tokens or API keys in this file.</p>
<h2>Features</h2>
<ul>
<li>Add a plant: name, species, planting date. Plants of the same species are grouped together.</li>
<li>Take photos with the phone camera (opens the phone's Camera app, so focusing is handled by the device), or pick an existing photo from the phone. The app automatically downsizes by the Photo quality setting in Settings: Economy 1280 px, Balanced 1600 px (default), Sharper 2000 px. Thumbnail 400 px. Choosing the plant in the Plant box can be done before or after taking the photo: the box is empty by default, and if you tap Save without choosing, the app reminds you and keeps the photo you are working on (if you reload or close the page before saving, it is lost and you must retake it).</li>
<li>Measure height: tap 2 points on a reference object (e.g. a tape measure) and enter the real distance, then tap the base and the tip of the plant. You can also type the cm value by hand.</li>
<li>Shows "Day N" counted from the planting date. If you edit the planting date, all old photos update automatically.</li>
<li>AI (Gemini, optional): guesses the species and growth stage, reads the numbers on the ruler and suggests feature tags. Results are for reference only, and I confirm before saving. You can enable automatic analysis right when taking a photo (Settings tab). When automatic mode is on, the AI also picks the plant group by itself: if the species matches an existing one, it selects that plant (if several plants share the species, it picks the one photographed most recently); a new species creates a new group and plant named after the species (planting date set to the photo date, fix it later in the Plants tab); if the species is not recognized, it goes into the "Chưa rõ loài" (Unknown species) group. If the AI reports an error, nothing is created automatically and you choose the plant by hand. The app sends the list of existing species along so the AI returns exact names and avoids duplicates. You can change the plant in the Plant box before saving. The manual "AI analyze" button only shows the result and does not change the group.</li>
<li>AI pest and disease diagnosis (leaf scorch, yellowing, aphids, thrips...): lists up to 3 possibilities, how to check further and treatment directions, preferring non-chemical methods. For reference only, and it does not name products or doses. Results are saved per photo and are searchable.</li>
<li>Feature tags when taking a photo: Young leaves, Wilting leaves, Yellowing, Budding, Flowering, Fruiting, Pests/disease, or type your own tag. Used for searching later.</li>
<li>Search in the Journal tab: by keyword (notes, tags, species, AI results, events; no need to type accents) and by date range, across all plants or a single plant. Below the search box are frequently used tags (with counts); tap one to search quickly when you only vaguely remember.</li>
<li>Log fertilizing and spraying events by date (can apply to all plants of the same species). Recorded only when you tap Save event.</li>
<li>Entries for the same plant on the same day (photo, fertilizing, spraying) sit on the same side, with the photo placed before the events.</li>
<li>Journal: a zig-zag timeline per plant (photo on one side of the axis; date, Day, height and notes on the other), grouped by species (trunk) then plant (branch). Includes a height chart with fertilizing and spraying markers.</li>
<li>Full-screen photo viewer with zoom and drag.</li>
<li>Smooth with many photos: lazy-loaded images, only the opened plant is built, and each plant shows its 30 most recent entries (Show more loads more).</li>
<li>Create a timelapse video, each frame labeled Day N in the top-left corner.</li>
<li>Soft delete: Delete only moves a photo or plant to the <strong>Trash</strong> (Settings tab), and the files stay in the repo. From the Trash, tap Restore to bring it back, or Delete permanently to remove the files from the repo (the Pages site gets lighter, but repo size does not shrink because the files remain in commit history). Editing a plant works as before.</li>
<li>Recover photos that were hard-deleted or lost from the journal: Settings tab, Recover deleted photos, Search. The app scans commit history (deleted image files, up to about the 40 most recent commits per repo) and image files that are still in the repo but not in <code>data.json</code>. Photos rebuilt from file names may lose height, notes and tags if no older copy of <code>data.json</code> is found.</li>
<li>The Settings tab has a Source code panel: GitHub link, ZIP download, copy the clone command, and links to the other repos holding photos (handy for viewers who want to clone).</li>
<li>Multiple photo repos: when a repo is full, switch to a new one, and old photos still show.</li>
</ul>
<p>Not done yet: QR code as a reference object, species recognition with Pl@ntNet, perspective correction of the shot, bulk AI tagging for old photos, offline recognition with a CLIP model running in the browser.</p>
<h2>Files in the app repo</h2>
<table>
<thead>
<tr>
<th>File</th>
<th>Role</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>index.html</code></td>
<td>The whole app (interface and code)</td>
</tr>
<tr>
<td><code>manifest.webmanifest</code></td>
<td>For installing the app to the home screen</td>
</tr>
<tr>
<td><code>sw.js</code></td>
<td>Service worker, helps reopen the app when offline</td>
</tr>
<tr>
<td><code>data.json</code></td>
<td>List of plants and journal entries. The app writes it itself, do not edit by hand</td>
</tr>
<tr>
<td><code>icon-192.png</code>, <code>icon-512.png</code></td>
<td>App icons</td>
</tr>
</tbody>
</table>
<p>The photo repo only needs a README when created. The <code>photos/</code> folder is created by the app.</p>
<h2>How it works</h2>
<pre><code>Phone (app)  --token--&gt;  GitHub API
   |                         |
   | temporarily stores      +--&gt; app repo:   data.json
   | photos awaiting sync    +--&gt; photo repo: photos/&lt;plant&gt;/&lt;year-month&gt;/&lt;id&gt;.jpg
   | (IndexedDB)                              photos/.../&lt;id&gt;_t.jpg (thumbnail)
   |
   +--&gt; open public viewing page (GitHub Pages) -&gt; reads data.json and photos
</code></pre>
<ul>
<li>Take a photo and Save: the photo stays on the phone (marked "waiting to sync"). Tap <strong>Sync</strong> to push everything to GitHub in one commit.</li>
<li>Writing to GitHub needs a token. Viewing photos publicly needs no login.</li>
<li>Each photo entry has an <code>rp</code> field with the name of the repo holding the photo. Old photos without <code>rp</code> are understood to be in the same repo as the app.</li>
<li><code>data.json</code> structure: <code>plants</code> (id, n name, s species, d planting date, u last edited time) and <code>entries</code> (photo: id, plantId, ts, h height, note, tg tags, ai AI result, dx pest/disease diagnosis, img, th, rp; event: adds <code>ev</code>).</li>
</ul>
<h2>Setup from scratch</h2>
<ol>
<li>Create the app repo (Public, tick Add a README).</li>
<li>Upload the 6 files to the repo. Settings, Pages, Deploy from a branch, branch <code>main</code>, folder <code>/ (root)</code>.</li>
<li>Create a fine-grained token: select only the needed repos, permission <strong>Contents = Read and write</strong>, and set an expiry.</li>
<li>Open the app link on the phone, <strong>Settings</strong> tab: check the account, repo name and branch. Paste the token, Save.</li>
<li>(Optional) Paste a Gemini API key from Google AI Studio. Do not enable billing if you want to stay on the free tier. Tick the automatic analysis box if you want the AI to run right when you take a photo.</li>
<li>Add to the home screen: on Android use Chrome (Install app), on iPhone use Safari (Share, Add to Home Screen).</li>
</ol>
<p>The token and API key are stored in each phone's browser, entered once per device.</p>
<h2>When the photo repo is nearly full (switch to a new repo)</h2>
<ol>
<li>Create a new repo (Public, tick Add a README). Do not upload <code>index.html</code> into it.</li>
<li>Enable Pages for the new repo (<code>main</code>, <code>/ (root)</code>).</li>
<li>Edit the token on GitHub: add the new repo under Repository access, keeping Contents = Read and write.</li>
<li>In the app, Settings, fill the <strong>Photo repo</strong> box with the new repo name, Save.</li>
<li>Take photos and sync as usual. Old photos still show.</li>
<li>Keep Pages enabled on every repo that ever held photos, and do not delete old repos.</li>
</ol>
<p>The <strong>Check storage</strong> button in Settings shows how many MB the photo repo uses. The app warns when it goes over about 800 MB.</p>
<h2>View statistics (GoatCounter)</h2>
<ul>
<li>The GoatCounter script is at the end of <code>index.html</code>, right before <code>&lt;/body&gt;</code>. The service is free for non-commercial use, counts views and countries, uses no cookies and shows no IPs.</li>
<li>View the numbers on my statistics page (see the information table at the top).</li>
<li>To exclude your own visits: open the app link with <code>#toggle-goatcounter</code> at the end, done separately for each browser or phone.</li>
<li>Ad blockers may block the script, so the numbers are often lower than reality.</li>
</ul>
<h2>Limits to remember</h2>
<ul>
<li>A GitHub Pages site is at most 1 GB, bandwidth has a soft limit of 100 GB/month, and there is a soft limit of about 10 builds per hour. That is why the app batches a whole day into one commit.</li>
<li>A repo should stay under 1 GB (under 5 GB is the strongly recommended ceiling). Deleted photos remain in git history, so size does not shrink.</li>
<li>At about 150–300 KB per photo, each repo lasts about 2–3 years with 5 plants and one photo per plant per day.</li>
<li>Photos are public: anyone who knows the path can view them. The token only blocks strangers from writing, not from viewing.</li>
<li>GitHub Pages must not be used for commercial services.</li>
</ul>
<h2>Troubleshooting</h2>
<table>
<thead>
<tr>
<th>Symptom</th>
<th>Fix</th>
</tr>
</thead>
<tbody>
<tr>
<td>Sync reports 401 or 403</td>
<td>Token is wrong, expired, or lacks Contents permission on the right repo. Recreate or edit the token</td>
</tr>
<tr>
<td>Reports 422 "Update is not a fast forward"</td>
<td>GitHub just got a new commit so the app read an old copy. The newer app has caching off and retries automatically. If it still happens, wait about 1 minute and tap again</td>
</tr>
<tr>
<td>Sync reports 404</td>
<td>Wrong account, repo or branch name in Settings, or the token does not include that repo</td>
</tr>
<tr>
<td>Sync reports 409 or the repo is empty</td>
<td>The repo has no commits yet. Create a README, then try again</td>
</tr>
<tr>
<td>A just-synced photo does not show online yet</td>
<td>Wait 1–2 minutes for the Pages build to finish, then reload</td>
</tr>
<tr>
<td>Tapping Save reports "Chưa chọn cây" (no plant chosen)</td>
<td>Choose a plant in the Plant box above, then tap Save again; the photo is still there. If there are no plants yet, add one in the Plants tab, then come back and Save</td>
</tr>
<tr>
<td>AI creates a new group even though the species exists, or picks the wrong plant</td>
<td>The AI named the species differently from the stored name. Choose the plant again in the Plant box before saving. If a plant was created by mistake, fix its species name or delete it in the Plants tab</td>
</tr>
<tr>
<td>Shows "Day ?"</td>
<td>The plant has no planting date. Go to the Plants tab, Edit</td>
</tr>
<tr>
<td>Old photos are not found by keyword</td>
<td>Old photos have no tags or notes. They can only be found through notes or AI results if the AI was ever run on them</td>
</tr>
<tr>
<td>Timelapse with many photos takes long</td>
<td>The video records in real time. Keep the screen on and do not switch to another app</td>
</tr>
<tr>
<td>AI reports a model error</td>
<td>Change the Gemini model name in Settings to a currently available Flash model</td>
</tr>
<tr>
<td>Changed phone, lost the token</td>
<td>Create a new token and paste it again. Photos already synced are not lost</td>
</tr>
<tr>
<td>Photos "waiting to sync" disappeared</td>
<td>Browser data was cleared before syncing. Do not clear it while photos are waiting</td>
</tr>
</tbody>
</table>
<h2>Security</h2>
<ul>
<li>Keep the token secret, do not send or post it online. If you suspect it leaked, revoke it at GitHub Settings, Fine-grained tokens, then create a new one.</li>
<li>The free Gemini tier lets Google use the data to improve its products. If you do not want to send photos, turn off automatic analysis and do not tap the AI button.</li>
<li>Do not put the Gemini key in code or commit it to a repo. If you suspect it leaked, delete the key in AI Studio and create a new one.</li>
</ul>
<h2>Backup</h2>
<ul>
<li>Photos and data live in GitHub repos. Download them regularly with Code, Download ZIP for each repo (the app repo and the photo repos).</li>
</ul>
<h2>My change log</h2>
<ul>
<li>(write the date and what was done: created repo, changed photo repo, changed token...)</li>
<li>03/12/2026: README updated for the app version with search, feature tags, automatic AI on capture, multiple photo repos.</li>
<li>03/12/2026: Taking a photo no longer requires choosing a plant first (you can choose after taking it). With automatic AI on, the plant is picked by species, and a new species creates a new group automatically. <code>index.html</code> was edited, upload it over the one in the app repo.</li>
</ul>
</section>
<section id="s-th" lang="th" hidden>
<h1>บันทึกต้นไม้ (PWA ที่รันบน GitHub Pages)</h1>
<p>เว็บแอปสำหรับถ่ายภาพ วัดความสูง และติดตามการเจริญเติบโตของต้นไม้ทุกวัน ไม่มีเซิร์ฟเวอร์แยกต่างหาก: หน้าจอทำงานบน GitHub Pages ส่วนรูปภาพและข้อมูลเก็บไว้ใน repo ของ GitHub โดยตรง</p>
<blockquote>
<p>ปัจจุบันหน้าจอของแอปเป็นภาษาเวียดนาม ชื่อปุ่มและแท็บด้านล่างจึงเขียนเป็นภาษาไทยพร้อมป้ายภาษาเวียดนามในวงเล็บตามตารางนี้</p>
</blockquote>
<table>
<thead>
<tr>
<th>ป้ายในแอป (เวียดนาม)</th>
<th>ภาษาไทย</th>
</tr>
</thead>
<tbody>
<tr>
<td>Cây</td>
<td>ต้นไม้ (แท็บ)</td>
</tr>
<tr>
<td>Nhật ký</td>
<td>บันทึก (แท็บ)</td>
</tr>
<tr>
<td>Cài đặt</td>
<td>ตั้งค่า (แท็บ)</td>
</tr>
<tr>
<td>Đồng bộ</td>
<td>ซิงค์</td>
</tr>
<tr>
<td>Lưu</td>
<td>บันทึก</td>
</tr>
<tr>
<td>Lưu sự kiện</td>
<td>บันทึกกิจกรรม</td>
</tr>
<tr>
<td>Sửa</td>
<td>แก้ไข</td>
</tr>
<tr>
<td>Xóa / Xóa hẳn</td>
<td>ลบ / ลบถาวร</td>
</tr>
<tr>
<td>Khôi phục</td>
<td>กู้คืน</td>
</tr>
<tr>
<td>Thùng rác</td>
<td>ถังขยะ</td>
</tr>
<tr>
<td>Xem thêm</td>
<td>ดูเพิ่ม</td>
</tr>
<tr>
<td>AI phân tích</td>
<td>AI วิเคราะห์</td>
</tr>
<tr>
<td>Chất lượng ảnh</td>
<td>คุณภาพรูป</td>
</tr>
<tr>
<td>Repo lưu ảnh</td>
<td>Repo เก็บรูป</td>
</tr>
<tr>
<td>Kiểm tra dung lượng</td>
<td>ตรวจสอบพื้นที่</td>
</tr>
<tr>
<td>Khôi phục ảnh đã xóa</td>
<td>กู้คืนรูปที่ลบแล้ว</td>
</tr>
<tr>
<td>Mã nguồn</td>
<td>ซอร์สโค้ด</td>
</tr>
</tbody>
</table>
<h2>ข้อมูลของฉัน (กรอกเมื่อใช้งาน)</h2>
<table>
<thead>
<tr>
<th>รายการ</th>
<th>ค่า</th>
</tr>
</thead>
<tbody>
<tr>
<td>บัญชี GitHub</td>
<td></td>
</tr>
<tr>
<td>Repo ของแอป (มี <code>index.html</code>)</td>
<td></td>
</tr>
<tr>
<td>ลิงก์แอป</td>
<td><code>https://&lt;บัญชี&gt;.github.io/&lt;repo-แอป&gt;/</code></td>
</tr>
<tr>
<td>Repo รูปที่ใช้อยู่</td>
<td></td>
</tr>
<tr>
<td>Repo รูปเก่า</td>
<td></td>
</tr>
<tr>
<td>โทเค็นหมดอายุวันที่</td>
<td></td>
</tr>
<tr>
<td>หน้าสถิติการเข้าชม</td>
<td>https://mothai3shigo.goatcounter.com (ต้องเข้าสู่ระบบ)</td>
</tr>
<tr>
<td>วันที่เริ่มใช้</td>
<td></td>
</tr>
</tbody>
</table>
<p>อย่าเขียนโทเค็นหรือ API key ลงในไฟล์นี้</p>
<h2>ฟีเจอร์</h2>
<ul>
<li>เพิ่มต้นไม้: ชื่อ ชนิดพืช วันที่ปลูก ต้นไม้ชนิดเดียวกันจะถูกจัดเป็นกลุ่มเดียวกัน</li>
<li>ถ่ายภาพด้วยกล้องโทรศัพท์ (เปิดแอปกล้องของเครื่อง การโฟกัสจึงเป็นหน้าที่ของเครื่อง) หรือเลือกรูปที่มีอยู่ในเครื่อง แอปย่อรูปอัตโนมัติตามหัวข้อคุณภาพรูปในตั้งค่า: ประหยัด 1280 px, สมดุล 1600 px (ค่าเริ่มต้น), คมชัดขึ้น 2000 px ภาพย่อ 400 px การเลือกต้นไม้ในช่องต้นไม้ทำก่อนหรือหลังถ่ายภาพก็ได้: ช่องนี้ว่างเป็นค่าเริ่มต้น หากกดบันทึกโดยยังไม่เลือก แอปจะเตือนและเก็บรูปที่กำลังทำอยู่ไว้ (ถ้ารีโหลดหรือปิดหน้าก่อนบันทึกจะหายและต้องถ่ายใหม่)</li>
<li>วัดความสูง: แตะ 2 จุดบนวัตถุอ้างอิง (เช่น ตลับเมตร) แล้วกรอกระยะจริง จากนั้นแตะที่โคนและยอดของต้นไม้ หรือพิมพ์ค่า cm เองก็ได้</li>
<li>แสดง "Day N" นับจากวันที่ปลูก ถ้าแก้วันที่ปลูก รูปเก่าทุกรูปจะเปลี่ยนตามอัตโนมัติ</li>
<li>AI (Gemini, ไม่บังคับ): เดาชนิดพืชและระยะการเจริญเติบโต อ่านตัวเลขบนไม้บรรทัด และแนะนำแท็บลักษณะ ผลลัพธ์ใช้อ้างอิงเท่านั้น และฉันยืนยันก่อนบันทึกเสมอ เปิดการวิเคราะห์อัตโนมัติทันทีที่ถ่ายภาพได้ (แท็บตั้งค่า) เมื่อเปิดโหมดอัตโนมัติ AI จะเลือกกลุ่มต้นไม้ให้ด้วย: ถ้าชนิดพืชตรงกับที่มีอยู่แล้วจะเลือกต้นนั้น (ถ้ามีหลายต้นชนิดเดียวกันจะเลือกต้นที่ถ่ายล่าสุด) ถ้าเป็นชนิดใหม่จะสร้างกลุ่มและต้นไม้ใหม่ตั้งชื่อตามชนิดพืช (วันที่ปลูกตั้งเป็นวันที่ถ่าย แก้ภายหลังได้ในแท็บต้นไม้) ถ้าจำแนกชนิดไม่ได้จะใส่ในกลุ่ม "Chưa rõ loài" (ไม่ทราบชนิด) ถ้า AI รายงานข้อผิดพลาดจะไม่สร้างอะไรเอง ให้เลือกต้นไม้ด้วยตนเอง แอปส่งรายการชนิดพืชที่มีอยู่ไปให้ AI ด้วย เพื่อให้ตอบชื่อตรงกันและไม่สร้างซ้ำ สามารถเปลี่ยนต้นไม้ในช่องต้นไม้ได้ก่อนบันทึก ปุ่ม "AI วิเคราะห์" ที่กดเองจะแสดงผลลัพธ์เท่านั้น ไม่เปลี่ยนกลุ่ม</li>
<li>วินิจฉัยศัตรูพืชและโรคด้วย AI (ใบไหม้ ใบเหลือง เพลี้ยอ่อน เพลี้ยไฟ...): แสดงความเป็นไปได้สูงสุด 3 ข้อ วิธีตรวจเพิ่มเติม และแนวทางจัดการ โดยให้ความสำคัญกับวิธีที่ไม่ใช้สารเคมีก่อน ใช้อ้างอิงเท่านั้น ไม่ระบุชื่อยาหรือปริมาณ ผลลัพธ์บันทึกแยกตามรูป และค้นหาได้</li>
<li>แท็กลักษณะตอนถ่ายภาพ: ใบอ่อน ใบเหี่ยว ใบเหลือง ออกตา ออกดอก ออกผล ศัตรูพืช/โรค หรือพิมพ์แท็กอื่นเอง ใช้สำหรับค้นหาภายหลัง</li>
<li>ค้นหาในแท็บบันทึก: ตามคำสำคัญ (บันทึกย่อ แท็ก ชนิดพืช ผลลัพธ์ AI กิจกรรม; ไม่ต้องพิมพ์วรรณยุกต์/เครื่องหมายกำกับ) และตามช่วงวันที่ ในต้นไม้ทั้งหมดหรือต้นเดียว ใต้ช่องค้นหามีแท็กที่ใช้บ่อย (พร้อมจำนวนครั้ง) แตะเพื่อค้นหาเร็วเมื่อจำได้แค่ลาง ๆ</li>
<li>บันทึกกิจกรรมใส่ปุ๋ยและพ่นยาตามวันที่ (ใช้กับต้นไม้ทุกต้นชนิดเดียวกันได้) บันทึกเมื่อกดบันทึกกิจกรรมเท่านั้น</li>
<li>รายการของต้นไม้ต้นเดียวกันในวันเดียวกัน (รูป ใส่ปุ๋ย พ่นยา) จะอยู่ด้านเดียวกัน โดยรูปอยู่ก่อนกิจกรรม</li>
<li>บันทึก: ไทม์ไลน์แบบซิกแซกต่อต้นไม้ (รูปอยู่ด้านหนึ่งของแกน วันที่ Day ความสูง และบันทึกย่ออยู่อีกด้าน) จัดกลุ่มตามชนิดพืช (ลำต้น) แล้วตามต้นไม้ (กิ่ง) มีกราฟความสูงพร้อมเส้นแสดงการใส่ปุ๋ยและพ่นยา</li>
<li>ตัวดูรูปเต็มจอ ซูมและลากได้</li>
<li>ลื่นไหลแม้มีรูปจำนวนมาก: โหลดรูปแบบ lazy สร้างเฉพาะต้นไม้ที่เปิดอยู่ และแต่ละต้นแสดง 30 รายการล่าสุด (ปุ่มดูเพิ่มเพื่อโหลดเพิ่ม)</li>
<li>สร้างวิดีโอไทม์แลปส์ ทุกเฟรมมีป้าย Day N ที่มุมซ้ายบน</li>
<li>ลบแบบอ่อน: ปุ่มลบเพียงย้ายรูปหรือต้นไม้ไปที่ <strong>ถังขยะ</strong> (แท็บตั้งค่า) ไฟล์ยังอยู่ใน repo จากถังขยะกดกู้คืนเพื่อนำกลับมา หรือลบถาวรเพื่อลบไฟล์ออกจาก repo (หน้า Pages เบาลง แต่ขนาด repo ไม่ลดเพราะไฟล์ยังอยู่ในประวัติ commit) การแก้ไขต้นไม้ยังใช้ได้เหมือนเดิม</li>
<li>กู้คืนรูปที่ถูกลบถาวรหรือหายจากบันทึก: แท็บตั้งค่า กู้คืนรูปที่ลบแล้ว ค้นหา แอปสแกนประวัติ commit (ไฟล์รูปที่ถูกลบ สูงสุดประมาณ 40 commit ล่าสุดต่อ repo) และไฟล์รูปที่ยังอยู่ใน repo แต่ไม่มีใน <code>data.json</code> รูปที่สร้างกลับจากชื่อไฟล์อาจสูญเสียความสูง บันทึกย่อ และแท็ก หากไม่พบ <code>data.json</code> ฉบับเก่า</li>
<li>แท็บตั้งค่ามีกรอบซอร์สโค้ด: ลิงก์ GitHub ดาวน์โหลด ZIP คัดลอกคำสั่ง clone และลิงก์ repo อื่นที่เก็บรูป (สะดวกสำหรับผู้ชมที่อยากทำ clone)</li>
<li>หลาย repo รูป: เมื่อ repo เต็มให้เปลี่ยนไปใช้ repo ใหม่ รูปเก่ายังแสดงได้</li>
</ul>
<p>ยังไม่ได้ทำ: QR code เป็นวัตถุอ้างอิง การจำแนกชนิดพืชด้วย Pl@ntNet การปรับมุมภาพให้ตรง การติดแท็ก AI ให้รูปเก่าเป็นชุด การจำแนกแบบออฟไลน์ด้วยโมเดล CLIP ที่รันในเบราว์เซอร์</p>
<h2>ไฟล์ใน repo ของแอป</h2>
<table>
<thead>
<tr>
<th>ไฟล์</th>
<th>หน้าที่</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>index.html</code></td>
<td>แอปทั้งหมด (หน้าจอและโค้ด)</td>
</tr>
<tr>
<td><code>manifest.webmanifest</code></td>
<td>สำหรับติดตั้งแอปบนหน้าจอหลัก</td>
</tr>
<tr>
<td><code>sw.js</code></td>
<td>Service worker ช่วยให้เปิดซ้ำได้เมื่อไม่มีเน็ต</td>
</tr>
<tr>
<td><code>data.json</code></td>
<td>รายการต้นไม้และรายการบันทึก แอปเขียนเอง ห้ามแก้ด้วยมือ</td>
</tr>
<tr>
<td><code>icon-192.png</code>, <code>icon-512.png</code></td>
<td>ไอคอนแอป</td>
</tr>
</tbody>
</table>
<p>Repo รูปต้องการแค่ README ตอนสร้าง โฟลเดอร์ <code>photos/</code> แอปสร้างเอง</p>
<h2>หลักการทำงาน</h2>
<pre><code>โทรศัพท์ (แอป)  --โทเค็น--&gt;  GitHub API
   |                            |
   | เก็บรูปที่รอซิงค์ชั่วคราว    +--&gt; repo แอป:    data.json
   | (IndexedDB)                +--&gt; repo รูป:    photos/&lt;ต้นไม้&gt;/&lt;ปี-เดือน&gt;/&lt;id&gt;.jpg
   |                                              photos/.../&lt;id&gt;_t.jpg (ภาพย่อ)
   |
   +--&gt; เปิดหน้าดูสาธารณะ (GitHub Pages) -&gt; อ่าน data.json และรูป
</code></pre>
<ul>
<li>ถ่ายภาพแล้วบันทึก: รูปอยู่ในเครื่อง (ระบุว่า "รอซิงค์") กด <strong>ซิงค์</strong> เพื่อส่งขึ้น GitHub ใน commit เดียว</li>
<li>การเขียนลง GitHub ต้องใช้โทเค็น การดูรูปแบบสาธารณะไม่ต้องเข้าสู่ระบบ</li>
<li>รายการรูปแต่ละรายการมีฟิลด์ <code>rp</code> ระบุชื่อ repo ที่เก็บรูป รูปเก่าที่ไม่มี <code>rp</code> แอปถือว่าอยู่ใน repo เดียวกับแอป</li>
<li>โครงสร้าง <code>data.json</code>: <code>plants</code> (id, n ชื่อ, s ชนิดพืช, d วันที่ปลูก, u เวลาที่แก้ไข) และ <code>entries</code> (รูป: id, plantId, ts, h ความสูง, note, tg แท็ก, ai ผลลัพธ์ AI, dx ผลวินิจฉัยศัตรูพืช/โรค, img, th, rp; กิจกรรม: เพิ่ม <code>ev</code>)</li>
</ul>
<h2>ติดตั้งตั้งแต่ต้น</h2>
<ol>
<li>สร้าง repo แอป (Public, ติ๊ก Add a README)</li>
<li>อัปโหลดไฟล์ 6 ไฟล์ลง repo Settings, Pages, Deploy from a branch, สาขา <code>main</code>, โฟลเดอร์ <code>/ (root)</code></li>
<li>สร้าง fine-grained token: เลือกเฉพาะ repo ที่ต้องใช้ สิทธิ์ <strong>Contents = Read and write</strong> และกำหนดวันหมดอายุ</li>
<li>เปิดลิงก์แอปบนโทรศัพท์ แท็บ <strong>ตั้งค่า</strong>: ตรวจสอบบัญชี ชื่อ repo และสาขา วางโทเค็น แล้วบันทึก</li>
<li>(ไม่บังคับ) วาง Gemini API key ที่ขอจาก Google AI Studio อย่าเปิด billing หากต้องการใช้แพ็กเกจฟรี ติ๊กช่องวิเคราะห์อัตโนมัติหากต้องการให้ AI ทำงานทันทีที่ถ่ายภาพ</li>
<li>เพิ่มลงหน้าจอหลัก: Android ใช้ Chrome (ติดตั้งแอป), iPhone ใช้ Safari (แชร์, เพิ่มลงหน้าจอโฮม)</li>
</ol>
<p>โทเค็นและ API key เก็บในเบราว์เซอร์ของแต่ละเครื่อง กรอกครั้งเดียวต่อเครื่อง</p>
<h2>เมื่อ repo รูปใกล้เต็ม (เปลี่ยนไป repo ใหม่)</h2>
<ol>
<li>สร้าง repo ใหม่ (Public, ติ๊ก Add a README) อย่าอัปโหลด <code>index.html</code> เข้าไป</li>
<li>เปิด Pages ให้ repo ใหม่ (<code>main</code>, <code>/ (root)</code>)</li>
<li>แก้โทเค็นบน GitHub: เพิ่ม repo ใหม่ใน Repository access โดยคงสิทธิ์ Contents = Read and write</li>
<li>ในแอป ตั้งค่า กรอกชื่อ repo ใหม่ในช่อง <strong>Repo เก็บรูป</strong> แล้วบันทึก</li>
<li>ถ่ายภาพและซิงค์ตามปกติ รูปเก่ายังแสดงอยู่</li>
<li>เปิด Pages ไว้ในทุก repo ที่เคยเก็บรูป และอย่าลบ repo เก่า</li>
</ol>
<p>ปุ่ม <strong>ตรวจสอบพื้นที่</strong> ในตั้งค่าแสดงว่า repo รูปใช้ไปกี่ MB แอปเตือนเมื่อเกินประมาณ 800 MB</p>
<h2>สถิติการเข้าชม (GoatCounter)</h2>
<ul>
<li>สคริปต์ GoatCounter อยู่ท้ายสุดของ <code>index.html</code> ก่อน <code>&lt;/body&gt;</code> บริการฟรีสำหรับการใช้งานที่ไม่ใช่เชิงพาณิชย์ นับจำนวนการเข้าชมและประเทศ ไม่ใช้คุกกี้ และไม่แสดง IP</li>
<li>ดูตัวเลขที่หน้าสถิติของฉัน (ดูตารางข้อมูลด้านบนของไฟล์)</li>
<li>ไม่นับการเข้าชมของตัวเอง: เปิดลิงก์แอปพร้อมต่อท้าย <code>#toggle-goatcounter</code> ทำแยกสำหรับแต่ละเบราว์เซอร์หรือโทรศัพท์</li>
<li>โปรแกรมบล็อกโฆษณาอาจบล็อกสคริปต์ ตัวเลขจึงมักต่ำกว่าความเป็นจริง</li>
</ul>
<h2>ข้อจำกัดที่ต้องจำ</h2>
<ul>
<li>ไซต์ GitHub Pages ใหญ่สุด 1 GB แบนด์วิดท์มีขีดจำกัดแบบยืดหยุ่น 100 GB/เดือน และขีดจำกัดแบบยืดหยุ่นประมาณ 10 บิลด์ต่อชั่วโมง ด้วยเหตุนี้แอปจึงรวมทั้งวันไว้ใน commit เดียว</li>
<li>Repo ควรมีขนาดต่ำกว่า 1 GB (ต่ำกว่า 5 GB คือระดับที่แนะนำอย่างยิ่ง) รูปที่ลบแล้วยังอยู่ในประวัติ git ขนาดจึงไม่ลดลง</li>
<li>รูปขนาดประมาณ 150–300 KB ใช้ได้ประมาณ 2–3 ปีต่อ repo เมื่อมี 5 ต้น ต้นละ 1 รูปต่อวัน</li>
<li>รูปเป็นสาธารณะ: ใครรู้พาธก็ดูได้ โทเค็นกันเฉพาะคนแปลกหน้าไม่ให้เขียน ไม่ได้กันไม่ให้ดู</li>
<li>ห้ามใช้ GitHub Pages สำหรับบริการเชิงพาณิชย์</li>
</ul>
<h2>แก้ปัญหา</h2>
<table>
<thead>
<tr>
<th>อาการ</th>
<th>วิธีแก้</th>
</tr>
</thead>
<tbody>
<tr>
<td>ซิงค์แจ้ง 401 หรือ 403</td>
<td>โทเค็นผิด หมดอายุ หรือไม่มีสิทธิ์ Contents ใน repo ที่ถูกต้อง สร้างใหม่หรือแก้โทเค็น</td>
</tr>
<tr>
<td>แจ้ง 422 "Update is not a fast forward"</td>
<td>GitHub เพิ่งมี commit ใหม่ แอปจึงอ่านได้ฉบับเก่า แอปเวอร์ชันใหม่ปิดแคชและลองใหม่อัตโนมัติ ถ้ายังเจอ ให้รอประมาณ 1 นาทีแล้วกดอีกครั้ง</td>
</tr>
<tr>
<td>ซิงค์แจ้ง 404</td>
<td>ชื่อบัญชี repo หรือสาขาในตั้งค่าไม่ถูกต้อง หรือโทเค็นไม่ครอบคลุม repo นั้น</td>
</tr>
<tr>
<td>ซิงค์แจ้ง 409 หรือ repo ว่าง</td>
<td>Repo ยังไม่มี commit สร้าง README แล้วลองใหม่</td>
</tr>
<tr>
<td>รูปที่เพิ่งซิงค์ยังไม่ขึ้นบนเว็บ</td>
<td>รอ 1–2 นาทีให้ Pages บิลด์เสร็จแล้วโหลดหน้าใหม่</td>
</tr>
<tr>
<td>กดบันทึกแล้วแจ้ง "Chưa chọn cây" (ยังไม่ได้เลือกต้นไม้)</td>
<td>เลือกต้นไม้ในช่องต้นไม้ด้านบนแล้วกดบันทึกอีกครั้ง รูปยังอยู่ ถ้ายังไม่มีต้นไม้ ให้เพิ่มในแท็บต้นไม้ แล้วกลับมากดบันทึก</td>
</tr>
<tr>
<td>AI สร้างกลุ่มใหม่ทั้งที่มีชนิดพืชนั้นอยู่แล้ว หรือเลือกต้นผิด</td>
<td>AI ตั้งชื่อชนิดพืชไม่ตรงกับชื่อที่เก็บไว้ ให้เลือกต้นไม้ใหม่ในช่องต้นไม้ก่อนบันทึก หากสร้างต้นผิดพลาด ให้แก้ชื่อชนิดพืชหรือลบในแท็บต้นไม้</td>
</tr>
<tr>
<td>แสดง "Day ?"</td>
<td>ต้นไม้ยังไม่มีวันที่ปลูก ไปที่แท็บต้นไม้ แก้ไข</td>
</tr>
<tr>
<td>ค้นหารูปเก่าด้วยคำสำคัญไม่เจอ</td>
<td>รูปเก่ายังไม่มีแท็กหรือบันทึกย่อ ค้นเจอได้ผ่านบันทึกย่อหรือผลลัพธ์ AI ก็ต่อเมื่อเคยรัน AI</td>
</tr>
<tr>
<td>ไทม์แลปส์รูปเยอะใช้เวลานาน</td>
<td>วิดีโอบันทึกแบบเรียลไทม์ ให้เปิดหน้าจอค้างไว้และอย่าสลับไปแอปอื่น</td>
</tr>
<tr>
<td>AI แจ้งข้อผิดพลาดของโมเดล</td>
<td>เปลี่ยนชื่อโมเดล Gemini ในตั้งค่าเป็นโมเดล Flash ที่ใช้ได้ในปัจจุบัน</td>
</tr>
<tr>
<td>เปลี่ยนโทรศัพท์ โทเค็นหาย</td>
<td>สร้างโทเค็นใหม่แล้ววางอีกครั้ง รูปที่ซิงค์แล้วไม่หาย</td>
</tr>
<tr>
<td>รูปที่ "รอซิงค์" หายไป</td>
<td>ล้างข้อมูลเบราว์เซอร์ก่อนซิงค์ อย่าล้างขณะยังมีรูปรอซิงค์</td>
</tr>
</tbody>
</table>
<h2>ความปลอดภัย</h2>
<ul>
<li>เก็บโทเค็นเป็นความลับ อย่าส่งหรือโพสต์ลงอินเทอร์เน็ต หากสงสัยว่ารั่ว ให้ยกเลิก (revoke) ที่ GitHub Settings, Fine-grained tokens แล้วสร้างใหม่</li>
<li>แพ็กเกจฟรีของ Gemini อนุญาตให้ Google นำข้อมูลไปปรับปรุงผลิตภัณฑ์ หากไม่ต้องการส่งรูป ให้ปิดการวิเคราะห์อัตโนมัติและอย่ากดปุ่ม AI</li>
<li>อย่าใส่ Gemini key ในโค้ดหรือ commit ขึ้น repo หากสงสัยว่ารั่ว ให้ลบ key ใน AI Studio แล้วสร้างใหม่</li>
</ul>
<h2>สำรองข้อมูล</h2>
<ul>
<li>รูปและข้อมูลอยู่ใน repo GitHub ดาวน์โหลดเป็นระยะด้วย Code, Download ZIP ของแต่ละ repo (repo แอปและ repo รูป)</li>
</ul>
<h2>บันทึกการเปลี่ยนแปลงของฉัน</h2>
<ul>
<li>(เขียนวันที่และสิ่งที่ทำ: สร้าง repo เปลี่ยน repo รูป เปลี่ยนโทเค็น...)</li>
<li>03/12/2026: อัปเดต README ตามแอปเวอร์ชันที่มีการค้นหา แท็กลักษณะ AI อัตโนมัติตอนถ่ายภาพ และหลาย repo รูป</li>
<li>03/12/2026: ถ่ายภาพไม่ต้องเลือกต้นไม้ก่อนอีกต่อไป (เลือกหลังถ่ายได้) เมื่อเปิด AI อัตโนมัติ จะเลือกต้นไม้ตามชนิดพืช และถ้าเป็นชนิดใหม่จะสร้างกลุ่มใหม่ให้เอง แก้ไข <code>index.html</code> แล้ว ให้อัปโหลดทับไฟล์ใน repo แอป</li>
</ul>
</section>
<section id="s-zh" lang="zh" hidden>
<h1>植物日记（运行在 GitHub Pages 上的 PWA）</h1>
<p>一个用来拍照、测量高度并每天记录植物生长情况的网页应用。没有独立服务器：界面运行在 GitHub Pages 上，照片和数据直接存放在 GitHub 仓库中。</p>
<blockquote>
<p>目前应用界面是越南语。下表列出应用内标签与中文的对照，下文的按钮和标签名称均使用中文。</p>
</blockquote>
<table>
<thead>
<tr>
<th>应用内标签（越南语）</th>
<th>中文</th>
</tr>
</thead>
<tbody>
<tr>
<td>Cây</td>
<td>植物（标签页）</td>
</tr>
<tr>
<td>Nhật ký</td>
<td>日记（标签页）</td>
</tr>
<tr>
<td>Cài đặt</td>
<td>设置（标签页）</td>
</tr>
<tr>
<td>Đồng bộ</td>
<td>同步</td>
</tr>
<tr>
<td>Lưu</td>
<td>保存</td>
</tr>
<tr>
<td>Lưu sự kiện</td>
<td>保存事件</td>
</tr>
<tr>
<td>Sửa</td>
<td>编辑</td>
</tr>
<tr>
<td>Xóa / Xóa hẳn</td>
<td>删除 / 彻底删除</td>
</tr>
<tr>
<td>Khôi phục</td>
<td>恢复</td>
</tr>
<tr>
<td>Thùng rác</td>
<td>回收站</td>
</tr>
<tr>
<td>Xem thêm</td>
<td>查看更多</td>
</tr>
<tr>
<td>AI phân tích</td>
<td>AI 分析</td>
</tr>
<tr>
<td>Chất lượng ảnh</td>
<td>照片质量</td>
</tr>
<tr>
<td>Repo lưu ảnh</td>
<td>照片仓库</td>
</tr>
<tr>
<td>Kiểm tra dung lượng</td>
<td>检查容量</td>
</tr>
<tr>
<td>Khôi phục ảnh đã xóa</td>
<td>恢复已删除的照片</td>
</tr>
<tr>
<td>Mã nguồn</td>
<td>源代码</td>
</tr>
</tbody>
</table>
<h2>我的信息（使用时填写）</h2>
<table>
<thead>
<tr>
<th>项目</th>
<th>内容</th>
</tr>
</thead>
<tbody>
<tr>
<td>GitHub 账号</td>
<td></td>
</tr>
<tr>
<td>应用仓库（含 <code>index.html</code>）</td>
<td></td>
</tr>
<tr>
<td>应用链接</td>
<td><code>https://&lt;账号&gt;.github.io/&lt;应用仓库&gt;/</code></td>
</tr>
<tr>
<td>当前使用的照片仓库</td>
<td></td>
</tr>
<tr>
<td>旧的照片仓库</td>
<td></td>
</tr>
<tr>
<td>令牌到期日</td>
<td></td>
</tr>
<tr>
<td>访问统计页面</td>
<td>https://mothai3shigo.goatcounter.com （需要登录）</td>
</tr>
<tr>
<td>开始使用日期</td>
<td></td>
</tr>
</tbody>
</table>
<p>请勿把令牌或 API key 写进此文件。</p>
<h2>功能</h2>
<ul>
<li>添加植物：名称、品种、种植日期。同品种的植物会归为一组。</li>
<li>用手机相机拍照（会打开手机自带的相机应用，对焦由手机处理），或从手机里选择已有照片。应用会按设置中的照片质量自动缩小：节省 1280 px，均衡 1600 px（默认），更清晰 2000 px。缩略图 400 px。在“植物”框中选择植物，可以在拍照之前或之后进行：该框默认为空，如果没选就点保存，应用会提醒并保留正在处理的照片（如果保存前刷新或关闭页面，照片会丢失，需要重拍）。</li>
<li>测量高度：在参照物（例如卷尺）上点两个点并输入实际距离，然后点植物的根部和顶端。也可以手动输入厘米数。</li>
<li>显示从种植日期起算的“Day N”。修改种植日期后，所有旧照片会自动跟着更新。</li>
<li>AI（Gemini，可选）：猜测品种和生长阶段，读取尺子上的数字，并建议特征标签。结果仅供参考，保存前由我确认。可以在设置标签页中开启拍照时自动分析。开启自动模式后，AI 还会自己选择植物分组：品种与已有的相同就选中那株植物（同品种有多株时选最近拍过的那株）；新品种则新建一个以品种命名的分组和植物（种植日期设为拍照日期，之后可在植物标签页修改）；识别不出品种则归入“Chưa rõ loài”（品种不明）组。如果 AI 报错，不会自动创建任何东西，请手动选择植物。应用会把已有品种的列表一并发给 AI，让它返回完全一致的名称，避免重复。保存前可以在“植物”框中更改。手动点“AI 分析”按钮只显示结果，不会改变分组。</li>
<li>AI 病虫害诊断（叶片灼伤、发黄、蚜虫、蓟马……）：最多列出 3 种可能、进一步检查的方法和处理方向，优先不使用化学药剂。仅供参考，不给出药品名称或剂量。结果按每张照片保存，可以搜索。</li>
<li>拍照时的特征标签：嫩叶、叶片萎蔫、发黄、现蕾、开花、结果、病虫害，也可以自己输入标签。用于日后搜索。</li>
<li>在日记标签页搜索：可按关键词（备注、标签、品种、AI 结果、事件；无需输入越南语声调符号）和日期范围，在所有植物或单株植物中搜索。搜索框下方有常用标签（附次数），只记得大概时点一下就能快速搜索。</li>
<li>按日期记录施肥、喷药事件（可应用于同品种的所有植物）。只有点击保存事件才会记录。</li>
<li>同一株植物同一天的记录（照片、施肥、喷药）位于同一侧，照片排在事件之前。</li>
<li>日记：每株植物一条之字形时间线（照片在轴的一侧，日期、Day、高度和备注在另一侧），按品种（树干）再按植物（树枝）分组。带有高度曲线图，并标出施肥和喷药的位置。</li>
<li>全屏照片查看器，支持缩放和拖动。</li>
<li>照片很多时也流畅：图片懒加载，只构建当前展开的植物，每株植物显示最近 30 条记录（点“查看更多”加载更多）。</li>
<li>生成延时摄影视频，每一帧左上角带有 Day N 标签。</li>
<li>软删除：点删除只会把照片或植物移入<strong>回收站</strong>（设置标签页），文件仍留在仓库里。在回收站中点恢复即可找回，或点彻底删除把文件从仓库中删去（Pages 站点会变轻，但仓库体积不会减少，因为文件仍在提交历史中）。编辑植物的功能与以前相同。</li>
<li>恢复被彻底删除或从日记中丢失的照片：设置标签页，恢复已删除的照片，搜索。应用会扫描提交历史（已被删除的图片文件，每个仓库最多约最近 40 次提交），以及仍在仓库里但不在 <code>data.json</code> 中的图片文件。如果找不到旧版 <code>data.json</code>，根据文件名重建的照片可能会丢失高度、备注和标签。</li>
<li>设置标签页有源代码面板：GitHub 链接、下载 ZIP、复制 clone 命令，以及其他存放照片的仓库链接（方便想 clone 的访客）。</li>
<li>多个照片仓库：仓库满了就换到新仓库，旧照片仍然可以显示。</li>
</ul>
<p>尚未实现：二维码作为参照物、用 Pl@ntNet 识别品种、拍摄角度校正、为旧照片批量添加 AI 标签、用在浏览器中运行的 CLIP 模型进行离线识别。</p>
<h2>应用仓库中的文件</h2>
<table>
<thead>
<tr>
<th>文件</th>
<th>作用</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>index.html</code></td>
<td>整个应用（界面和代码）</td>
</tr>
<tr>
<td><code>manifest.webmanifest</code></td>
<td>用于把应用安装到主屏幕</td>
</tr>
<tr>
<td><code>sw.js</code></td>
<td>Service worker，帮助断网时重新打开</td>
</tr>
<tr>
<td><code>data.json</code></td>
<td>植物和日记记录列表。由应用自己写入，不要手动修改</td>
</tr>
<tr>
<td><code>icon-192.png</code>、<code>icon-512.png</code></td>
<td>应用图标</td>
</tr>
</tbody>
</table>
<p>照片仓库创建时只需要一个 README。<code>photos/</code> 文件夹由应用自动创建。</p>
<h2>工作原理</h2>
<pre><code>手机（应用）  --令牌--&gt;  GitHub API
   |                        |
   | 临时保存待同步的照片    +--&gt; 应用仓库:  data.json
   | (IndexedDB)            +--&gt; 照片仓库:  photos/&lt;植物&gt;/&lt;年-月&gt;/&lt;id&gt;.jpg
   |                                        photos/.../&lt;id&gt;_t.jpg（缩略图）
   |
   +--&gt; 打开公开查看页面（GitHub Pages）-&gt; 读取 data.json 和照片
</code></pre>
<ul>
<li>拍照并保存：照片先留在手机上（标记为“待同步”）。点<strong>同步</strong>，会把所有内容用一次提交推送到 GitHub。</li>
<li>写入 GitHub 需要令牌。公开查看照片不需要登录。</li>
<li>每条照片记录有 <code>rp</code> 字段，写明存放照片的仓库名。没有 <code>rp</code> 的旧照片，应用认为它们与应用在同一个仓库。</li>
<li><code>data.json</code> 结构：<code>plants</code>（id、n 名称、s 品种、d 种植日期、u 最后修改时间）和 <code>entries</code>（照片：id、plantId、ts、h 高度、note、tg 标签、ai AI 结果、dx 病虫害诊断、img、th、rp；事件：增加 <code>ev</code>）。</li>
</ul>
<h2>从零开始安装</h2>
<ol>
<li>创建应用仓库（Public，勾选 Add a README）。</li>
<li>把 6 个文件上传到仓库。Settings，Pages，Deploy from a branch，分支 <code>main</code>，目录 <code>/ (root)</code>。</li>
<li>创建 fine-grained token：只选需要的仓库，权限 <strong>Contents = Read and write</strong>，并设置有效期。</li>
<li>在手机上打开应用链接，进入<strong>设置</strong>标签页：检查账号、仓库名和分支。粘贴令牌，保存。</li>
<li>（可选）粘贴从 Google AI Studio 获取的 Gemini API key。如果想使用免费额度，请不要开启 billing。如果希望拍照时 AI 立即运行，请勾选自动分析。</li>
<li>添加到主屏幕：Android 用 Chrome（安装应用），iPhone 用 Safari（分享，添加到主屏幕）。</li>
</ol>
<p>令牌和 API key 保存在每部手机的浏览器中，每台设备输入一次。</p>
<h2>照片仓库快满时（换到新仓库）</h2>
<ol>
<li>创建新仓库（Public，勾选 Add a README）。不要把 <code>index.html</code> 上传进去。</li>
<li>为新仓库开启 Pages（<code>main</code>，<code>/ (root)</code>）。</li>
<li>在 GitHub 上修改令牌：在 Repository access 中加入新仓库，保持 Contents = Read and write。</li>
<li>在应用中进入设置，在<strong>照片仓库</strong>框中填入新仓库名，保存。</li>
<li>照常拍照和同步。旧照片仍然可以显示。</li>
<li>所有存放过照片的仓库都要保持 Pages 开启，不要删除旧仓库。</li>
</ol>
<p>设置中的<strong>检查容量</strong>按钮会显示照片仓库已用多少 MB。超过约 800 MB 时应用会提醒。</p>
<h2>访问统计（GoatCounter）</h2>
<ul>
<li>GoatCounter 脚本位于 <code>index.html</code> 末尾，紧挨 <code>&lt;/body&gt;</code> 之前。该服务对非商业用途免费，统计访问量和国家，不使用 cookie，也不显示 IP。</li>
<li>在我的统计页面查看数据（见本文件开头的信息表）。</li>
<li>不统计自己的访问：打开应用链接并在末尾加上 <code>#toggle-goatcounter</code>，每个浏览器或手机都要单独做一次。</li>
<li>广告拦截器可能拦截该脚本，所以数据往往低于实际情况。</li>
</ul>
<h2>需要记住的限制</h2>
<ul>
<li>GitHub Pages 站点最大 1 GB，带宽软限制为每月 100 GB，构建软限制约为每小时 10 次。因此应用会把一整天的内容合并成一次提交。</li>
<li>仓库应保持在 1 GB 以下（5 GB 以下是强烈建议的上限）。已删除的照片仍保留在 git 历史中，所以体积不会减少。</li>
<li>照片约 150–300 KB 时，按 5 株植物、每株每天一张计算，每个仓库大约可用 2–3 年。</li>
<li>照片是公开的：知道路径的人都能查看。令牌只能阻止陌生人写入，不能阻止查看。</li>
<li>GitHub Pages 不得用于商业服务。</li>
</ul>
<h2>故障排除</h2>
<table>
<thead>
<tr>
<th>现象</th>
<th>处理方法</th>
</tr>
</thead>
<tbody>
<tr>
<td>同步报 401 或 403</td>
<td>令牌错误、已过期，或在对应仓库上没有 Contents 权限。重新创建或修改令牌</td>
</tr>
<tr>
<td>报 422 "Update is not a fast forward"</td>
<td>GitHub 刚有了新提交，应用读到了旧版本。新版应用已关闭缓存并会自动重试。如果仍然出现，等约 1 分钟再点一次</td>
</tr>
<tr>
<td>同步报 404</td>
<td>设置里的账号、仓库或分支名称有误，或令牌不包含该仓库</td>
</tr>
<tr>
<td>同步报 409 或仓库为空</td>
<td>仓库还没有任何提交。创建一个 README 后再试</td>
</tr>
<tr>
<td>刚同步的照片在网上还没显示</td>
<td>等 1–2 分钟让 Pages 构建完成，然后刷新</td>
</tr>
<tr>
<td>点保存时提示“Chưa chọn cây”（未选择植物）</td>
<td>在上方的“植物”框中选择植物，再点一次保存，照片仍在。如果还没有植物，先在植物标签页添加，再回来保存</td>
</tr>
<tr>
<td>品种已存在但 AI 仍新建了分组，或选错了植物</td>
<td>AI 给出的品种名与已保存的名称不一致。保存前在“植物”框中重新选择。如果误建了植物，可在植物标签页修改品种名或删除</td>
</tr>
<tr>
<td>显示“Day ?”</td>
<td>该植物没有种植日期。进入植物标签页，编辑</td>
</tr>
<tr>
<td>用关键词搜不到旧照片</td>
<td>旧照片没有标签或备注。只有运行过 AI 的才能通过备注或 AI 结果找到</td>
</tr>
<tr>
<td>照片很多时延时摄影耗时很长</td>
<td>视频是实时录制的。请保持屏幕常亮，不要切换到其他应用</td>
</tr>
<tr>
<td>AI 报模型错误</td>
<td>把设置中的 Gemini 模型名改成当前可用的 Flash 模型</td>
</tr>
<tr>
<td>换了手机，令牌丢了</td>
<td>创建新令牌并重新粘贴。已同步的照片不会丢失</td>
</tr>
<tr>
<td>“待同步”的照片消失了</td>
<td>同步前清除了浏览器数据。还有照片待同步时请不要清除</td>
</tr>
</tbody>
</table>
<h2>安全</h2>
<ul>
<li>令牌要保密，不要发送或发布到网上。怀疑泄露时，在 GitHub Settings，Fine-grained tokens 中撤销（revoke），然后创建新的。</li>
<li>Gemini 免费版允许 Google 使用数据来改进其产品。如果不想发送照片，请关闭自动分析，也不要点 AI 按钮。</li>
<li>不要把 Gemini key 放进代码或提交到仓库。怀疑泄露时，在 AI Studio 删除该 key 并创建新的。</li>
</ul>
<h2>备份</h2>
<ul>
<li>照片和数据都在 GitHub 仓库中。请定期通过 Code，Download ZIP 下载每个仓库（应用仓库和照片仓库）。</li>
</ul>
<h2>我的修改记录</h2>
<ul>
<li>（写下日期和所做的事：创建仓库、更换照片仓库、更换令牌……）</li>
<li>03/12/2026：根据带有搜索、特征标签、拍照时自动 AI、多个照片仓库的应用版本更新 README。</li>
<li>03/12/2026：拍照不再要求先选择植物（拍完再选也可以）。开启自动 AI 后，会按品种选择植物，新品种会自动新建分组。已修改 <code>index.html</code>，请上传覆盖应用仓库中的文件。</li>
</ul>
</section>
</main>
<script>
(function(){
var L=['vi','en','th','zh'],bs=document.querySelectorAll('nav button');
function show(c){
  if(L.indexOf(c)<0)c='vi';
  L.forEach(function(l){document.getElementById('s-'+l).hidden=(l!==c)});
  bs.forEach(function(b){b.classList.toggle('on',b.dataset.l===c)});
  document.documentElement.lang=c;
  try{localStorage.setItem('nkc_lang',c)}catch(e){}
  if(location.hash.slice(1)!==c)history.replaceState(null,'','#'+c);
  window.scrollTo(0,0);
}
bs.forEach(function(b){b.onclick=function(){show(b.dataset.l)}});
var s='';try{s=localStorage.getItem('nkc_lang')||''}catch(e){}
show(location.hash.slice(1)||s||'vi');
})();
</script>
</body>
</html>

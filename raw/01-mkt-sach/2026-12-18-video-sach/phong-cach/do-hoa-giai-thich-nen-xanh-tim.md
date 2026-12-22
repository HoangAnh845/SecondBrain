# Phong cách do-hoa-giai-thich-nen-xanh-tim – Đồ họa giải thích nền xanh tím, nhân vật + bong bóng thoại
Mã cũ: cat-ghep-010 (tên cũ, còn dùng trong các bản TLH đã dựng).

- Mô tả 1 dòng: Một màn hình đồ họa liền mạch nền xanh tím có ô màu trôi; tiêu đề vàng đổi theo phần, khung clip bo góc ở giữa, thanh bước 1–2–3 sáng dần, phụ đề trong bong bóng thoại cạnh nhân vật hoạt hình, kết bằng thẻ tổng kết "Chụp màn hình nhé".
- Video mẫu: `kho-phong-cach\do-hoa-giai-thich-nen-xanh-tim.mp4` (123s, 576x1024, kênh hướng dẫn Rubik "Giải nhanh cùng KiKi"). Ảnh mẫu: `phong-cach\do-hoa-giai-thich-nen-xanh-tim.png`. Bản nháp áp dụng TLH: `thuc-thi\TLH_14\phong-cach-010-mau.png`, script vẽ `hook\_cong-cu\ve-mau-cat-ghep-010.py`.
- Duyệt: 14/12/2026 (TLH_14).

## Bố cục 9:16 (toạ độ trên khung 1080x1920)
| Vùng | Mẫu | Áp dụng TLH |
|---|---|---|
| Nền | xanh tím (40,52,150) → (28,36,110) từ trên xuống, ô vuông màu mờ bo góc trôi chậm, vòng cung tím đáy (y>1560) | giữ nguyên |
| Góc trên trái (y≈150) | nhãn cam "⚡ NÂNG CAO" | "⚡ LỚP 10" (hoặc nhóm đối tượng) |
| Dòng series (y≈250) | viên thuốc viền trắng mờ "⚡ GIẢI NHANH cùng KiKi · Tập 3" | "⚡ GÓC ÔN THI CÙNG CON · <chủ đề>" |
| Tiêu đề (y≈370) | hộp vàng chữ đậm xanh tím + emoji, đổi theo từng phần | tên phần: "Hành trang lớp 10 🎒", "1. Góc học tập"… |
| Dòng phụ (y≈480) | hộp xanh tối viền cam, chữ vàng/trắng | ý phụ của phần |
| Giữa (y 570–1210) | khối Rubik chuyển động + 2 thẻ trắng nhỏ hai bên (trạng thái) | **clip** (sản phẩm/kho cảnh) trong khung bo góc 36px viền trắng 8px, đổ bóng; thẻ trắng ghi ý ngắn + emoji |
| Thanh bước (y≈1250–1370) | các ô ký hiệu, ô đang làm tô cam viền trắng | 3 ô "1 Góc học tập / 2 Tự học / 3 Sổ tay": ô đang nói cam, ô xong thêm ✅ |
| Dưới (y 1450–1800) | nhân vật trái (~360px) + bong bóng thoại trắng bo 40px có đuôi, chữ đậm xanh tím, cụm nhấn cam | nhân vật thầy giáo `thuc-thi\TLH_6\5.webp`; bong bóng = phụ đề |
| Kết | thẻ trắng lớn "Chụp màn hình nhé 📸" tóm tắt mọi ý; nhãn hồng "Tập sau: …" | thẻ tổng kết 3 ý; nhãn hồng ưu đãi/kêu gọi |

## Chữ
- Mẫu: font tròn đậm (kiểu Baloo). Máy chưa có → tạm Roboto Black/Bold (`thuc-thi\TLH_6\static`). Roboto thiếu ⚡ ✓ → dùng ảnh emoji.
- Phụ đề trong bong bóng 2–3 dòng, cỡ ~48, đổi theo câu; cụm từ khóa tô cam (245,120,30).

## Nhịp & chuyển động
- Không cắt cảnh toàn màn hình: nền và khung cố định; chỉ nội dung trong khung đổi (cắt/chuyển mềm), tiêu đề – dòng phụ – thẻ nảy vào theo câu.
- Đổi phần: tiêu đề vàng nảy mới + tiếng "pop"; ô bước sáng cam; xong phần thì ✅.
- Điểm "Ta-da": pháo giấy nhỏ quanh khung.
- Cảnh trong khung ≥ 2.5s, TB 4–5s (theo quy tắc nhịp chậm).

## Cấu trúc nội dung (mẫu)
Hook nêu kết quả (0–4s) → nhắc kiến thức trước (nhãn "Khoan đã!") → phân loại → từng trường hợp + công thức → mẹo nhớ → tổng kết "Chụp màn hình nhé" → hẹn tập sau. Hợp với lời đọc dạng **liệt kê / Top N / các bước**.

## Âm thanh
- Giọng nữ kể chậm, thân thiện (mẫu ~3.5 chữ/giây). Nhạc nền nhẹ vui, nhỏ dưới giọng; tiếng pop khi phần tử nảy, "ta-da" ở điểm hoàn thành.

## Dựng tự động (dung.py + kk.py)
- Mẫu chạy thật: `thuc-thi\TLH_14\ke-hoach.json`, sinh bởi `thuc-thi\TLH_14\_tmp\plan15.py`.
- Khóa `explainer` = {fonts {black, bold}, box [x0,y0,x1,y1] khung clip, gfx [[st, en, kind, {params}, anim?, sfx?]], bubbles [[giây, chữ có *cụm cam*]]}. Cảnh `"file": null` = chỉ nền (hook, thẻ tổng kết).
- gfx kind: corner, series, title {text, em, size}, sub {text}, frame, chip {text, em, cx, cy, color trang|cam|do|xanh}, steps {labels, on, done}, summary {head, rows [[em, đậm, phụ]], foot}, row_check {i}, pink {text, em, cy}, podium, qmark, confetti, image {file, h, x, y}. anim thêm `up` (trồi lên).
- Bố cục đã duyệt ở TLH_14: thẻ nhỏ đặt trên mép dưới khung (y 1150 / 1070 / 990, x 330 / 750 / 540); nhãn ưu đãi hồng thay dòng phụ ở y≈482 để không đè chữ in sẵn trong clip cta.
- Khung 3:4 (1080x1440, TLH_14 bản sửa 1): corner y55, series y128, tiêu đề y225, dòng phụ y320, khung clip [220,365,860,875], thẻ nhỏ y830/755/680, thanh bước y950, nhân vật h300 ở (60,1110), bong bóng rect [340,1110,1010,1330] cỡ 44; thẻ tổng kết top 290, rh 140 (ẩn thanh bước lúc này). Bật bằng H34 trong plan15.py.

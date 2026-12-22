# Hook: mo-hop-qua – Mở hộp quà
Ảnh mẫu: `mo-hop-qua.png` · Đề xuất lần đầu cho TLH_12 · Trạng thái ⏳

**Ý tưởng:** cảnh thật mở hộp sản phẩm (gỡ xốp, lộ bìa sổ), làm tối 0.35. Hộp đỏ "MỘT KHOẢN ĐẦU TƯ NHỎ" nảy trước, hộp vàng "1 CÔNG CỤ HỌC TẬP" + 🎁 nảy khi bìa sổ lộ ra, dải đen "LỚP 10 – LỚP 12" ở giữa khung khi đọc tới lớp.

**Hợp với câu mở đầu:** "khoản đầu tư nhỏ", "món quà cho con", "công cụ học tập", giới thiệu sản phẩm ngay từ đầu.

**Diễn biến (bám lời):** 0.1s hộp đỏ (pop) → đọc "công cụ": hộp vàng + 🎁 (pop + ding nhẹ), cảnh gỡ xốp → đọc "lớp 10": dải "LỚP 10" → đọc "lớp 12": thêm "– LỚP 12".

**Cảnh nền:** lib:mo-hop (5–9s đoạn gỡ xốp lộ bìa; 0–4 hộp còn bọc).

**Kỹ thuật:** làm được bằng `tags` red/orange + `stickers` 🎁 có sẵn; lần đầu dùng ghi khóa json vào đây và đổi ✅.

- Biến thể 2 (TLH_14, phong cách do-hoa-giai-thich-nen-xanh-tim): `mo-hop-qua-2.png` – khung clip mở hộp sổ, dấu "?" vàng lớn che bìa, hai thẻ "Món 1 📏 / Món 2 📚" hai bên; hợp "Top 3 hành trang", lộ món thứ 3 sau.

- Biến thể 2 (TLH_21 – Noel): `mo-hop-qua-2.png` – nền học khuya tối, hộp quà đỏ nơ xanh, nắp bật lên với tia sáng vàng + ✨, băng Noel "NOEL NÀY…" và hộp vàng "MÓN QUÀ NÀO THỰC SỰ CÓ ÍCH?", tuyết rơi.

**Khóa json đã chạy (TLH_21 – Noel, `thuc-thi\TLH_21\_tmp\plan23.py`):** lớp PNG vẽ bằng `_cong-cu\ve-lop-mo-hop-qua.py <thư mục> "<băng đỏ>" "<hộp vàng>" [số khung tuyết]` (in `vitri.json`), đưa vào `images` (viền null):
- Nền: kho hoc-dem_hs-hoc-khuya-den-ban 0.5–5.92, `dim` 0.2.
- Hộp rung 0.15→1.94: luân phiên `gift_s0/s1/s0/s2` mỗi 0.1s (khung đầu pop + whoosh); ở "món quà" (1.94) nắp bật 9 khung `gift_o0..8` 30fps (+ ding), `rays` fade cùng lúc; `spark` ✨ pop 2.10.
- `red` băng Noel "NOEL NÀY…" pop + impact_s 0.3; `yellow` "MÓN QUÀ NÀO THỰC SỰ CÓ ÍCH?" pop + impact ở "thực sự có ích" (2.60). Sticker 🎄 (900,560) bob.
- Tuyết: `snow_000..` 15 khung/giây, mỗi khung 1 ảnh 1080x1920 "static" (dùng lại cho đoạn lộ quà và cảnh ưu đãi).
- Bản không Noel: bỏ tuyết/🎄, băng đỏ thường, chữ theo câu mở đầu ("khoản đầu tư nhỏ", "món quà học tập").

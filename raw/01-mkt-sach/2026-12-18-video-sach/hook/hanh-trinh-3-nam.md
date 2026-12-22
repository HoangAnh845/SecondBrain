# Hook: hanh-trinh-3-nam – Hành trình 3 năm
Ảnh mẫu: `hanh-trinh-3-nam.png` (khung thật từ TLH_10-final.mp4 giây 4.8) · Đã dùng: thuc-thi\TLH_10 (0–6s)

**Ý tưởng:** tiêu đề vàng "HÀNH TRÌNH 3 NĂM THPT"; đường kẻ trắng ngang có 3 mốc LỚP 10 (xanh lá) – LỚP 11 (vàng) – LỚP 12 (đỏ) nảy lên đúng lúc giọng đọc từng lớp; ảnh bìa sổ viền vàng trượt từ mốc này sang mốc kế; cuối câu hiện "1 cuốn sổ đi cùng con". Gợi cảm giác 1 cuốn dùng lâu dài.

**Hợp với câu mở đầu:** nhắc lớp 10, 11, 12 / 3 năm THPT / dùng lâu dài.

**Diễn biến (bám lời đọc):** 0.1s tiêu đề (pop) → 0.2s đường kẻ hiện → đọc "10": chấm xanh + bìa sổ nảy → đọc "11": chấm vàng, bìa trượt sang (whoosh) → đọc "12": chấm đỏ, bìa trượt sang → đọc "3 năm": dòng trắng "1 cuốn sổ đi cùng con" (y 1000).

**Cảnh nền:** kho:on-thi_chong-de-cao-ngat_dou_01 (src 0–6, lia lên chồng đề) `dim` 0.5, zoom chậm. Ảnh bìa: cắt từ lib:bia-can-zoom-ra giây 4.0, vùng (20,600)–(1060,1500) → `cover_thumb.png`.

**Khóa ke-hoach.json (dung.py dựng tự động):**
```json
"journey": {"start": 0.0, "end": 6.0, "y": 760, "x1": 150, "x2": 930,
  "stops": [[1.5, "LỚP 10", [40,190,90], 190], [2.28, "LỚP 11", [255,205,0], 540], [2.94, "LỚP 12", [225,35,45], 890]],
  "titles": [[0.1, "HÀNH TRÌNH 3 NĂM THPT", 300, 80, [255,205,0]], [4.3, "1 cuốn sổ đi cùng con", 1000, 66, [255,255,255]]],
  "image": {"file": "_tmp/hook/cover_thumb.png", "w": 300, "h": 260, "dy": 195}}
```
`stops`: [giây hiện, nhãn, màu, x]; ảnh trượt theo giây của từng mốc. Đổi được thành 2–4 mốc (ví dụ "HỌC KỲ 1 – HỌC KỲ 2", "ÔN – THI").

**Biến thể 2 (đề xuất TLH_12):** ảnh `hanh-trinh-3-nam-2.png` – nền kho:di-hoc_hs-deo-balo-den-truong (học sinh đi tới trường), tiêu đề "1 CÔNG CỤ HỌC TẬP", dòng "đi cùng con suốt 3 năm". Hợp câu mở đầu "công cụ học tập cho con từ lớp 10 đến lớp 12".

- Biến thể 3 (TLH_14, phong cách do-hoa-giai-thich-nen-xanh-tim): `hanh-trinh-3-nam-3.png` – đường Lớp 9 → **LỚP 10** (chấm vàng lớn) → Lớp 11–12 vẽ trên khung clip học sinh đeo ba lô, ba lô nảy ở mốc lớp 10; hợp câu "mới lên lớp 10 … cột mốc quan trọng".

- Biến thể 4 (TLH_16): `hanh-trinh-3-nam-4.png` – hộp đỏ CON ĐANG LỚP 12, mốc 10 · 11 xám, mốc 12 đỏ "ĐANG Ở ĐÂY", cờ 🏁, hộp vàng SẮP THI TỐT NGHIỆP.

- Biến thể 5 (TLH_22): `hanh-trinh-3-nam-5.png` – 3 mốc thời gian thay cho 3 lớp: 📝 THI HỌC KỲ I → 🧧 TẾT → 📚 TỔNG ÔN, hộp đỏ "TỪ GIỜ ĐẾN KỲ THI…" + vàng "CON ĐÃ SẴN SÀNG CHƯA?", nền học khuya.

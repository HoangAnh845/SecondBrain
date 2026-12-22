# Kiểu hook: Mưa chủ đề
- Ảnh mẫu: `mua-chu-de.png` · Đề xuất lần đầu cho TLH_17 · Trạng thái ⏳ cần dựng thêm lần đầu dùng
- Hợp với câu mở đầu dạng: liệt kê nhiều chủ đề/chương ('lượng giác, mũ, logarit…'), kiến thức dồn dập
- Câu mẫu: "Lớp 11 có phải là năm con bắt đầu thấy Toán, Lý, Hóa thực sự nặng? Lượng giác, mũ, logarit, đạo hàm, hình không gian, rồi đến sóng, điện và hóa hữu cơ…" (0–11s)

**Diễn biến bám lời:**
- 0.0: hộp đỏ 'LỚP 11 NẶNG THẬT?' nảy (cảnh nền bảng công thức, tối 0.5).
- Mỗi chủ đề rơi từ trên xuống (drop) đúng giây được đọc, chồng dần thành đống ở nửa dưới, nghiêng ±6°, màu theo môn (Toán xanh dương, Lý xanh lá, Hóa cam).
- Chủ đề cuối chạm đống: tiếng impact_s.

**Kỹ thuật:** vẽ lớp PNG trong suốt (mẫu tách lớp `_cong-cu\ve-lop-bien-chi-duong.py` – in vitri.json) rồi đưa vào `images` (viền null) + `tags`/`stickers`; chỉ dùng chủ đề/từ có trong lời đọc.

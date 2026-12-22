# Kiểu hook: Biển chỉ đường
- Ảnh mẫu: `bien-chi-duong.png` · Đề xuất lần đầu cho TLH_16 · Trạng thái ✅ dựng tự động (đã dùng TLH_16; ảnh mẫu là khung thật 5.6s)
- Hợp với câu mở đầu dạng: "không biết bắt đầu từ đâu", nhiều môn/nhiều hướng, bối rối chọn lối
- Câu mẫu: "Con đang lớp 12, càng gần kỳ thi tốt nghiệp càng thấy Toán, Lý, Hóa rộng đến mức không biết bắt đầu ôn từ đâu" (0–5.9s)

**Diễn biến bám lời:**
- 0.0: cột biển trồi lên (up), cảnh lớp ôn thi tối 0.45.
- Theo lời "Toán" (2.76) / "Lý" (3.52) / "Hóa" (4.00): từng mũi tên TOÁN · VẬT LÝ · HÓA HỌC trượt ra hai phía (whoosh).
- "bắt đầu ôn từ đâu" (4.90): hộp vàng BẮT ĐẦU ÔN TỪ ĐÂU? 🤔 nảy (impact_s).

**Kỹ thuật:** vẽ lớp PNG trong suốt bằng Pillow (mẫu `_cong-cu\ve-hook-TLH_16.py`, cách tách lớp như `_cong-cu\ve-lop-thanh-tim-kiem.py`) rồi đưa vào `images` (viền null) + `tags`/`stickers` của ke-hoach.json; không tự đặt số (số ngày, số chương).

**Khóa json đã chạy (TLH_16, `thuc-thi\TLH_16\_tmp\plan17.py`):** lớp PNG vẽ bằng `_cong-cu\ve-lop-bien-chi-duong.py <thư mục> "<tiêu đề>" "<mũi tên 1>|<2>|<3>"`, script in ra `vitri.json` ({tên: [file, cx, cy, w, h]}) để đưa vào `images` (viền null):
- `pole` anim `up` + whoosh (0.2s); `arrow0..2` anim `slide` + whoosh đúng giây đọc tên từng môn; `title` (hộp vàng) anim `pop` + impact_s ở "bắt đầu", kèm sticker 🤔 pulse (930, 250).
- Trước khi hiện tiêu đề: tag đỏ "LỚP 12 · SẮP THI TỐT NGHIỆP" ở cy 260. Cảnh nền dim 0.55; cảnh lớp ôn thi phóng 1.43 giữ phần dưới để giấu băng rôn.

- Biến thể 2 (TLH_19): `bien-chi-duong-2.png` – hộp đỏ nghiêng "CÒN 14 NGÀY" + hộp vàng "ÔN TỪ ĐÂU?" 🤔 trên 3 biển TOÁN / VẬT LÝ / HÓA HỌC.

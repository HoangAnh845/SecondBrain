# Kiểu hook: Lịch đếm ngược kỳ thi
- Ảnh mẫu: `lich-dem-nguoc-ky-thi.png` · Đề xuất lần đầu cho TLH_16 · Trạng thái ⏳ cần dựng thêm lần đầu dùng
- Hợp với câu mở đầu dạng: "càng gần kỳ thi", lớp 12, mùa thi tới gần (không ghi số ngày)
- Câu mẫu: "Con đang lớp 12, càng gần kỳ thi tốt nghiệp càng thấy Toán, Lý, Hóa rộng đến mức không biết bắt đầu ôn từ đâu" (0–5.9s)

**Diễn biến bám lời:**
- 0.6 "lớp 12": tờ lịch đỏ LỚP 12 rơi xuống (drop), ⏰ rung (pulse).
- 1.74 "kỳ thi tốt nghiệp": chữ KỲ THI / TỐT NGHIỆP nảy, dòng "đang tới gần…".
- 2.76–4.00: chip TOÁN · LÝ · HÓA nảy theo từng môn; 4.16 "rộng": hộp đỏ RỘNG QUÁ! đập vào (impact).

**Kỹ thuật:** vẽ lớp PNG trong suốt bằng Pillow (mẫu `_cong-cu\ve-hook-TLH_16.py`, cách tách lớp như `_cong-cu\ve-lop-thanh-tim-kiem.py`) rồi đưa vào `images` (viền null) + `tags`/`stickers` của ke-hoach.json; không tự đặt số (số ngày, số chương).

- Biến thể 2 (TLH_19): `lich-dem-nguoc-ky-thi-2.png` – lời đọc có số ngày ("Chỉ còn 14 ngày") → tờ lịch đỏ "ĐẾN KỲ THI / 14 / NGÀY", hộp đỏ CHỈ CÒN nghiêng, hộp vàng ÔN TỪ ĐÂU?.

- Biến thể 3 (TLH_22): `lich-dem-nguoc-ky-thi-3.png` – không có số ngày: tờ lịch đỏ "SẮP TỚI / THI HỌC KỲ I / Tết · Tổng ôn" + hộp vàng "NĂM HỌC SẮP KHÉP LẠI", nền học sinh gục đầu.

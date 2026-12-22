# Kiểu hook: Đèn pin soi tìm
- Ảnh mẫu: `den-pin-soi-tim.png` · Đề xuất lần đầu cho TLH_18 · Trạng thái ✅ dựng tự động (đã dùng TLH_18; ảnh mẫu là khung thật 6.5s)
- Hợp với câu mở đầu dạng: 'tìm đúng kiến thức/công thức', tìm trong đống vở/tài liệu
- Câu mẫu: "Thầy cô có thể hướng dẫn học sinh từng bài, nhưng sau giờ học, khi cần xem lại công thức Toán, Lý, Hóa, các em có tìm được đúng kiến thức mình cần không?" (0–7.1s)

**Diễn biến bám lời:**
- 0.0: cảnh lật vở tối đen, vòng sáng đèn pin 🔦 lia qua trang vở (vòng sáng di chuyển trái → phải).
- 3.72 'công thức': hộp vàng CÔNG THỨC NÀO ĐÂY? nảy.
- 5.94 'tìm được đúng': vòng sáng dừng giữa trang, hộp đỏ TÌM ĐÚNG KIẾN THỨC? đập vào (impact).

**Kỹ thuật:** vẽ lớp PNG trong suốt (mẫu tách lớp `_cong-cu\ve-lop-dong-ho-do-do-nang.py` – in vitri.json) rồi đưa vào `images` (viền null) + `tags`/`stickers`.

**Khóa json đã chạy (TLH_18, `thuc-thi\TLH_18\_tmp\plan19.py`):** lớp PNG vẽ bằng `_cong-cu\ve-lop-den-pin-soi-tim.py <thư mục> <N khung> "<hộp vàng>" "<hộp đỏ>"` (in `vitri.json`: `spot` = [mẫu tên, N], `yellow`, `red`), đưa vào `images` (viền null):
- Cảnh 1 (0–3.04, cô giáo giảng) chưa có đèn, dim 0.35. Cảnh 2 lật vở (3.04–7.82) **không dim** – lớp màn tối đã che.
- 30 khung `spotNN.png` 1080x1920 (540, 960) nối tiếp 3.04 → 5.94, khung đầu anim `fade` + whoosh, còn lại `static`; khung cuối giữ tới hết hook. Vòng sáng đi trái → phải → dừng giữa.
- Dung.py vẽ phụ đề TRƯỚC ảnh → lớp màn tối chỉ tối nhẹ (alpha 110) ở dải dưới y 1320 để phụ đề cy 1400 vẫn đọc rõ.
- `yellow` pop ở "công thức" (3.72), `red` pop + impact ở "tìm được đúng" (5.94).

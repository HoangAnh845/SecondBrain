# Kiểu hook: Đồng hồ cát
- Ảnh mẫu: `dong-ho-cat.png` · Đề xuất lần đầu cho TLH_19 · Trạng thái ✅ dựng tự động (đã dùng TLH_19; ảnh mẫu là khung thật 5.0s)
- Hợp với câu mở đầu dạng: thời gian còn lại ngắn trước kỳ thi ('chỉ còn N ngày', 'sát ngày thi')
- Câu mẫu: "Chỉ còn 14 ngày nữa là đến kỳ thi, lịch thi đã ở trước mắt mà con vẫn chưa biết nên ôn tập từ đâu." (0–5.4s)

**Diễn biến bám lời:**
- 0.0: đồng hồ cát hiện giữa khung (pop), cảnh học khuya tối 0.2; cát chảy liên tục (chuỗi khung static: cát trên vơi, cát dưới đầy).
- 0.46 'Chỉ còn 14 ngày': hộp đỏ CHỈ CÒN 14 NGÀY nảy trên đầu (impact_s).
- 4.34 'chưa biết nên ôn': hộp vàng CHƯA BIẾT ÔN TỪ ĐÂU nảy + 😰 lắc.

**Kỹ thuật:** vẽ lớp PNG trong suốt (mẫu tách lớp `_cong-cu\ve-lop-dong-ho-do-do-nang.py`, chuỗi khung `static` như `ve-lop-den-pin-soi-tim.py`) rồi đưa vào `images` (viền null) + `tags`/`stickers`. Chỉ dùng số có trong lời đọc.

**Khóa json đã chạy (TLH_19, `thuc-thi\TLH_19\_tmp\plan21.py`):** lớp PNG vẽ bằng `_cong-cu\ve-lop-dong-ho-cat.py <thư mục> <N khung cát> "<hộp đỏ>" "<hộp vàng>"` (in `vitri.json`: `glass`, `sand` = [mẫu tên, cx, cy, w, h, N], `red`, `yellow`), đưa vào `images` (viền null):
- `glass` pop 0.1 + whoosh; 36 khung `sandNN.png` (cùng khung cắt với kính) chia đều 0.1 → hết hook, khung đầu `fade`, còn lại `static` – cát trên vơi, cát dưới đầy, dòng cát chạy.
- `red` "CHỈ CÒN 14 NGÀY" pop + impact_s ở "14 ngày" (0.46); `yellow` pop + impact ở "chưa biết" (4.34) + sticker 😰 pulse (880, 560).
- Hai cảnh nền hook dim 0.5, pushin. Phụ đề cy 1400 không bị đè (hộp vàng cy 1180).

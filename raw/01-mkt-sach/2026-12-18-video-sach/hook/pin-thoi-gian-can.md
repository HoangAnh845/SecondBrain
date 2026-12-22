# Kiểu hook: Pin thời gian cạn
- Ảnh mẫu: `pin-thoi-gian-can.png` · Đề xuất lần đầu cho TLH_19 · Trạng thái ⏳ cần dựng thêm lần đầu dùng
- Hợp với câu mở đầu dạng: thời gian sắp hết, 'chỉ còn N ngày', gấp rút
- Câu mẫu: "Chỉ còn 14 ngày nữa là đến kỳ thi, lịch thi đã ở trước mắt mà con vẫn chưa biết nên ôn tập từ đâu." (0–5.4s)

**Diễn biến bám lời:**
- 0.0: khung pin trắng hiện, vạch đỏ cuối nhấp nháy (pulse), ⚠️ lắc.
- 0.46 '14 ngày': chữ 14 NGÀY trong pin nảy; 1.56 'đến kỳ thi': hộp đỏ ĐẾN KỲ THI.
- 4.68 'nên ôn tập từ đâu': hộp vàng ÔN TỪ ĐÂU? + 🤔 (impact).

**Kỹ thuật:** vẽ lớp PNG trong suốt (mẫu tách lớp `_cong-cu\ve-lop-dong-ho-do-do-nang.py`, chuỗi khung `static` như `ve-lop-den-pin-soi-tim.py`) rồi đưa vào `images` (viền null) + `tags`/`stickers`. Chỉ dùng số có trong lời đọc.

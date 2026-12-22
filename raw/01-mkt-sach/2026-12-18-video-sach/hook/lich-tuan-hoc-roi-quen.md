# Kiểu hook: Lịch tuần học rồi quên
- Ảnh mẫu: `lich-tuan-hoc-roi-quen.png` · Đề xuất lần đầu cho TLH_15 · Trạng thái ⏳ cần dựng thêm lần đầu dùng
- Hợp với câu mở đầu dạng: "học mỗi ngày… nhưng khi làm bài lại quên", chăm mà vẫn quên
- Câu mẫu: "Con học Toán, Lý, Hóa mỗi ngày, nhưng khi cần làm bài lại quên công thức, phải lật hết vở ghi và tài liệu để tìm" (0–7.2s)

**Diễn biến bám lời:**
- 0.0: thẻ trắng TUẦN HỌC CỦA CON trượt xuống (cảnh nền hs viết bài làm tối 0.5).
- 1.84 "mỗi ngày": ✅ lần lượt T2 → T7 (tiếng tick mỗi ô, ~0.15s/ô).
- 2.70 "nhưng": ô NGÀY KIỂM TRA viền đỏ nảy.
- 3.60 "quên": hộp đỏ QUÊN CÔNG THỨC! 😵 đập vào (impact).

**Kỹ thuật:** vẽ bằng Pillow (mẫu `_cong-cu\ve-hook-TLH_15.py`); khi dựng tách thành PNG trong suốt đưa vào `images` (viền null) + `texts`/`stickers`/`labels` của ke-hoach.json.

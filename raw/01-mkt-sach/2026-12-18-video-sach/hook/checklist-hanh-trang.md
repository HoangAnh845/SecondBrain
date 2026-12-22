# Kiểu hook: Checklist hành trang
- Ảnh mẫu: `checklist-hanh-trang.png` · Đề xuất lần đầu cho TLH_14 (phong cách do-hoa-giai-thich-nen-xanh-tim) · Trạng thái ⏳ cần dựng thêm lần đầu dùng
- Hợp với câu mở đầu dạng: chuẩn bị / hành trang / "con đã đủ chưa", liệt kê các thứ cần có
- Câu mẫu: "Top 3 hành trang học tập không thể thiếu cho học sinh mới lên lớp 10" (0–3.3s)

**Diễn biến bám lời:**
- 0.0: thẻ trắng CHECKLIST VÀO LỚP 10 trượt lên.
- 0.6 / 1.0 / 1.4: ba dòng "Hành trang 1/2/3: ? ? ?" hiện lần lượt kèm ô vuông trống (tick nhỏ).
- 2.8 "lớp 10": bút chì ✏️ rơi xuống góc thẻ; về sau mỗi ý được nói tới thì ô tương ứng được ✅.

**Cảnh nền:** khung đồ họa do-hoa-giai-thich-nen-xanh-tim (nền xanh tím, tiêu đề vàng, thanh bước 1–2–3 để trống "?", nhân vật + bong bóng thoại). Dùng được cả trên nền clip làm tối 0.5 cho phong cách khác.

**Kỹ thuật:** vẽ bằng Pillow (mẫu `_cong-cu\ve-hook-TLH_14.py`); khi dựng tách từng phần thành ảnh PNG trong suốt rồi đưa vào `images` (viền null) + `texts`/`stickers` của ke-hoach.json, anim pop/drop, tiếng pop/whoosh.

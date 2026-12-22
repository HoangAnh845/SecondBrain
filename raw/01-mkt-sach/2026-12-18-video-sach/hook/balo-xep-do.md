# Kiểu hook: Ba lô xếp đồ
- Ảnh mẫu: `balo-xep-do.png` · Đề xuất lần đầu cho TLH_14 (phong cách do-hoa-giai-thich-nen-xanh-tim) · Trạng thái ⏳ cần dựng thêm lần đầu dùng
- Hợp với câu mở đầu dạng: hành trang, năm học mới, chuẩn bị đồ cho con
- Câu mẫu: "Top 3 hành trang học tập không thể thiếu cho học sinh mới lên lớp 10" (0–3.3s)

**Diễn biến bám lời:**
- 0.0: vòng tròn mờ + ba lô 🎒 lớn nảy giữa khung.
- 0.5–1.5: 📐, 📖 bay vào ba lô theo đường kẻ (whoosh), món thứ 3 là ❓ treo bên dưới.
- 2.8 "lớp 10": ba lô nhún nhẹ; ❓ đập nhịp – tò mò món thứ 3 (sổ tay) lộ ở giây 35.

**Cảnh nền:** khung đồ họa do-hoa-giai-thich-nen-xanh-tim (nền xanh tím, tiêu đề vàng, thanh bước 1–2–3 để trống "?", nhân vật + bong bóng thoại). Dùng được cả trên nền clip làm tối 0.5 cho phong cách khác.

**Kỹ thuật:** vẽ bằng Pillow (mẫu `_cong-cu\ve-hook-TLH_14.py`); khi dựng tách từng phần thành ảnh PNG trong suốt rồi đưa vào `images` (viền null) + `texts`/`stickers` của ke-hoach.json, anim pop/drop, tiếng pop/whoosh.

- Biến thể 2 (TLH_17): `balo-xep-do-2.png` – nền clip học sinh đeo ba lô đến trường (tối 0.5), ba lô 🎒 giữa khung, 7 chip chủ đề bay quanh, hộp đỏ NẶNG QUÁ! 😩; hợp "lớp 11 thực sự nặng".

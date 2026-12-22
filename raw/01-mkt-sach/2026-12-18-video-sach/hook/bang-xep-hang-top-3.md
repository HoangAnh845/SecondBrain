# Kiểu hook: Bục xếp hạng Top 3
- Ảnh mẫu: `bang-xep-hang-top-3.png` · Ảnh mẫu là khung thật TLH_14-final.mp4 giây 2.6 · Đã dùng: thuc-thi\TLH_14 (0–6.34s) · Trạng thái ✅ dựng tự động
- Hợp với câu mở đầu dạng: Top N, xếp hạng, "3 điều / 3 món / 3 cách"
- Câu mẫu: "Top 3 hành trang học tập không thể thiếu cho học sinh mới lên lớp 10" (0–3.3s)

**Diễn biến bám lời:**
- 0.0 "Top 3": tiêu đề vàng TOP 3 HÀNH TRANG 🏆 nảy (pop).
- 0.4–1.2: ba bục 2 – 1 – 3 mọc lên lần lượt từ dưới (whoosh), mỗi bục một bong bóng "?" nảy trên đỉnh.
- 1.3 "không thể thiếu": dòng phụ chữ vàng nảy.
- 2.8 "lớp 10": ô "?" bục 1 lắc nhẹ, chuyển sang phần nội dung.

**Cảnh nền:** khung đồ họa do-hoa-giai-thich-nen-xanh-tim (nền xanh tím, tiêu đề vàng, thanh bước 1–2–3 để trống "?", nhân vật + bong bóng thoại). Dùng được cả trên nền clip làm tối 0.5 cho phong cách khác.

**Khóa ke-hoach.json (phong cách do-hoa-giai-thich-nen-xanh-tim, khóa `explainer.gfx`; mẫu `thuc-thi\TLH_14\_tmp\plan15.py`):**
```json
"scenes": [{"start": 0, "end": 6.34, "file": null}, …],
"gfx": [[0.0, 6.34, "title", {"text": "TOP 3 HÀNH TRANG", "em": "🏆"}, "pop", "whoosh"],
        [1.32, 6.34, "sub", {"text": "không thể thiếu · lớp 10"}, "pop", "pop"],
        [0.45, 6.34, "podium", {"cx": 300, "top": 860, "n": 2, "color": [200,210,230]}, "up", "whoosh"],
        [0.75, 6.34, "podium", {"cx": 540, "top": 720, "n": 1, "color": [255,200,40]}, "up", "whoosh"],
        [1.05, 6.34, "podium", {"cx": 780, "top": 960, "n": 3, "color": [235,150,80]}, "up", "whoosh"],
        [1.5, 6.34, "qmark", {"cx": 300, "cy": 770}, "pulse", "pop"], …]
```
- Phong cách khác (cảnh nền thật): dùng chung kk.gfx bằng cách thêm khóa `explainer` với `gfx` chỉ gồm các mục trên, hoặc vẽ thành PNG rồi đưa vào `images` (viền null).

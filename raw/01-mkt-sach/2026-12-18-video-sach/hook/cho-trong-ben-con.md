# Kiểu hook: Chỗ trống bên con
- Ảnh mẫu: `cho-trong-ben-con.png` · Đề xuất lần đầu cho TLH_20 · Trạng thái ✅ dựng tự động (đã dùng TLH_20; ảnh mẫu là khung thật 3.5s)
- Hợp với câu mở đầu dạng: bố mẹ không thể lúc nào cũng ở bên, con tự học một mình
- Câu mẫu: "Bố mẹ không thể học thay con, cũng không thể lúc nào cũng ở bên để nhắc con từng công thức Toán, Lý, Hóa." (0–6.5s)

**Diễn biến bám lời:**
- 0.0: cảnh con học khuya một mình (không dim); bóng người nét đứt (đầu + vai) hiện mờ dần cạnh con (fade), dấu ? mờ trong bóng.
- 0.52 'không thể học thay con': hộp đỏ BỐ MẸ KHÔNG THỂ HỌC THAY CON nảy.
- 2.40 'lúc nào cũng ở bên': hộp vàng LÚC NÀO CŨNG Ở BÊN? nảy (impact).

**Kỹ thuật:** vẽ lớp PNG trong suốt (mẫu tách lớp `_cong-cu\ve-lop-dong-ho-cat.py` / `ve-lop-chia-doi.py`, in vitri.json) rồi đưa vào `images` (viền null) + `tags`/`stickers`.

**Khóa json đã chạy (TLH_20, `thuc-thi\TLH_20\_tmp\plan22.py`):** lớp PNG vẽ bằng `_cong-cu\ve-lop-cho-trong-ben-con.py <thư mục> "<hộp đỏ>" "<hộp vàng>" [x0 bóng]` (in `vitri.json`: `ghost`, `red`, `yellow`), đưa vào `images` (viền null):
- Hook là **một cảnh** liền kho hoc-dem_hs-hoc-khuya-den-ban 0.5–7.0 (con ngồi một mình bên phải khung, không dim, không pushin để bóng người không lệch).
- `ghost` (bóng người nét đứt + dấu ?) anim `fade` + whoosh ở 0.15, đặt nửa trái (cx 240, cy 910).
- `red` pop + impact_s ở "không thể học thay con" (0.52); `yellow` pop + impact ở "lúc nào cũng ở bên" (2.40). Phụ đề cy 1400.

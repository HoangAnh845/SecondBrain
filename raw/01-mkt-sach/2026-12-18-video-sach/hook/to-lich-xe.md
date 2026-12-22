# Kiểu hook: Tờ lịch xé
- Ảnh mẫu: `to-lich-xe.png` · Đề xuất lần đầu cho TLH_22 · Trạng thái ✅ dựng tự động (đã dùng TLH_22; ảnh mẫu là khung thật 4.2s)
- Hợp với câu mở đầu dạng: 'năm học sắp khép lại', cuối năm/cuối tháng, mùa thi đang đến
- Câu mẫu: "Năm học sắp khép lại, kỳ thi học kỳ một đang đến gần, và sau Tết là giai đoạn tổng ôn." (0–5.2s)

**Diễn biến bám lời:**
- 0.0: tờ lịch 'THÁNG 12' nguyên, dòng 'Năm học sắp khép lại…'.
- 1.40 'kỳ thi': tờ bị xé (tiếng giấy), lộ chữ đỏ 'MÙA THI ĐANG ĐẾN' (impact).
- 3.54: hộp vàng 'CON ĐÃ ÔN TỚI ĐÂU?' nảy.

**Kỹ thuật:** vẽ lớp PNG trong suốt (mẫu `_cong-cu\ve-lop-*.py`, in vitri.json) rồi đưa vào `images` (viền null), tiếng pop/impact theo từng lớp.

**Khóa json đã chạy (TLH_22, `thuc-thi\TLH_22\_tmp\plan24.py`):** lớp vẽ bằng `_cong-cu\ve-lop-to-lich-xe.py <thư mục> "<tiêu đề lịch>" "<tờ cũ dòng1|dòng2>" "<chữ đỏ dòng1|dòng2>" "<hộp vàng>"` (in `vitri.json`), các lớp lịch là ảnh 1080x1920 đặt tâm (540,960) trong `images` (viền null):
- Nền kho ap-luc_hs-guc-dau-roi-viet-tiep 0–5.22, `dim` 0.25.
- `old` (lịch + tờ cũ) pop + pop ở 0.15 → 1.40; ở "kỳ thi" (1.40) `under` (tờ mới chữ đỏ) hiện + tr_paper, 8 khung `tear_0..7` 30fps tờ cũ xoay bay xuống (impact ở khung 3).
- `yellow` "CON ĐÃ ÔN TỚI ĐÂU?" pop + impact_s ở "Tết" (3.54), cy 1110 trên phụ đề.

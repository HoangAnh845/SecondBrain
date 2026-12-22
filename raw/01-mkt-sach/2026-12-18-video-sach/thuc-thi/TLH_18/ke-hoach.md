# TLH_18 – Kế hoạch
- Sản phẩm: TLH (sổ tay công thức Toán Lý Hóa THPT) · Dạng: cắt ghép theo giọng đọc · Phong cách: vlog-goc-hoc-tap-tuyet-chieu · 9:16 1080x1920
- Giọng: giong-doc.MP3 (69.67s) · Ưu đãi: giảm 40% + freeship (clip lib cta-co-chu-giam40-freeship có chữ sẵn, lời đọc không nói ưu đãi)
- Nối sản phẩm: không (giọng đọc đã có sản phẩm)
- Duyệt: hook kiểu 2 den-pin-soi-tim + nhạc than_thien (lufs -27, duck 0.08/1.5, sfx -19)
- Sinh ke-hoach.json: `_tmp/plan19.py`; lớp hook `_tmp/hook/lop/`

## Bản dựng 1 (15/12/2026)
- `TLH_18-final.mp4` (chép `xuat\TLH_18.mp4`): 1080x1920, 69.67s, 2090 khung, 19 cảnh, -14.2 LUFS.
- Lệch so với timeline đã duyệt: cảnh 2 (3.04–7.82) đổi từ co-giao-viet-cong-thuc sang on-bai_lat-vo-ghi-chep-toan 0–4.78 để đèn pin soi đúng trang vở như ảnh mẫu kiểu 2; cảnh 14 vẫn lật vở nhưng đoạn 5.5–8.62 (không trùng).

## Bản sửa 1 (15/12/2026) – đổi hook sang kiểu 3 chia đôi màn hình
- Người dùng chọn lại hook kiểu 3 `chia-doi-man-hinh` (biến thể 5). Sinh bằng `_tmp/plan20.py`.
- Hook 0–7.82 thành 1 cảnh `_tmp/hook/chia-doi.mp4` (ffmpeg): trên cô giáo giảng (kho co-giao-tieng-anh-micro 0–3.1) → cô viết công thức (kho co-giao-viet-cong-thuc 0–5.3); dưới học sinh học khuya (kho hoc-dem_hs-hoc-khuya-den-ban 1.0–9.4); vạch vàng giữa.
- Hộp: xanh "TRÊN LỚP: THẦY CÔ HƯỚNG DẪN ✅" 0.78 · đỏ "SAU GIỜ HỌC: TỰ TÌM ❓" 2.30 · vàng "CÓ TÌM ĐÚNG CÔNG THỨC?" 5.94 + impact.
- Phần sau giữ nguyên. Kết quả: 69.67s, 2090 khung, 18 cảnh, -14.2 LUFS; chép đè `xuat\TLH_18.mp4`.

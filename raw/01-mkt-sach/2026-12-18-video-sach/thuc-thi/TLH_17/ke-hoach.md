# TLH_17 – Kế hoạch
- Sản phẩm: TLH (sổ tay công thức Toán Lý Hóa THPT) · Dạng: cắt ghép theo giọng đọc · Phong cách: vlog-goc-hoc-tap-tuyet-chieu · 9:16 1080x1920
- Giọng: giong-doc.MP3 (60.29s) · Ưu đãi: giảm 40% + freeship (clip lib cta-co-chu-giam40-freeship có chữ sẵn, lời đọc không nói ưu đãi)
- Nối sản phẩm: không (giọng đọc đã có sản phẩm)
- Duyệt: hook kiểu 2 dong-ho-do-do-nang + nhạc tich_cuc (lufs -27, duck 0.08/1.5, sfx -19)
- Sinh ke-hoach.json: `_tmp/plan18.py`; lớp hook `_tmp/hook/lop/`

## Bản dựng 1 (15/12/2026)
- `TLH_17-final.mp4` (chép `xuat\TLH_17.mp4`): 1080x1920, 60.29s, 1807 khung, 16 cảnh, -14.2 LUFS.
- Theo đúng timeline đã duyệt. Lần chạy đầu lỗi ở tiếng `riser` (nhac.py tính độ dài DROP − t âm khi drop = 0) → đổi sang whoosh, chạy lại `--chi-am-thanh`.

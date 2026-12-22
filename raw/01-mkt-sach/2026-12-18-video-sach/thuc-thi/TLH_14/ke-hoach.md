# TLH_14 – Kế hoạch
- Sản phẩm TLH, cắt ghép, ưu đãi giảm 40% + freeship.
- Phong cách: ban đầu vlog-goc-hoc-tap-tuyet-chieu → người dùng đổi sang cat-ghep-010 (học từ video mẫu, duyệt 14/12/2026, hồ sơ phong-cach\cat-ghep-010.md).
- Giọng đọc có sẵn → không gửi đoạn phụ đề ra chat.
- 25 cảnh trong khung, ngắn nhất 2.72s, TB 3.83s. Hook 0–6.34s chờ chọn kiểu; nhạc chờ chọn.
- Timeline: _tmp\timeline15.py; vẽ hook: GOC\hook\_cong-cu\ve-hook-TLH_14.py.
- Cần viết bộ vẽ mới cho khung cat-ghep-010 khi dựng lần đầu.

## Duyệt 14/12/2026
- Hook kiểu 1 bang-xep-hang-top-3 + nhạc qc_vui_tuoi.MP3 (lufs -27). Viết mới SK\kk.py + khóa explainer trong dung.py.
- Cảnh 24 đổi mo-hop (bọc xốp, mờ) → lat-trang-ve-bia 0–3s.
- Kết quả: TLH_14-final.mp4 95.8s (2871 khung), 25 cảnh, -14.0 LUFS. Sinh bởi _tmp\plan15.py.

## Bản sửa 1 (14/12/2026)
- Nhạc nền nhỏ hơn: lufs -27 → -31 (≈4 dB).
- Khung 3:4 (1080x1440): khung clip [220,365,860,875], tiêu đề y225, thanh bước y950, nhân vật + bong bóng y1110–1330; thanh bước ẩn khi hiện thẻ tổng kết. Bản 9:16 cũ lưu ở _tmp\TLH_14-9x16.mp4 + _tmp\ke-hoach-9x16.json.

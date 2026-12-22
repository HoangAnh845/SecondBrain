# Hook: chia-doi-man-hinh – Chia đôi màn hình
Ảnh mẫu: `chia-doi-man-hinh.png` · ✅ đã dùng TLH_18 (khung thật: `chia-doi-man-hinh-5.png`)

**Ý tưởng:** nửa trên là cảnh tích cực (học sinh hào hứng làm bài Toán), nửa dưới là cảnh tiêu cực (bài 4,5 điểm); vạch vàng giữa; hộp xanh "TOÁN: 8 ĐIỂM" ở nửa trên, hộp đỏ "LÝ – HÓA: 4–5 ĐIỂM" ở nửa dưới, giữa là hộp vàng "CÙNG MỘT ĐỨA TRẺ?". Tò mò bằng đối lập.

**Hợp với câu mở đầu:** đối lập giỏi – yếu, trước – sau, cách cũ – cách mới.

**Diễn biến:** 0s nửa trên trượt xuống, nửa dưới trượt lên (0.3s, whoosh) → hộp xanh nảy khi đọc môn tốt → hộp đỏ nảy khi đọc môn yếu → hộp vàng giữa nảy cuối câu (pop).

**Cảnh nền:** trên kho:hoc-bai_hs-giai-bai-hao-hung_dou_01; dưới kho:diem-kem_nhan-bai-4-5-buon_ai_01 (cận bài 4,5).

**Kỹ thuật:** cần ghép 2 clip trong 1 cảnh – lần đầu dùng, Claude thêm `scenes[j].split` (clip trên/dưới) vào dung.py và ghi lại vào file này.

**Biến thể 2 (TLH_10):** ảnh `chia-doi-man-hinh-2.png` – nửa trên chồng đề cao ngất + hộp đỏ "KIẾN THỨC 3 NĂM" ❌, giữa hộp vàng "HAY", nửa dưới bìa sổ + hộp xanh "GỌN TRONG 1 CUỐN" ✅. Hợp câu mở đầu nói về 1 cuốn dùng cho nhiều năm/nhiều môn.

**Biến thể 3 (đề xuất TLH_13):** ảnh `chia-doi-man-hinh-3.png` – nửa trên học sinh gục đầu + hộp đỏ "QUÊN CÔNG THỨC" ❌, nửa dưới bìa sổ + hộp xanh "MỞ SỔ LÀ TRA ĐƯỢC" ✅. Hợp câu mở đầu "con hay quên công thức".

- Biến thể 4 (TLH_15): `chia-doi-man-hinh-4.png` – trên: HỌC MỖI NGÀY ✅ (hs viết bài) · dưới: CẦN LÀ KHÔNG TÌM THẤY ❌ (hs giữa đống giấy).

- Biến thể 5 (TLH_18): `chia-doi-man-hinh-5.png` – trên: cô giáo giảng "TRÊN LỚP: THẦY CÔ HƯỚNG DẪN ✅" · dưới: học sinh học khuya "SAU GIỜ HỌC: TỰ TÌM ❓".

**Cách dựng đã chạy (TLH_18, `thuc-thi\TLH_18\_tmp\plan20.py`) – không cần sửa dung.py:**
1. Dựng sẵn clip nền 1080x1920 bằng ffmpeg vào `_tmp\hook\chia-doi.mp4` (dài hơn hook 0.6s cho chuyển cảnh): mỗi nửa `trim → fps=30 → crop vùng 9:8 → scale=1080:960`; nửa trên có thể `concat` 2 clip (đổi cảnh đúng lúc lời đổi ý); nền `color=black`, nửa trên `overlay y='min(0,-960+960*t/0.3)'`, nửa dưới `overlay y='max(960,1920-960*t/0.3)'` (trượt vào 0.3s), vạch vàng `drawbox y=950 h=20 color=0xFFCD00 enable='gte(t,0.3)'`.
2. Đưa vào `scenes` như một cảnh thường: `{"file": "_tmp/hook/chia-doi.mp4", "src": [0, HE], "src_max": <độ dài clip>}` (không pushin – sẽ lệch vạch giữa). `sfx_extra [0, "whoosh"]`.
3. Hộp chữ vẽ bằng `_cong-cu\ve-lop-chia-doi.py <thư mục> "<chữ>|xanh|do|vang|<emoji>|<cy>" …` (in vitri.json), đưa vào `images` (viền null) pop đúng giây lời đọc: hộp xanh ✅ cy 840 (đáy nửa trên), hộp đỏ ❓ cy 1090 (đầu nửa dưới), hộp vàng chốt cy 1240 + impact. Phụ đề cy 1400 nằm ở nửa dưới, không bị đè.

- Biến thể 6 (TLH_20): `chia-doi-man-hinh-6.png` – trên: bố đứng sau con "BỐ MẸ KHÔNG THỂ HỌC THAY" (đỏ) · dưới: con học khuya "CON TỰ NHỚ TỪNG CÔNG THỨC?" (vàng).

- Biến thể 7 (TLH_21 – Noel): `chia-doi-man-hinh-7.png` – trên: học sinh "QUÀ VUI CHỐC LÁT? 🧸" (hộp xám) · dưới: bìa sổ "QUÀ ĐỒNG HÀNH SUỐT THPT 🎁" (hộp đỏ), vạch vàng kim, tuyết rơi.

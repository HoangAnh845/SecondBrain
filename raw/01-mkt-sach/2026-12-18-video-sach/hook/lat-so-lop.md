# Hook: lat-so-lop – Lật số lớp 10 → 11 → 12
Ảnh mẫu: `lat-so-lop.png` · Chưa dùng

**Ý tưởng:** nền bìa sổ làm tối; dòng trắng "1 CUỐN SỔ DÙNG CHO"; số "10", "11", "12" vàng cỡ rất lớn (210px) bật lên đúng lúc giọng đọc từng lớp, số trước mờ đi; dưới mỗi số chữ "LỚP"; cuối câu dấu mộc đỏ nghiêng "DÙNG CẢ 3 NĂM" đập xuống.

**Hợp với câu mở đầu:** đọc lần lượt các con số (lớp, năm, chương…).

**Diễn biến:** 0.1s tiêu đề → mỗi số nảy (pop) theo giây của số đó trong lời đọc, số cũ giảm còn 35–60% độ đậm → hết câu: mộc đỏ xoay -6° phóng từ 1.4× về 1× + tiếng "bụp" (impact).

**Cảnh nền:** lib:bia-can-zoom-ra (giây 4.0), dim 0.45.

**Kỹ thuật:** làm được bằng `tags` (số = chữ lớn) + 1 khóa mới cho mộc xoay – lần đầu dùng, Claude thêm và ghi khóa json vào đây, đổi trạng thái README thành ✅.

- Biến thể 2 (TLH_16): `lat-so-lop-2.png` – 10 · 11 mờ, LỚP 12 vàng lớn, mộc đỏ SẮP THI TỐT NGHIỆP, hộp trắng ÔN TỪ ĐÂU?.

- Biến thể 3 (TLH_17): `lat-so-lop-3.png` – 10 · 12 mờ, LỚP 11 vàng lớn, mộc đỏ BẮT ĐẦU NẶNG, 3 chip Lượng giác / Mũ – Logarit / Đạo hàm.

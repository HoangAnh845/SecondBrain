# Hook: bo-me-co-biet-thuoc-do – "Bố mẹ có biết?" + thước đo chồng sách
Ảnh mẫu: `bo-me-co-biet-thuoc-do.png` · Chưa dùng

**Ý tưởng:** cảnh chồng sách/đề cao; hộp đỏ "BỐ MẸ CÓ BIẾT?" + hộp vàng "KIẾN THỨC 3 NĂM CAO THẾ NÀY"; thước dọc bên phải vạch dần từ dưới lên LỚP 10 → LỚP 11 → LỚP 12 theo độ cao chồng sách; 😱 ở đỉnh thước.

**Hợp với câu mở đầu:** có "bố mẹ có biết", "khối lượng kiến thức khổng lồ".

**Diễn biến:** hộp đỏ nảy khi đọc "bố mẹ có biết" → hộp vàng nảy sau 0.4s → thước mọc từ dưới lên, mỗi vạch nảy theo giây của lớp đó → 😱 đập nhịp khi đọc "khổng lồ".

**Cảnh nền:** kho:on-thi_chong-sach-tham-khao_dou_01 (giây ~3, máy tĩnh để vạch thước khớp độ cao), dim 0.35.

**Kỹ thuật:** hộp chữ = `tags` red/white có sẵn; thước mọc = dùng lại `fx.Bar` (cột mảnh) + nhãn – lần đầu dùng, Claude thêm khóa `ruler` và ghi vào đây.

- Biến thể 2 (TLH_16): `bo-me-co-biet-thuoc-do-2.png` – 3 cột thước Toán/Lý/Hóa mọc cao, hộp đỏ "TOÁN – LÝ – HÓA RỘNG ĐẾN MỨC…", 😱; hợp "rộng đến mức không biết bắt đầu".

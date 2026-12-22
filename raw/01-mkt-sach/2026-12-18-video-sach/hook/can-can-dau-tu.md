# Hook: can-can-dau-tu – Cán cân đầu tư
Ảnh mẫu: `can-can-dau-tu.png` · Đề xuất lần đầu cho TLH_12 · Trạng thái ⏳

**Ý tưởng:** cán cân trắng vẽ trên nền chồng sách làm tối 0.6. Đĩa trái có 💰 nhãn "Khoản đầu tư nhỏ" (nhẹ, nằm cao), đĩa phải có ảnh bìa sổ viền vàng nhãn xanh "Lớp 10 – 12" (nặng, hạ xuống). Tiêu đề vàng "ĐẦU TƯ NHỎ – DÙNG LÂU".

**Hợp với câu mở đầu:** so sánh "bỏ ra ít – nhận nhiều", "khoản đầu tư nhỏ", "dùng lâu dài".

**Diễn biến:** 0.1s tiêu đề → cán cân thăng bằng hiện (fade) → đọc "đầu tư nhỏ": 💰 rơi vào đĩa trái → đọc "công cụ học tập": bìa sổ rơi vào đĩa phải, đòn nghiêng hẳn sang phải (tiếng thump) → đọc "lớp 10… 12": nhãn xanh nảy.

**Cảnh nền:** kho:on-thi_chong-sach-tham-khao (dim 0.6) hoặc bàn học tĩnh.

**Kỹ thuật:** cần khóa mới (đòn cân xoay theo thời gian) – lần đầu dùng thì thêm vào dung.py/fx.py, ghi khóa json vào đây, đổi ✅. Không ghi giá tiền nếu lời đọc không nói.

# Kiểu hook: Đồng hồ đo độ nặng
- Ảnh mẫu: `dong-ho-do-do-nang.png` · Đề xuất lần đầu cho TLH_17 · Trạng thái ✅ dựng tự động (đã dùng TLH_17; ảnh mẫu là khung thật 9.5s)
- Hợp với câu mở đầu dạng: 'thực sự nặng', 'áp lực tăng dần', so lớp này với lớp trước
- Câu mẫu: "Lớp 11 có phải là năm con bắt đầu thấy Toán, Lý, Hóa thực sự nặng? Lượng giác, mũ, logarit, đạo hàm, hình không gian, rồi đến sóng, điện và hóa hữu cơ…" (0–11s)

**Diễn biến bám lời:**
- 0.0: hộp trắng 'ĐỘ NẶNG LỚP 11' + mặt đồng hồ xanh–vàng–đỏ hiện (pop).
- 'nặng' (3.32): kim quay từ 'Lớp 10' (xanh) sang vùng đỏ 'Lớp 11' (riser), hộp đỏ 'THỰC SỰ NẶNG!' 😰 đập vào (impact).
- Các chủ đề được đọc sau đó hiện dưới dạng chip nhỏ quanh đồng hồ.

**Kỹ thuật:** vẽ lớp PNG trong suốt (mẫu tách lớp `_cong-cu\ve-lop-bien-chi-duong.py` – in vitri.json) rồi đưa vào `images` (viền null) + `tags`/`stickers`; chỉ dùng chủ đề/từ có trong lời đọc.

**Khóa json đã chạy (TLH_17, `thuc-thi\TLH_17\_tmp\plan18.py`):** lớp PNG vẽ bằng `_cong-cu\ve-lop-dong-ho-do-do-nang.py <thư mục> "<tiêu đề>" "<nhãn trái>" "<nhãn phải>" "<chốt>" "<chip>:<toan|ly|hoa>|…"` (in `vitri.json`), đưa vào `images` (viền null):
- `title` pop 0.1 + whoosh; `face` pop 0.4; kim quay = 11 ảnh `needleNN.png` cùng khung, anim `static`, nối tiếp từ 2.9 đến chữ "nặng" (3.32), tiếng whoosh (không dùng `riser` – lỗi khi music.drop = 0).
- `verdict` (hộp đỏ) pop + impact ở "nặng", sticker 😰 pulse (960, 1000); `chipN` anim `drop` + pop đúng giây đọc từng chủ đề, 3 hàng y 1120/1212/1304 (phụ đề cy 1400 không bị đè).
- Cảnh nền dim 0.5 suốt hook (0–11s).

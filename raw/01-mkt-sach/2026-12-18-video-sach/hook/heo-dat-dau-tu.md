# Hook: heo-dat-dau-tu – Heo đất
Ảnh mẫu: `heo-dat-dau-tu.png` (khung thật TLH_12-final.mp4 giây 3.2) · Đã dùng: thuc-thi\TLH_12 (0–4.26s) · Trạng thái ✅ dựng tự động

**Ý tưởng:** nền cảnh làm bài làm tối 0.55. Hộp đỏ "ĐẦU TƯ NHỎ CHO CON"; emoji heo đất 🐷 lớn bên trái, túi tiền 💰 rơi vào heo; mũi tên trắng chỉ sang ảnh bìa sổ viền vàng; hộp vàng "= 1 công cụ học tập" + dải đen "dùng từ lớp 10 đến lớp 12".

**Hợp với câu mở đầu:** "khoản đầu tư nhỏ", "tiết kiệm", "đáng tiền", "bỏ ra một lần dùng nhiều năm".

**Diễn biến:** 0.1s hộp đỏ → 🐷 nảy, 💰 rơi xuống (tiếng coin/ding) khi đọc "đầu tư nhỏ" → mũi tên vẽ ra + bìa sổ nảy khi đọc "công cụ học tập" → dải "lớp 10 đến lớp 12" theo lời.

**Cảnh nền:** lib:dung-lam-bai-nhin-so (giây ~3) hoặc cảnh bàn học.

**Khóa ke-hoach.json (dung.py dựng tự động, mẫu `thuc-thi\TLH_12\_tmp\plan13.py`):**
```json
"scenes": [{"start": 0, "end": 4.26, "file": "lib:dung-lam-bai-nhin-so.mp4", "src": [6.5, 10.76], "pushin": true, "dim": 0.55}, …],
"tags": [[0.05, 4.26, "ĐẦU TƯ NHỎ CHO CON", 540, 300, 64, "red"], …],
"stickers": [[0.3, 4.26, "🐷", 300, 760, 330, 0, "pop"], [0.62, 1.3, "💰", 320, 560, 120, 0, "drop", null]],
"doodles": [[1.3, 4.26, 490, 760, 650, 760]],
"images": [[1.44, 4.26, "_tmp/hook/cover_thumb.png", 850, 760, 320, 260, "pop", "whoosh"]],
"texts": [[1.7, 4.26, "= 1 công cụ học tập", 540, 1010, 72, [255,205,0]], [2.58, 4.26, "dùng từ lớp 10 đến lớp 12", 540, 1120, 56, [255,255,255]]],
"sfx_extra": [[1.05, "ding"]]
```
- Giây bám lời: hộp đỏ ngay đầu; 💰 rơi (anim `drop`, 0.45s) khi đọc "đầu tư nhỏ" + "ding" lúc chạm; mũi tên + bìa sổ khi đọc "công cụ"; chữ trắng khi đọc "lớp 10".
- `cover_thumb.png`: cắt lib:bia-can-zoom-ra giây 4, vùng (0,560)–(1080,1440).

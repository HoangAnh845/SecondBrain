# Hook: bieu-do-cot-tut – Biểu đồ cột tụt
Ảnh mẫu: `bieu-do-cot-tut.png` · Đã dùng: thuc-thi\TLH_11 (video TLH_11-final.mp4, 0–4.5s)

**Ý tưởng:** biểu đồ cột hiện trên cảnh, cột môn tốt (xanh) mọc cao trước, các cột môn yếu (đỏ) mọc thấp hơn hẳn; con số nảy trên đỉnh cột; 📉 nhấn cuối. Chuyển động "mọc cột" giữ mắt người xem.

**Hợp với câu mở đầu:** có so sánh số liệu, ví dụ "Toán được 8 điểm nhưng Lý, Hóa chỉ quanh mức 4 đến 5".

**Diễn biến (bám lời đọc):**
| Lúc | Hiện gì | Tiếng |
|---|---|---|
| 0.1s | Tiêu đề trắng to "HỌC TOÁN NHIỀU NHẤT" (y 280) + trục ngang trắng | pop |
| đọc tên môn 1 | Cột xanh mọc 0.55s, tên môn dưới trục | whoosh |
| đọc số của môn 1 | Số xanh nảy trên đỉnh cột | pop |
| đọc "nhưng…" | Dòng vàng "nhưng Lý – Hóa lại tụt?" (y 370) | pop |
| đọc tên môn 2, 3 | Cột đỏ mọc (thấp hơn) | whoosh |
| đọc số môn 2, 3 | Số đỏ nảy | pop |
| hết câu | Sticker 📉 đập nhịp góc phải | pop |

**Cảnh nền:** kho:diem-kem_nhan-bai-4-5-buon_ai_01 (src 1.5–6.0), `dim` 0.5, zoom chậm. Thay được bằng cảnh học sinh buồn / bài kiểm tra.

**Khóa ke-hoach.json (dung.py dựng tự động):**
```json
"bar_chart": {"start": 0.0, "end": 4.5, "base": 1180, "axis": [120, 960], "unit": 80, "bar_w": 170,
  "bars": [["TOÁN", 8, [40,190,90], 1.3, 1.84, 190], ["LÝ", 4, [225,35,45], 2.34, 3.58, 450], ["HÓA", 5, [225,35,45], 2.88, 3.9, 710]],
  "titles": [[0.1, "HỌC TOÁN NHIỀU NHẤT", 280, 76, [255,255,255]], [2.3, "nhưng Lý – Hóa lại tụt?", 370, 64, [255,205,0]]],
  "emoji": [3.95, "📉", 900, 640, 150]}
```
`bars`: [tên, giá trị, màu, giây bắt đầu mọc, giây hiện số, x trái]. `unit` = px mỗi điểm (8 điểm × 80 = 640px). 2 cột: x 260 và 650; 4 cột: bar_w 150, x 150/360/570/780.

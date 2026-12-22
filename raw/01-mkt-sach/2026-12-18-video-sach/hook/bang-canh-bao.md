# Hook: bang-canh-bao – Băng cảnh báo
Ảnh mẫu: `bang-canh-bao.png` (khung thật TLH_13-final.mp4 giây 3.5) · Đã dùng: thuc-thi\TLH_13 (0–5s) · Trạng thái ✅ dựng tự động

**Ý tưởng:** nền vở ghi chép làm tối 0.55; 2 dải băng cảnh báo vàng – đen chạy ngang trên và dưới; ⚠️ lớn ở giữa; chữ đỏ lớn "CON HAY QUÊN" + chữ trắng "CÔNG THỨC KHI LÀM BÀI?"; hộp vàng "BỐ MẸ ĐỪNG BỎ QUA".

**Hợp với câu mở đầu:** câu cảnh báo/nhắc phụ huynh: "bố mẹ đừng bỏ qua", "con hay…", "nếu con đang…".

**Diễn biến:** 0s 2 dải băng trượt vào từ 2 bên (slide, tiếng whoosh) → ⚠️ nhấp nháy 2 lần (pulse) → chữ đỏ nảy khi đọc "hay quên" → chữ trắng nảy → đọc "bố mẹ đừng bỏ qua": hộp vàng nảy (impact).

**Cảnh nền:** kho:on-bai_lat-vo-ghi-chep-toan (lật vở chi chít công thức).

**Khóa ke-hoach.json (dung.py dựng tự động, mẫu `thuc-thi\TLH_13\_tmp\plan14.py`):**
```json
"scenes": [{"start": 0, "end": 5.0, "file": "kho:ap-luc_giay-nhap-de-ngap-ban_dou_01.mp4", "src": [8.5, 13.5], "pushin": true, "dim": 0.55}, …],
"images": [[0.05, 5.0, "_tmp/hook/tape.png", 540, 245, 1080, 90, "slide", "whoosh", null],
           [0.15, 5.0, "_tmp/hook/tape.png", 540, 1605, 1080, 90, "slide", null, null],
           [2.42, 5.0, "_tmp/hook/cover_thumb.png", 540, 1180, 300, 250, "pop", "whoosh"]],
"stickers": [[0.25, 5.0, "⚠️", 540, 470, 200, 0, "pulse"]],
"texts": [[0.45, 5.0, "CON HAY QUÊN", 540, 700, 96, [255,70,70]], [0.66, 5.0, "CÔNG THỨC KHI LÀM BÀI?", 540, 820, 72, [255,255,255]]],
"labels": [[1.46, 5.0, "BỐ MẸ ĐỪNG BỎ QUA", "vang", 980, 66]],
"sfx_extra": [[1.46, "impact_s"]]
```
- `tape.png` (1080x90 sọc vàng – đen): vẽ bằng Pillow, xem lệnh tạo trong `thuc-thi\TLH_13\_tmp` (polygon chéo mỗi 120px). Dải dưới đặt y 1605 (dưới phụ đề 1400) để không đè chữ.
- Giây bám lời: chữ đỏ khi đọc "quên" (0.48), hộp vàng khi đọc "bố mẹ" (1.46) + impact, bìa sổ khi đọc "sổ tay" (2.42).

**Biến thể 2 (TLH_20):** `bang-canh-bao-2.png` – nền học sinh gục đầu, chữ đỏ "BỐ MẸ KHÔNG THỂ" + trắng "HỌC THAY CON", hộp vàng "NHƯNG CÓ THỂ CHUẨN BỊ…" (nối sang câu 2 ở 6.5s).

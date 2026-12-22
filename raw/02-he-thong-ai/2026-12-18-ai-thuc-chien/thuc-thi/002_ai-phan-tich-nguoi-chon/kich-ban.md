# 002 – AI phân tích, bạn chọn

- Ý tưởng gốc: `Ideas\16_12-1.mp4` → hồ sơ + kịch bản đã duyệt: `Ideas\16_12-1.md` (16/12/2026).
- Phong cách: mặc định của công cụ (nền giấy kem, nhân vật **ha**), chưa có hồ sơ `style-edit` riêng.
- Khung: **dọc 9:16** · phụ đề chạy theo lời · thương hiệu sticker ở cảnh cuối.
- Giọng: AI `vi-VN-NamMinhNeural`, tốc độ +0 %, nghỉ 0.45 s giữa câu, 0.8 s giữa ý → `giong-doc.mp3`, **94.8 s**. Mốc câu: `_tmp\moc-cau.json`; mốc từng chữ: `_tmp\whisper.json`.
- Kịch bản đọc là bản đã duyệt, giữ số "tám triệu" (giả định minh họa).

## Bảng cảnh (duyệt trước khi dựng)
| # | Thời gian | Lời đọc (tóm) | Cảnh hoạt hình | Chuyển động / chữ nhấn |
|---|---|---|---|---|
| 1 | 0.0–7.4 | Hỏi AI "có nên làm không?" – trả lời nghe rất thuyết phục | **Cửa sổ chat**: ha gõ câu hỏi, AI trả lời một đoạn dài + 👍 | chữ gõ từng ký tự; ha `chi` vào màn hình |
| 2 | 7.4–12.6 | Nếu sai, người mất tiền là bạn, không phải AI | Ví tiền của ha bay mất 💸, nhãn đỏ **"Người mất tiền: BẠN"**; robot AI đứng ngoài nhún vai | ha `nhun_vai`; nhãn đập xuống (dấu đỏ) |
| 3 | 12.6–21.2 | AI làm phần nặng nhọc cực nhanh: gom số liệu, tính chi phí, vẽ kịch bản | 3 nhãn hiện dần đúng lúc đọc: 🔢 Gom số liệu · 💰 Tính chi phí · 📈 Vẽ kịch bản tốt → xấu | nhãn trượt vào theo lời; ha `dang_tay` |
| 4 | 21.2–28.4 | Quán cà phê nhỏ phân vân: thuê nhân viên hay chạy quảng cáo? | Tiêu đề "☕ Quán cà phê nhỏ" + 2 thẻ lựa chọn: 🧑‍🍳 Thuê thêm nhân viên / 📣 Chạy quảng cáo, dấu "?" lớn giữa hai thẻ | thẻ nảy vào lần lượt; ha `chong_nanh` |
| 5 | 28.4–36.2 | AI tính: thuê người ~8 triệu/tháng; quảng cáo cùng số tiền kéo thêm khách | **Bàn cân**: trái "Thuê người · ~8 tr/tháng", phải "Quảng cáo · + khách mới" | vật rơi vào đĩa đúng lúc đọc; cân chao |
| 6 | 36.2–44.6 | Bảng tính đâu biết: chủ kiệt sức, mặt bằng sắp hết hợp đồng, khách quen thích chủ pha | **Bảng tính** bên trên; 3 bong bóng bật ra **ngoài** bảng: 😮‍💨 Kiệt sức · 📄 Hết hợp đồng · ☕ Khách quen | mỗi bong bóng nảy theo lời; bảng tính "dò tìm" không thấy (dấu ✗) |
| 7 | 44.6–53.6 | Những thứ đó nằm trong đầu bạn… AI phân tích giỏi, chọn thì phải là bạn | **Chữ lớn** 2 dòng: "AI: [xanh:phân tích]" → "BẠN: [cam:lựa chọn]" | dòng 2 nảy to; ha `gio_tay` |
| 8 | 53.6–65.2 | Mẹo: đừng hỏi "có nên không"; bảo AI liệt kê phương án – được gì, mất gì, tệ nhất | **Cửa sổ chat** (dùng lại cảnh 1): câu "Có nên không?" bị gạch đỏ; câu mới gõ ra: "Liệt kê phương án · được gì · mất gì · tệ nhất ra sao" | gạch đỏ vẽ ra; chữ gõ; ha `chi` |
| 9 | 65.2–81.5 | Tự hỏi 3 câu: chịu nổi kịch bản tệ nhất? hợp mục tiêu 1–2 năm? sẵn sàng đánh đổi gì? | **Danh sách đánh số** 1 · 2 · 3 hiện dần đúng lúc đọc, mỗi dòng một biểu tượng (🛟 · 🎯 · ⚖️) | số tròn nảy; ha `vay_tay` khi đếm |
| 10 | 81.5–89.6 | AI mở nhiều con đường; chọn đường nào, chịu trách nhiệm – việc của bạn | **Ngã ba** 3 mũi tên, AI đặt biển chỉ đường; ha bước lên một đường, nhãn "Bạn chọn · Bạn chịu trách nhiệm" | mũi tên vẽ ra; đường được chọn sáng cam |
| 11 | 89.6–94.8 | Theo dõi AI Thực Chiến để dùng AI vào việc thật | **Thẻ kênh sticker** (logo vuông) + nút "Theo dõi" | logo nảy vào; ha `vay_tay` |

Thời lượng cảnh: ngắn nhất 5.2 s (cảnh 2, 11), dài nhất 16.3 s (cảnh 9 – có 3 lần hiện dần nên không đứng yên).

## Cần làm thêm trong công cụ cho video này
| Phần tử mới | Dùng ở cảnh | Ghi chú |
|---|---|---|
| `cua_so_chat` – khung chat, chữ gõ từng ký tự, gạch đỏ một tin | 1, 8 | dùng lại cho nhiều video AI sau này |
| `bang_tinh` – lưới ô số đơn giản | 6 | |
| `chu_lon` – 1–2 dòng chữ to nảy | 7 | |
| `danh_sach_so` – dòng đánh số hiện dần | 9 | |
| `nga_ba` – các mũi tên rẽ nhánh, một đường sáng | 10 | |
| `anh` – chèn ảnh PNG (logo sticker, robot AI) | 2, 11 | logo lấy từ `thuong-hieu\logo-vuong.png` |
| Robot AI đơn giản (SVG) | 2, 10 | tự vẽ, không lấy từ video gốc |

Có sẵn: `tieu_de`, `nhan`, `huy_hieu`, `can_so_sanh` (bàn cân), nhân vật ha + tư thế, phụ đề chạy.

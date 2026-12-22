# Kế hoạch TLH_4
- Sản phẩm: TLH · Dạng: cắt ghép theo giọng đọc · Phong cách: cat-ghep-001 (9:16, 1080x1920)
- Đầu vào: thư mục trống → kịch bản tự viết theo cấu trúc mẫu (kich-ban.md, người dùng đã duyệt 10/12/2026); giọng HoaiMy +0%, nghỉ 0.45s → 56.7s.
- Ưu đãi (người dùng báo): giảm 40% + miễn phí vận chuyển toàn quốc — đọc ở câu 9 và hiện chữ 3D "40%" / "freeship" từ 50.2s.
- Nhạc: người dùng chọn "giống nhạc của cat-ghep-001" → music.style nhe-nhang (70 BPM, Sib/Sol thứ, trống chổi vào lúc 17.85s khi liệt kê nội dung).
- Cảnh: 100% cảnh sản phẩm từ thu-vien\TLH như mẫu (không dùng kho cảnh). 11 cảnh, TB 5.2s, ngắn nhất 3.55s.
- Phụ đề: cụm ngắn 1 dòng, chữ trắng đậm viền tối; cụm nhấn xanh viền vàng (lợi ích) / đỏ (lỗi, mất điểm).

| # | Thời gian | Lời | Cảnh |
|---|---|---|---|
| 1 | 0–5.2 | Lên cấp 3… quên công thức đúng lúc cần | bia-ngon-tay-chi (zoom chậm) |
| 2 | 5.2–11.2 | Nếu có một chỗ tra lại công thức… | dung-thay-chong-sach 2.4–8.4 |
| 3 | 11.2–17.85 | Ba mẹ tham khảo… như một cuốn lịch | mo-hop 7.4–14.05 |
| 4 | 17.85–22.0 | Từ hàm số… sóng | dung-bo-laptop-tra-so 8–12.15 |
| 5 | 22.0–27.15 | dòng điện… theo từng chủ đề | lat-nhanh-trang-toan |
| 6 | 27.15–33.1 | mẹo nhận dạng nhanh… | dung-chep-cong-thuc-vao-vo 0.5–6.45 |
| 7 | 33.1–38.55 | đóng khung, phân màu, sơ đồ | chi-trang-song-vat-ly |
| 8 | 38.55–45.3 | lỗi dễ sai… ghi nhớ | can-o-de-sai-ghi-nho |
| 9 | 45.3–49.6 | Đang làm bài mà quên… | dung-lam-bai-nhin-so 5–9.3 |
| 10 | 49.6–53.15 | giảm 40%, miễn phí vận chuyển | bia-can-zoom-ra 1.6–5.15 + chữ 40% / freeship |
| 11 | 53.15–56.74 | Ba mẹ hãy chuẩn bị… | lat-trang-ve-bia 3–6.6 + chữ ưu đãi |

## Bản sửa 1 (10/12/2026, theo góp ý)
- Giọng người dùng tự tạo: giong-doc-v2.mp3 (54.8s; đọc "THPT này" → phụ đề thêm "này"). Bản giọng AI cũ: _tmp\TLH_4-v1-giongAI.mp4.
- Nhạc: nhac\start_sky.mp3, nhỏ dần 6s cuối (music.fade_out 6), lufs -29 vì bản nhạc dày.
- 4 cảnh mở đầu theo ý người dùng: bài kiểm tra 4,5 (kho diem-kem) → học sinh gục đầu bất lực (kho guc-dau 6.1–8.2) → lật trang sổ (lat-nhanh-trang-toan) → học sinh hào hứng làm bài (kho giai-bai-hao-hung 3.6–6.9). Cảnh 2 và 3 chỉ ~2s vì vế câu ngắn.
- Pop list (chips) dưới phụ đề khi nhắc tính năng: Toán/Lý/Hóa/Theo từng chủ đề, Mẹo nhận dạng nhanh, Đóng khung/Phân màu/Sơ đồ, Lỗi dễ sai/Phần ghi nhớ, Quên đâu – tra đó.
- Sticker emoji viền trắng ở câu trọng tâm (😭 🤯 🔍 💪 📘 💡 ⚠️ ❌ 🔥 🚚 👇).
- Mọi chuyển cảnh có hiệu ứng + tiếng riêng, tiếng hạ còn -19 dB.

## Bản sửa 2 (10/12/2026)
- Phụ đề giữ nguyên chữ: bỏ tô màu/tô đậm cụm nhấn, chữ trắng nét thường (caption_style.weight = Regular).
- Đoạn ưu đãi (47.94–51.5s, "Sổ đang giảm 40%… toàn quốc") không hiện phụ đề — chỉ chữ 40% / freeship.
- Nhạc to hơn nhưng dưới giọng: music.lufs -21, giảm mức tự hạ khi có giọng (duck_threshold 0.08, duck_ratio 1.5) → khi có lời nhạc ≈12 dB dưới giọng, khoảng nghỉ ≈9–10 dB. Bản trước: _tmp\TLH_4-v2.mp4.

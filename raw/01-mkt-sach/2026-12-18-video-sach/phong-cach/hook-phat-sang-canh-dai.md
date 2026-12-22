# Phong cách: hook-phat-sang-canh-dai – hook phát sáng neon, cảnh dài, chữ khóa vàng
Mã cũ: cat-ghep-40DT1 (tên cũ, còn dùng trong các bản TLH đã dựng).
Mô tả 1 dòng: Giọng nữ nói với "ba mẹ", mở bằng 3 cảnh đời thường có chữ hook phát sáng neon, sau đó cảnh sản phẩm quay dài, chậm (lật trang, bút/ngón tay chỉ), chỉ có chữ khóa vàng ở điểm nhấn (không phụ đề chạy), kết bằng hộp ưu đãi trắng mờ chữ đỏ + mũi tên đỏ.
Video mẫu gốc: kho-phong-cach\hook-phat-sang-canh-dai.mp4 (56.4s, 720x1280, -14 LUFS). Bản đầu tiên dựng theo phong cách: thuc-thi\TLH_3.
Lưu ý: mẫu quảng cáo sản phẩm khác ("40 dạng toán", "GIẢM 35%") — chỉ học hình thức, không lấy số liệu.

## Khung hình & nhịp
- Dọc 9:16 (1080x1920).
- Rất chậm: hook ~7–8s gồm 3 cảnh đời thường (~2.5–3s mỗi cảnh); phần sản phẩm là cảnh dài 4–8s (mẫu có cảnh liền 18–30s). Hợp quy tắc nhịp chậm của người dùng.
- Mẫu gần như cắt thẳng; khi dựng dùng chuyển cảnh mềm (`fade`, `smoothleft/up`, `coverleft`, `zoomin` lúc lộ sản phẩm, `fadewhite` vào đoạn kêu gọi). Không dùng `dissolve` (xfade ra hạt nhiễu).

## Cấu trúc lời đọc (tỉ lệ ≈ mẫu)
1. Hook (0–13%): "Nếu muốn con … , ba mẹ nhất định đừng bỏ qua cuốn sách/sổ này."
2. Giới thiệu sản phẩm (~9%): "Đây chính là cuốn …"
3. Nội dung bao gồm (~7%).
4. Mẹo nhận biết nhanh + "không còn tình trạng …" (~15%).
5. Hướng dẫn / điểm nổi bật cụ thể (~16%).
6. Lỗi sai thường gặp (~8%).
7. Lộ trình / cách dùng (~8%).
8. "Vì vậy ba mẹ à, …" (~6%) — câu chạm cảm xúc phụ huynh.
9. Kêu gọi "Hãy trang bị cho con …" (~13%) + ưu đãi.

## Chữ trên hình
- **Hook:** 2 dòng căn giữa ở ~56% chiều cao, chữ trắng Bold Condensed viền tối + quầng sáng neon vàng cam; dòng 2 (từ khóa) màu xanh ngọc `[xanh:…]`. Hiện mờ dần + vệt sáng sao chổi lướt ngang. Đổi theo câu (3 khối). → `glow_texts`.
- **Chữ khóa:** vàng, viền nâu tối, đổ bóng, không hộp, ~80% chiều cao, cỡ 60–66; chỉ là cụm ngắn ở điểm nhấn, giữ ≥2s. KHÔNG có phụ đề chạy toàn bộ. → `keywords`.
- **Kết:** hộp bo góc trắng hồng mờ, 2 dòng chữ đỏ đậm ("GIẢM xx%" / "MIỄN PHÍ VẬN CHUYỂN" theo ưu đãi người dùng báo), ở ~79% chiều cao, dưới bìa sách; mũi tên đỏ chỉ chéo xuống phải, nhún nhẹ. → `end_card`.
- Mẫu có vòng lửa/lấp lánh quanh một vùng trang (`rings` đã có trong dung.py) — chỉ dùng trên cảnh máy tĩnh, cảnh zoom/rung sẽ lệch.

## Cảnh
- Hook: cảnh đời thường từ kho cảnh (học sinh khóc/áp lực → đi học → học hào hứng), zoom chậm cảnh đầu.
- Còn lại: cảnh sản phẩm thật, lật trang, chỉ vào đúng mục được nhắc; cảnh cuối cầm/chỉ bìa.

## Âm thanh
- Giọng nữ miền Bắc đều, xưng "ba mẹ". Tạo mới: vi-VN-HoaiMyNeural +0%, từng câu, nghỉ 0.45s (0.6s sau hook).
- **Nhạc (người dùng chọn 08/12/2026): vui tươi hồi hộp như nhạc mẫu** — `music.style: "vui-hoi-hop"` (128 BPM, Fa trưởng; hook Rê thứ dây gảy rón rén + tích tắc; sau drop bass gảy nảy, marimba, búng tay, chuông ở lifts). Bản đã tạo: nhacui-tuoi-hoi-hop-pizzicato-128bpm-TLH_3.mp3.
- Drop đúng lúc "Đây chính là cuốn…", lifts ở "ba mẹ à" và "Hãy trang bị"; tiếng impact khi lộ sản phẩm, ding khi hiện hộp ưu đãi. Nhạc ≈12–14 dB dưới giọng.

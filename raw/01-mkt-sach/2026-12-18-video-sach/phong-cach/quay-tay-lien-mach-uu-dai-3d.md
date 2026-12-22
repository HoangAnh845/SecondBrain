# Phong cách: quay-tay-lien-mach-uu-dai-3d – quay tay liền mạch, phụ đề pop, ưu đãi 3D
Mã cũ: cat-ghep-001 (tên cũ, còn dùng trong các bản TLH đã dựng).
Mô tả 1 dòng: Toàn cảnh sản phẩm quay tay liền mạch (cầm sách, lật trang, bút/ngón tay chỉ), giọng nữ nói với "ba mẹ" kiểu chia sẻ kinh nghiệm, phụ đề từng cụm ngắn chữ trắng đậm viền tối (cụm nhấn chữ xanh viền vàng / chữ đỏ), kết bằng chữ ưu đãi 3D cỡ lớn "xx%" + "freeship".
Video mẫu gốc: kho-phong-cach\quay-tay-lien-mach-uu-dai-3d.mp4 (51.5s, 720x1280, -14 LUFS). Bản đầu tiên dựng theo phong cách: thuc-thi\TLH_4.
Lưu ý: mẫu quảng cáo sản phẩm khác ("Rèn luyện dạng bài tính toán", "35%") — chỉ học hình thức, không lấy số liệu.

## Khung hình & nhịp
- Dọc 9:16 (1080x1920). Không có cảnh người/bối cảnh minh họa: 100% cảnh sản phẩm (cầm trên tay, lật trang, chỉ vào bài, bút khoanh lỗi sai).
- Cảnh dài, chuyển mềm (mẫu gần như một cảnh liền; có 1 ảnh trang phẳng chèn với hiệu ứng lật trang). Áp quy tắc nhịp chậm: cảnh ≥2.5s, TB 4–5s.
- Không có chữ hook riêng: câu đầu là một nhận định ("Bắt đầu từ cấp 2, sự khác biệt… chính là…") đọc trên cảnh cầm sản phẩm.

## Cấu trúc lời đọc (tỉ lệ ≈ mẫu)
1. Nhận định mở đầu (~8%) → 2. Lợi ích nếu làm đúng cách (~12%) → 3. "Ba mẹ tham khảo cho con cuốn…" (~9%)
4. Nội dung liệt kê chủ đề cụ thể (~14%) → 5. Hướng dẫn phương pháp (~9%) → 6. Phân loại / cách trình bày (~11%)
7. Lỗi sai thường gặp, bẫy dễ mất điểm (~13%) → 8. Cách dùng mỗi ngày (~10%) → 9. Phạm vi lớp + kêu gọi "Ba mẹ hãy chuẩn bị cho con một cuốn… ngay từ bây giờ nhé" (~12%).
- Mẫu không đọc ưu đãi, ưu đãi chỉ hiện bằng chữ ở ~6s cuối.

## Phụ đề (`caption_style.style = "pop"`)
- Từng cụm ngắn 2–6 chữ, 1 dòng, đổi theo nhịp nói; chữ trắng đậm (Bahnschrift Bold) viền tối + bóng, không hộp, tâm ~70% chiều cao.
- Cụm nhấn `[vang:…]` → chữ xanh dương viền vàng (tên sách, "bám sát chương trình học", "khả năng tính toán"); `[do:…]` → chữ đỏ (lỗi "sai", "bẫy"). Tối đa 1 cụm nhấn mỗi khối, không emoji.

## Nhấn mạnh (người dùng yêu cầu lưu, 10/12/2026 – mẫu: thuc-thi\TLH_4)
- **Pop list** (`chips`): khi lời đọc nhắc tính năng/đặc điểm sản phẩm, nhãn nhỏ emoji + 2–4 chữ nảy lên lần lượt đúng lúc giọng tới chữ đó, giữ đến hết đoạn; đặt DƯỚI phụ đề (`rows: [1540, 1640]`) để không che trang sổ. Vàng = lợi ích; đỏ = cảnh báo/lỗi.
- **Sticker** (`stickers`): emoji viền trắng kiểu cắt dán, xoay nhẹ ±8–12°, ở câu trọng tâm (nỗi đau, tên sản phẩm, mẹo, lỗi dễ sai, ưu đãi, kêu gọi); vị trí góc trên phải ~(880,330) tránh mặt người; 👇 nhún dưới phụ đề ở câu kêu gọi. Khoảng 8–11 sticker/video.
- Mở đầu có thể dùng cảnh minh họa từ kho cảnh (bài kiểm tra điểm kém → học sinh bất lực → lật sổ → tự tin làm bài) khi người dùng muốn, rồi mới vào cảnh sản phẩm.
- Mọi chuyển cảnh có hiệu ứng + tiếng riêng, `sfx_db` -19 (nhỏ vừa phải).
- Nhạc nhỏ dần cuối video (`music.fade_out` ~6s).
- **Phụ đề giữ nguyên chữ:** trắng, nét thường (`caption_style.weight: "Regular"`), KHÔNG tô màu/tô đậm cụm nhấn (không dùng `[vang:]`/`[do:]` trong phụ đề) — người dùng yêu cầu 10/12/2026.
- **Đoạn nói ưu đãi không hiện phụ đề** — chỉ có chữ 3D "xx%" / "freeship" + sticker.
- **Nhạc nền nghe rõ nhưng không lấn giọng:** `music.lufs` -21, `duck_threshold` 0.08, `duck_ratio` 1.5 (nhạc ≈12 dB dưới giọng khi nói, ≈9–10 dB ở khoảng nghỉ).

## Kết
- Chữ ưu đãi 3D lớn: "xx%" chữ xanh dương viền vàng dày + bóng đổ xanh đậm, góc trên trái; "freeship" chữ trắng viền xanh, bên phải dưới nó; nảy vào lần lượt, giữ đến hết. → `offer_texts`.
- Cảnh: sản phẩm đặt trên bàn / cầm bìa rõ nét.

## Âm thanh
- Giọng nữ miền Bắc, mẫu đọc khá nhanh (~4 chữ/giây). Theo góp ý của người dùng vẫn dùng +0% có nghỉ 0.45s giữa câu.
- **Nhạc (người dùng chọn: giống nhạc mẫu):** `music.style: "nhe-nhang"` — nhẹ nhàng ~70 BPM, Sib trưởng/Sol thứ (Gm–Eb–Bb–F), bass ngân dài, đàn phím điện; trống chổi nhẹ vào khi bắt đầu liệt kê nội dung (`drop`, mẫu ~14s). Nhạc ≈13 dB dưới giọng.

# Hook: cong-thuc-tan-bien – Công thức tan biến
Ảnh mẫu: `cong-thuc-tan-bien.png` · Đề xuất lần đầu cho TLH_13 · Trạng thái ⏳

**Ý tưởng:** cảnh cô giáo viết công thức lên bảng; nửa phải bảng mờ trắng dần như bị xóa khỏi trí nhớ, các dấu "?" đỏ hiện lên chỗ công thức biến mất. Hộp đỏ "CON HAY QUÊN CÔNG THỨC?", rồi ảnh bìa sổ + hộp vàng "SỔ TAY TOÁN – LÝ – HÓA".

**Hợp với câu mở đầu:** "hay quên công thức", "học trước quên sau", "nhớ không nổi".

**Diễn biến:** 0–1.4s lớp mờ trắng quét từ phải sang (fade) + "?" nảy 3 lần (pop, tiếng tick) → hộp đỏ khi đọc "quên công thức" → đọc "sổ tay": bìa sổ + hộp vàng nảy.

**Cảnh nền:** kho:lop-hoc_co-giao-viet-cong-thuc_khac_01 (cả clip).

**Kỹ thuật:** cần lớp mờ quét (thêm khóa phủ màu có mặt nạ mềm); "?" dùng `texts` đỏ; còn lại có sẵn. Lần đầu dùng ghi khóa json vào đây, đổi ✅.

- Biến thể 2 (TLH_15): `cong-thuc-tan-bien-2.png` – hộp xanh HỌC MỖI NGÀY trên bảng công thức mờ dần, dấu ? đỏ hiện, hộp đỏ LÀM BÀI LẠI QUÊN; hợp "học mỗi ngày nhưng làm bài lại quên".

- Biến thể 3 (TLH_22): `cong-thuc-tan-bien-3.png` – 5 công thức Toán/Lý/Hóa mờ dần quanh học sinh ngủ gật bên sách, hộp đỏ "SẮP THI… MÀ CÒN NHỚ GÌ?".

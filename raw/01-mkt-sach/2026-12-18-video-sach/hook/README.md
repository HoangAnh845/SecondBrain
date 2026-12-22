# Thư viện kiểu hook (0–5 giây đầu video)

Mỗi kiểu hook = 1 file `.md` (cách làm) + 1 ảnh `.png` cùng tên (khung hình mẫu). Ảnh tổng quan nằm trong `_tong-quan\`: `_tong-quan-5-kieu.png` (gợi ý cho TLH_11) `_tong-quan-5-kieu-2.png` (gợi ý cho TLH_10), `_tong-quan-TLH_12.png`, `_tong-quan-TLH_13.png`, `_tong-quan-TLH_14.png` xem nhiều kiểu cùng lúc.

**Cách dùng lại:** khi ra lệnh edit, ghi thêm dòng `Hook: <tên kiểu>`, ví dụ:
`/edit-video Edit video trong thư mục thuc-thi\TLH_12 … Hook: bieu-do-cot-tut`
Claude sẽ đọc file kiểu hook đó, thay chữ/số theo câu mở đầu của giọng đọc và đưa vào timeline để bạn duyệt. Không ghi thì Claude đề xuất 5 kiểu bằng ảnh hợp câu mở đầu (kiểu mới được lưu thêm vào đây).

| Tên kiểu (dùng để gọi) | Hợp với câu mở đầu dạng | Trạng thái |
|---|---|---|
| `bieu-do-cot-tut` | so sánh điểm/số liệu giữa các môn ("Toán 8 nhưng Lý Hóa 4–5") | ✅ dựng tự động (đã dùng TLH_11) |
| `bang-diem-3-mon` | nêu điểm từng môn, vấn đề "học lệch" | ⏳ cần dựng thêm lần đầu dùng |
| `chia-doi-man-hinh` | đối lập "giỏi môn này – yếu môn kia", trước – sau, chồng sách – 1 cuốn, quên – tra được (3 biến thể) | ✅ dựng tự động (đã dùng TLH_18) |
| `tin-nhan-phu-huynh` | nỗi lo của phụ huynh, câu hỏi "bố mẹ có đang…" | ⏳ cần dựng thêm lần đầu dùng |
| `dung-hinh-khoanh-do` | có cảnh bài kiểm tra/điểm số cụ thể để khoanh | ⏳ cần dựng thêm lần đầu dùng |
| `hanh-trinh-3-nam` | nhắc lớp 10 – 11 – 12, 3 năm THPT, dùng lâu dài, "mới lên lớp 10" (3 biến thể) | ✅ dựng tự động (đã dùng TLH_10) |
| `lat-so-lop` | đọc lần lượt các con số (lớp 10, 11, 12…) | ⏳ cần dựng thêm lần đầu dùng |
| `bo-me-co-biet-thuoc-do` | "bố mẹ có biết", kiến thức khổng lồ, nhiều sách | ⏳ cần dựng thêm lần đầu dùng |
| `truoc-sau-gat-chong-sach` | "thay vì…", 1 cuốn thay cho cả chồng sách | ⏳ cần dựng thêm lần đầu dùng |
| `mo-hop-qua` | "khoản đầu tư nhỏ", "món quà / công cụ học tập", lộ sản phẩm ngay | ✅ dựng tự động (đã dùng TLH_21) |
| `can-can-dau-tu` | bỏ ra ít – nhận nhiều, đầu tư nhỏ dùng lâu | ⏳ cần dựng thêm lần đầu dùng |
| `heo-dat-dau-tu` | "đầu tư nhỏ", tiết kiệm, đáng tiền | ✅ dựng tự động (đã dùng TLH_12) |
| `bong-bong-suy-nghi` | con hay quên / bối rối "là gì nhỉ?" khi làm bài | ⏳ cần dựng thêm lần đầu dùng |
| `cong-thuc-tan-bien` | quên công thức, học trước quên sau | ⏳ cần dựng thêm lần đầu dùng |
| `bang-canh-bao` | câu cảnh báo/nhắc phụ huynh "bố mẹ đừng bỏ qua" | ✅ dựng tự động (đã dùng TLH_13) |
| `bang-xep-hang-top-3` | Top N, xếp hạng, "3 điều / 3 món" | ✅ dựng tự động (đã dùng TLH_14) |
| `checklist-hanh-trang` | chuẩn bị / hành trang, "con đã đủ chưa" | ⏳ cần dựng thêm lần đầu dùng |
| `balo-xep-do` | hành trang, năm học mới, chuẩn bị đồ cho con | ⏳ cần dựng thêm lần đầu dùng |
| `lich-tuan-hoc-roi-quen` | "học mỗi ngày nhưng làm bài lại quên", chăm mà vẫn quên | ⏳ cần dựng thêm lần đầu dùng |
| `thanh-tim-kiem` | "phải lật / tìm mãi", kiến thức rải rác, tìm không thấy | ✅ dựng tự động (đã dùng TLH_15) |
| `bien-chi-duong` | "không biết bắt đầu từ đâu", nhiều môn/nhiều hướng | ✅ dựng tự động (đã dùng TLH_16) |
| `lich-dem-nguoc-ky-thi` | "càng gần kỳ thi", lớp 12, mùa thi tới gần | ⏳ cần dựng thêm lần đầu dùng |
| `mua-chu-de` | liệt kê nhiều chủ đề/chương, kiến thức dồn dập | ⏳ cần dựng thêm lần đầu dùng |
| `dong-ho-do-do-nang` | "thực sự nặng", áp lực tăng dần lớp này so lớp trước | ✅ dựng tự động (đã dùng TLH_17) |
| `bang-phan-cau-hoi` | câu hỏi tu từ "các em có… không?", bối cảnh thầy cô – lớp học | ⏳ cần dựng thêm lần đầu dùng |
| `den-pin-soi-tim` | "tìm đúng kiến thức/công thức", tìm trong đống vở/tài liệu | ✅ dựng tự động (thử ở TLH_18 bản 1, bản cuối đổi sang chia đôi) |
| `dong-ho-cat` | thời gian còn lại ngắn trước kỳ thi, "chỉ còn N ngày" | ✅ dựng tự động (đã dùng TLH_19) |
| `pin-thoi-gian-can` | thời gian sắp hết, gấp rút, "chỉ còn N ngày" | ⏳ cần dựng thêm lần đầu dùng |
| `cho-trong-ben-con` | bố mẹ không thể lúc nào cũng ở bên, con tự học một mình | ✅ dựng tự động (đã dùng TLH_20) |
| `danh-sach-khong-the` | "không thể… cũng không thể…", liệt kê việc không làm được | ⏳ cần dựng thêm lần đầu dùng |
| `thiep-giang-sinh` | dịp lễ tặng quà (Noel, Tết…), hỏi bố mẹ về món quà cho con | ⏳ cần dựng thêm lần đầu dùng |
| `the-qua-lua-chon` | so sánh các loại quà, "vui chốc lát hay có ích" | ⏳ cần dựng thêm lần đầu dùng |
| `giay-nho-lich-trinh` | liệt kê mốc sắp tới (thi học kỳ, Tết, tổng ôn), lịch học dày | ⏳ cần dựng thêm lần đầu dùng |
| `to-lich-xe` | "năm học sắp khép lại", cuối năm, mùa thi đang đến | ✅ dựng tự động (đã dùng TLH_22) |

Kiểu hook có sẵn từ trước trong các phong cách (không cần file riêng): 2 khối đỏ–vàng nảy (mặc định của skill), "Tuyệt chiêu" chữ cam phát sáng (vlog-goc-hoc-tap-tuyet-chieu), chữ trắng phát sáng + vệt sáng (hook-phat-sang-canh-dai).

**Quy tắc chung cho mọi kiểu:**
- Chỉ dùng con số, điểm số có trong lời đọc; không tự đặt số, không hứa điểm (theo mục "Không được nói" của hồ sơ sản phẩm).
- Chữ và chuyển động bám đúng giây của từ trong giọng đọc; hook dài bằng câu mở đầu (thường 3–5 giây).
- Cảnh nền lấy từ kho cảnh (bài kiểm tra, học sinh buồn, phụ huynh…), làm tối 0.5 để chữ nổi.
- Thêm kiểu mới: thêm 1 cặp `.md` + `.png` vào thư mục này và 1 dòng vào bảng trên.
- `_cong-cu\ve-anh-mau-hook.py`, `_cong-cu\ve-hook-TLH_10.py`, `_cong-cu\ve-hook-TLH_12.py`, `_cong-cu\ve-hook-TLH_13.py`, `_cong-cu\ve-hook-TLH_14.py` (khung do-hoa-giai-thich-nen-xanh-tim): script vẽ lại ảnh mẫu (Claude dùng khi cần đổi chữ/cảnh).

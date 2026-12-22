# Log — Nhật ký wiki

> Append-only. Mục mới thêm ở **cuối file**. Không sửa mục cũ.
> Định dạng: `## [YYYY-MM-DD] <setup|ingest|query|lint|schema|maintenance> | <Tiêu đề>`

## [2026-12-18] setup | Khởi tạo Bộ não thứ 2
- Tạo: `CLAUDE.md` (schema v1.0), `GUIDE.md`, `index.md`, `log.md`, `templates/` (7 mẫu), `.obsidian/` (attachment → `raw/assets`)
- Cây thư mục: `raw/{inbox,01-mkt-sach,02-he-thong-ai,03-giao-thoa,assets}`, `wiki/{01-mkt-sach,02-he-thong-ai,03-giao-thoa,sources,entities,queries}`
- Tạo hub: [[hub-mkt-sach]], [[hub-he-thong-ai]], [[hub-giao-thoa]]
- Tạo 12 topic stub theo sơ đồ 3 nhánh
- Ghi chú: chế độ ingest mặc định = từng nguồn, có thảo luận

## [2026-12-18] ingest | Wiki LLM — mô hình xây dựng cơ sở tri thức cá nhân bằng LLM
- Nguồn: `raw/02-he-thong-ai/2026-12-18-llm-wiki.md` (dán trực tiếp từ chat)
- Tạo: [[src-2026-12-18-llm-wiki]], [[llm-wiki]], [[rag]], [[memex]], [[obsidian]], [[qmd]], [[gt-llm-wiki-cho-mkt-sach]]
- Cập nhật: [[ai-agents]], [[workflow]], [[prompt-engineering]], [[quan-tri-du-lieu]], [[nhan-ban-quy-trinh]] (stub → draft), [[hub-he-thong-ai]], [[hub-giao-thoa]], [[hub-mkt-sach]], `index.md`
- Mâu thuẫn: không có (nguồn đầu tiên)
- Ghi chú: tác giả chưa xác minh (#can-xac-minh). Trang giao thoa hoàn toàn là suy luận — cần nguồn MKT thực tế.

## [2026-12-18] ingest | Bộ nghiên cứu Sổ tay TLH (5 file) + 5 thư viện content quảng cáo
- Nguồn (copy vào `raw/01-mkt-sach/`, bản gốc giữ nguyên tại `D:\New folder\` và `D:\CôngTy\...\Sản phẩm\`):
  - `2026-12-18-tlh-nghien-cuu-san-pham.docx`, `-tlh-chat-loc-content.docx`, `-tlh-15-content-angle.docx`, `-tlh-nghien-cuu-tep-khach-hang.pdf`, `-tlh-lich-toan-ly-hoa.pdf`
  - `2026-12-18-content-so-tay-tlh.pdf`, `-content-gieo-mam.pdf`, `-content-phu-nu-thong-minh.pdf`, `-content-tai-sinh.pdf`, `-content-ban-do-dia-ly.pdf`
- Thảo luận: người dùng xác nhận z1/z2/WIN = bài thắng, "ra số" = ra đơn, utm = mã theo dõi từng bài; nhấn mạnh **SOP nghiên cứu SP**, **thư viện hook & công thức**, **thư viện prompt AI**; thư viện content đọc ở mức **lấy mẫu + bài WIN**.
- Tạo (10 source): [[src-2026-12-18-tlh-nghien-cuu-san-pham]], [[src-2026-12-18-tlh-chat-loc-content]], [[src-2026-12-18-tlh-15-content-angle]], [[src-2026-12-18-tlh-nghien-cuu-tep-khach-hang]], [[src-2026-12-18-tlh-ruot-sach]], [[src-2026-12-18-content-so-tay-tlh]], [[src-2026-12-18-content-gieo-mam]], [[src-2026-12-18-content-phu-nu-thong-minh]], [[src-2026-12-18-content-tai-sinh]], [[src-2026-12-18-content-ban-do-dia-ly]]
- Tạo (concept): [[quy-trinh-nghien-cuu-san-pham]], [[product-truth]], [[pain-point]], [[customer-insight]], [[buying-trigger]], [[objection]], [[content-angle]], [[cham-diem-tep-khach-hang]], [[thu-vien-hook]], [[cong-thuc-content]], [[cau-truc-uu-dai]], [[nguyen-tac-claim-quang-cao]], [[thu-vien-prompt-content]], [[gt-quy-trinh-san-xuat-content-bang-ai]]
- Tạo (entity): [[so-tay-cong-thuc-tlh]], [[gieo-mam-nhan-cach]], [[phu-nu-thong-minh]], [[tai-sinh]], [[ban-do-dia-ly-tre-em]], [[hanh-phuc-360]], [[rosan-group]], [[dinh-doan]]
- Cập nhật: 6 topic MKT (stub → draft), [[prompt-engineering]], [[nhan-ban-quy-trinh]], [[gt-llm-wiki-cho-mkt-sach]], 3 hub, `index.md`
- Mâu thuẫn: (1) số liệu không nguồn trong bài WIN vs quy tắc claim; (2) content TLH còn "lịch để bàn", "10 giây", "giải quyết hoàn toàn"; (3) "63 tỉnh thành" lỗi thời; (4) giá bản đồ 199K vs 9K9 → [[nguyen-tac-claim-quang-cao]] chờ người dùng phán quyết.
- Nguồn nên tìm: "Ma trận video" (PDF 13 trang), kết quả test đợt 1 TLH, báo cáo Ads Manager, nghiên cứu đối thủ.

## [2026-12-18] maintenance | Phán quyết chuẩn claim quảng cáo: "Cho phép nếu WIN"
- Quyết định của người dùng: claim/số liệu không nguồn **được tái dùng nếu đã nằm trong bài WIN/z1/"ra số"**; claim mới vẫn theo quy tắc chặt; sai sự thật kiểm chứng được (vd. "63 tỉnh thành") và sai định vị ("lịch để bàn") vẫn phải sửa.
- Cập nhật: [[nguyen-tac-claim-quang-cao]] (gỡ tag `mau-thuan`, thêm mục Quyết định + rủi ro), [[thu-vien-hook]], [[thu-vien-prompt-content]], [[gt-quy-trinh-san-xuat-content-bang-ai]], [[hub-mkt-sach]], [[content-marketing]], `index.md`
- Ghi chú: cần dữ liệu A/B (claim có số vs tiết chế) để kiểm chứng lại quyết định.

## [2026-12-18] schema | v1.1 — topic Video ngắn, tag mkt/video, quy tắc nguồn sự thật ngoài vault
- Người dùng duyệt qua lựa chọn "Ingest + nối skill". Chi tiết ở mục 14 của `CLAUDE.md`.

## [2026-12-18] ingest | Kiến thức 2 skill dựng video + Product Marketing Context TLH
- Nguồn: [[src-2026-12-18-video-sach-skill]] (95 file .md, snapshot thư mục) · [[src-2026-12-18-ai-thuc-chien-skill]] (24 file .md) · [[src-2026-12-18-vietbooks-tlh-product-marketing]] (v11)
- Tạo: [[video-ngan]], [[thu-vien-hook-video]], [[phong-cach-dung-video]], [[gt-skill-video-va-second-brain]], [[viet-books]], [[ai-thuc-chien]] + 3 trang source
- Cập nhật: [[so-tay-cong-thuc-tlh]] (giá 169/249/349K, gáy lò xo, đủ 3 bộ SGK), [[nguyen-tac-claim-quang-cao]], [[gt-quy-trinh-san-xuat-content-bang-ai]], [[src-2026-12-18-content-so-tay-tlh]], [[thu-vien-hook]], [[cong-thuc-content]], [[content-marketing]], [[facebook-ads]], [[nhan-ban-quy-trinh]], [[workflow]], 3 hub, `index.md`
- Gỡ mâu thuẫn: "lịch để bàn" là mô tả đúng (sổ gáy lò xo dựng đứng), không phải định vị sai.
- Mâu thuẫn mới: Words to avoid của TLH cấm số không nguồn ↔ quyết định "Cho phép nếu WIN" → tạm áp dụng quy tắc riêng sản phẩm thắng; chờ người dùng.
- Nối skill: thêm mục "Bộ não thứ 2" vào `CLAUDE.md` của 2 dự án video; tạo `raw/inbox/video-ket-qua.md` để skill ghi kết quả.

## [2026-12-18] schema | v1.2 — "WIN thắng mọi nơi"
- Quyết định của người dùng: quy tắc "Cho phép nếu WIN" ghi đè danh sách từ cấm riêng của từng sản phẩm (kể cả Words to avoid của TLH).
- Cập nhật: `CLAUDE.md` (quy tắc định tuyến 6 + mục 14), [[nguyen-tac-claim-quang-cao]] (gỡ tag `mau-thuan`), [[hub-mkt-sach]], [[src-2026-12-18-vietbooks-tlh-product-marketing]], `index.md`; `CLAUDE.md` của dự án video sách.
- Chưa sửa: `product-marketing.md` (nằm ngoài vault).
- Bổ sung: người dùng chọn giữ nguyên `product-marketing.md`; ghi chú phạm vi áp dụng vào [[nguyen-tac-claim-quang-cao]].

## [2026-12-18] schema | v1.3 — Viết content thô trong Obsidian + lệnh `học content`
- Tạo `raw/content/` (README), template `templates/content-tho.md`, trang [[kho-y-tuong-content]]; schema mục 7b + 2 lệnh nhanh; ngoại lệ ghi ô `da-hoc`.
- Obsidian: ghi chú mới mặc định vào `raw/content/`; phím `Alt+T` chèn template; ẩn 2 thư mục snapshot skill khỏi Obsidian; Graph view lọc `-path:raw -path:templates`.
- Cập nhật: [[hub-mkt-sach]], [[content-marketing]], `GUIDE.md`, `index.md`.

## [2026-12-18] maintenance | Phím tắt Obsidian
- Gán phím: Alt+T template · Alt+D ngày · Alt+F hiện trong cây · Alt+L graph trang · Alt+B đánh dấu · Alt+O outline · Alt+K backlinks; bật lệnh `/`; 6 trang đánh dấu. Bảng phím tắt trong `GUIDE.md`.

## [2026-12-19] hoc-content | Sổ tay công thức Toán Lý Hóa (2 bài + 2 prompt)
- Nguồn: `raw/content/Sổ tay công thức Toán Lý Hóa.md` (da-hoc: 2026-12-19)
- Cập nhật: [[kho-y-tuong-content]] (4 dòng, quy tắc của người dùng, xu hướng, khoảng trống), [[thu-vien-prompt-content]] (biến thể P2, mạch 11 nhịp cho P6), `index.md`
- Claim cần xem: "bứt phá", "hổng" (#132 bản 2); cách dùng "che công thức tự nhớ" chưa có trong product-marketing; lỗi gõ #132 bản 1.
- Ghi chú: chưa có bài WIN/kết quả nên chưa thêm vào thư viện hook.

## [2026-12-19] hoc-content | Content Toán Lý Hóa Đang WIn (4 bài WIN)
- Nguồn: `raw/content/Content Toán Lý Hóa Đang WIn.md` — bị bỏ sót ở lần học trước vì Claude không quét lại thư mục; thêm frontmatter chỉ chứa `da-hoc: 2026-12-19`.
- Cập nhật: [[kho-y-tuong-content]] (4 dòng WIN, viết lại xu hướng: 5 điểm chung của bài WIN), [[thu-vien-hook]] (3 ví dụ 🏆), [[cong-thuc-content]] (3 kỹ thuật 🏆), [[cham-diem-tep-khach-hang]] (bằng chứng T4 lớp 10), [[nguyen-tac-claim-quang-cao]] (claim điểm số đã WIN), `index.md`
- Chờ người dùng: tạo nhóm hook mới "[Giá] mua được gì cho [người dùng]?" (WIN 2)?
- Bổ sung: người dùng chọn xếp WIN 2 vào nhóm hook có sẵn → nhóm 3 "Câu hỏi phản biện", thêm biến thể "đáng tiền" vào [[thu-vien-hook]].

## [2026-12-21] maintenance | Quy tắc viết TLH: không mô tả "gáy lò xo"
- Quyết định của người dùng: content Sổ tay Toán – Lý – Hóa không mô tả sổ là "gáy lò xo".
- Cập nhật: [[kho-y-tuong-content]] (quy tắc viết), [[so-tay-cong-thuc-tlh]] (ghi chú ở dòng Hình dạng); `CLAUDE.md` của dự án video sách.
- Chưa sửa: `product-marketing.md` (mục Naming, Hình dạng vẫn có "gáy lò xo").
- Bổ sung: người dùng duyệt sửa `product-marketing.md` → lên **v12** (Naming, Words to avoid, ghi chú Hình dạng, Learnings, Changelog). Bản v11 sao lưu tạm tại `%TEMP%\product-marketing.v11.bak.md`.

## [2026-12-22] hoc-content | TLH #135, #136 · 4 bài WIN cũ bị bỏ · Tiếng Anh THCS (mới)
- Nguồn: `raw/content/Sổ tay công thức Toán Lý Hóa.md` (học lại), `raw/content/Content TLH Test Ko win nữa bỏ đi.md` (đổi tên từ "Content Toán Lý Hóa Đang WIn"), `raw/content/Sổ tay công thức tiếng anh THCS ( Đang Test ).md` + 4 PDF trong `raw/assets/`
- Tạo: [[so-tay-ngu-phap-tieng-anh-thcs]]
- Cập nhật: [[kho-y-tuong-content]] (3 dòng mới, 4 bài WIN → bo, viết lại xu hướng), [[thu-vien-hook]] và [[cong-thuc-content]] (🏆 → ⏹), [[nguyen-tac-claim-quang-cao]] (4 bài hết quyền tái dùng claim tự động), [[cham-diem-tep-khach-hang]], [[viet-books]], [[hub-mkt-sach]], `index.md`
- Bỏ qua: `Linh Tinh.md` (trống).
- Cần xem: #136 còn "Gáy lò xo"; bản ads #135 còn "Đoạn nối: []" và câu bỏ dở; TLH 27 trong `raw/inbox/video-ket-qua.md` khác nội dung #136 và dùng hook WIN 4 cũ.
- Chưa làm: ingest 4 PDF Tiếng Anh thành trang nguồn; ingest `raw/inbox/video-ket-qua.md`.

## [2026-12-22] ingest | Bộ 4 PDF Sổ tay Ngữ pháp Tiếng Anh THCS
- Nguồn: 4 PDF trong `raw/assets/` (giữ nguyên vị trí vì được nhúng trong `raw/content/Sổ tay công thức tiếng anh THCS ( Đang Test ).md`)
- Tạo: [[src-2026-12-22-tieng-anh-thcs-nghien-cuu-san-pham]], [[src-2026-12-22-tieng-anh-thcs-y-tuong-content]], [[src-2026-12-22-tieng-anh-thcs-outline]], [[src-2026-12-22-tieng-anh-thcs-ruot-sach]]
- Cập nhật: [[so-tay-ngu-phap-tieng-anh-thcs]], [[nghien-cuu-thi-truong]] (bảng đối thủ), [[khach-hang]], [[customer-insight]], [[pain-point]], [[objection]], [[buying-trigger]], [[content-angle]], [[thu-vien-hook]], [[quy-trinh-nghien-cuu-san-pham]], [[hub-mkt-sach]], `index.md`
- Mâu thuẫn: outline hứa bài luyện/đề/đáp án, bản test không có → content theo bản test.
- Ghi chú: người dùng chọn "Ingest 4 PDF" sau khi đã xem tóm tắt ở lần `học content` cùng ngày nên bỏ bước thảo luận. Số liệu thi cử và giá đối thủ chưa mở lại link gốc.

## [2026-12-22] maintenance | Tiếng Anh THCS: chốt bản in là sổ tra cứu thuần
- Quyết định của người dùng: không thêm bài luyện, đề hay đáp án.
- Cập nhật: [[so-tay-ngu-phap-tieng-anh-thcs]], [[src-2026-12-22-tieng-anh-thcs-outline]] (mâu thuẫn outline ↔ bản test đã phán quyết), [[src-2026-12-22-tieng-anh-thcs-y-tuong-content]]
- Còn mở: giá, người biên soạn, giáo viên soát, chữ trên bìa.

## [2026-12-22] maintenance | TLH.md chứa trực tiếp thông tin sản phẩm
- Yêu cầu của người dùng: bỏ dòng trỏ nguồn `product-marketing.md` trong `D:\CôngTy\Calude Edit\Video\san-pham\TLH.md`, đưa nội dung (v12, trừ Changelog) vào thẳng file.
- Cập nhật: [[gt-skill-video-va-second-brain]]
- Chưa sửa: `product-marketing.md` (giữ nguyên); `CLAUDE.md` của vault, `CLAUDE.md` và skill của dự án video vẫn ghi `product-marketing.md` là nguồn duy nhất.

## [2026-12-22] schema | v1.4: nguồn sự thật sản phẩm chuyển sang `san-pham/TLH.md`
- Người dùng duyệt: skill dựng video và SecondBrain đọc thẳng `D:\CôngTy\Calude Edit\Video\san-pham\TLH.md`, không qua `product-marketing.md`.
- Cập nhật: `CLAUDE.md` (quy tắc 6, mục 7b, mục 14), [[so-tay-cong-thuc-tlh]], [[nguyen-tac-claim-quang-cao]], [[video-ngan]], [[hub-mkt-sach]], [[gt-quy-trinh-san-xuat-content-bang-ai]], [[gt-skill-video-va-second-brain]], [[src-2026-12-18-vietbooks-tlh-product-marketing]], `index.md`; ngoài vault: `CLAUDE.md` và 2 bản `SKILL.md` của dự án video.
- Chưa sửa: `Prompt.md` (do người dùng viết) vẫn nhắc `product-marketing.md`; các skill marketing trong `D:\MKT-BOOKS\Skill_` vẫn đọc file cũ.

## [2026-12-22] maintenance | Prompt.md đọc hồ sơ sản phẩm `san-pham`
- Người dùng duyệt: 4 chỗ nhắc `product-marketing.md` trong `Prompt.md` đổi sang `D:\CôngTy\Calude Edit\Video\san-pham\<mã>.md` (TLH: `TLH.md`).

## [2026-12-22] maintenance | Hồ sơ sản phẩm TA-THCS.md
- Người dùng yêu cầu tạo hồ sơ Tiếng Anh THCS cùng cấu trúc `TLH.md`: `D:\CôngTy\Calude Edit\Video\san-pham\TA-THCS.md`
- Nguồn: 4 trang nguồn Tiếng Anh THCS + PDF gốc, ảnh trong `D:\CôngTy\Sổ tay Tiếng Anh - THCS\Langdipage`
- Cập nhật: [[so-tay-ngu-phap-tieng-anh-thcs]] (nguồn sự thật, hình dạng lịch để bàn)
- Còn trống: giá, ưu đãi, người biên soạn, NXB/ISBN, link landing. Cần xem: 6 feedback và cảnh "điểm 10" trên ảnh landing.

## [2026-12-22] maintenance | Giá Sổ tay Tiếng Anh THCS
- Người dùng báo: 169.000đ, giá gốc 260.000đ, giảm 35% (ảnh banner).
- Cập nhật: `san-pham\TA-THCS.md` (giá, câu kêu gọi, chữ cảnh cuối, objection về giá), [[so-tay-ngu-phap-tieng-anh-thcs]]
- Còn thiếu: combo, phí vận chuyển, ngày kết thúc ưu đãi.

## [2026-12-22] maintenance | Tiếng Anh THCS có freeship
- Người dùng báo: miễn phí vận chuyển.
- Cập nhật: `san-pham\TA-THCS.md`, [[so-tay-ngu-phap-tieng-anh-thcs]]

## [2026-12-22] ingest | 2 tài liệu content: quảng cáo ngàn đơn + bán hàng bằng câu chuyện
- Nguồn: `raw/01-mkt-sach/2026-12-22-content-quang-cao-ngan-don.pdf` (Hưng Lê, 53 slide), `raw/01-mkt-sach/2026-12-22-ban-hang-bang-cau-chuyen.pdf` (21 slide, không ghi tác giả)
- Tạo: [[src-2026-12-22-content-quang-cao-ngan-don]], [[src-2026-12-22-ban-hang-bang-cau-chuyen]], [[dang-content-quang-cao]], [[ke-chuyen-ban-hang]]
- Cập nhật: [[cong-thuc-content]] (khung nền A-B-C), [[thu-vien-hook]] (cách viết tiêu đề), [[content-marketing]], [[content-angle]], [[facebook-ads]], [[video-ngan]], [[cau-truc-uu-dai]], [[nguyen-tac-claim-quang-cao]], [[thu-vien-prompt-content]], [[dinh-doan]], [[hub-mkt-sach]], `index.md`
- Quyết định của người dùng: nhấn 8 dạng content, viết tiêu đề + A-B-C, kể chuyện; mẫu dọa mạnh/số người mua/khan hiếm chỉ học khuôn, không tính là WIN.
- Mâu thuẫn: độ dài video 12–25s (nguồn mới) ↔ 40–90s (dây chuyền hiện tại), đánh dấu ở [[video-ngan]], cần test.
- Ghi chú: case bán giá cao hơn thị trường chỉ ghi ở trang nguồn. `raw/inbox/video-ket-qua.md` chưa xử lý.

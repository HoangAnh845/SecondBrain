---
title: "Quy trình sản xuất content bán sách bằng AI"
type: synthesis
domain: giao-thoa
tags: [giao-thoa, mkt/content, ai/prompt, ai/workflow, ai/sop]
status: draft
created: 2026-12-18
updated: 2026-12-22
sources: ["[[src-2026-12-18-tlh-nghien-cuu-tep-khach-hang]]", "[[src-2026-12-18-content-so-tay-tlh]]", "[[src-2026-12-18-content-gieo-mam]]", "[[src-2026-12-18-content-tai-sinh]]"]
aliases: ["AI content pipeline"]
---

# Quy trình sản xuất content bán sách bằng AI

↑ Hub: [[hub-giao-thoa]] · Nối: [[quy-trinh-nghien-cuu-san-pham]] × [[thu-vien-prompt-content]] × [[facebook-ads]]

## Luận điểm
Các tài liệu cho thấy một **dây chuyền đã vận hành thực tế**: nghiên cứu (có AI hỗ trợ) → prompt chuẩn hoá → bài/kịch bản → gắn UTM → đo ra đơn → gom bài WIN → nhân biến thể. Điểm nghẽn hiện tại không nằm ở khâu viết, mà ở **chất lượng input** và **vòng phản hồi**.

## Dây chuyền (theo nguồn)
| Khâu | Con người | AI | Nguồn |
|---|---|---|---|
| 1. Nghiên cứu SP & khách | Cung cấp ruột sách, duyệt nhận định | Soạn nghiên cứu theo [[quy-trinh-nghien-cuu-san-pham]], gắn [TL]/[NĐ]/[GT] | [[src-2026-12-18-tlh-nghien-cuu-tep-khach-hang]] |
| 2. Chọn KEY/angle | Chọn từ [[content-angle]] | — | idem |
| 3. Viết | Điền KEY, hook, bài mẫu | P1–P6 trong [[thu-vien-prompt-content]] | [[src-2026-12-18-content-so-tay-tlh]] |
| 4. Tài nguyên video | Dựng | Từ khoá Douyin, nhạc, tạo ảnh 9:16 | [[src-2026-12-18-content-gieo-mam]] |
| 5. Đăng & đo | Gắn UTM `hoanganh<id>` | — | [[src-2026-12-18-content-tai-sinh]] |
| 6. Phản hồi | Ghi nhãn "ra số ổn định / đắt", gom `z1/WIN` | — | idem |

> [!note] Suy luận — chỗ cần cải thiện
> 1. **Vòng phản hồi chưa quay về khâu 1–3:** nhãn WIN nằm rải trong Notion, chưa thành dữ liệu để chọn hook/khung. Wiki này có thể giữ bảng "bài → hook nhóm nào → khung nào → kết quả" (xem [[gt-llm-wiki-cho-mkt-sach]]).
> 2. **Ràng buộc claim:** đã có quyết định 2026-12-18 "cho phép nếu WIN" → mọi prompt cần kèm (a) danh sách claim cấm cho content mới, (b) danh sách claim được phép lấy từ bài WIN ([[nguyen-tac-claim-quang-cao]]).
> 3. **Nguồn sự thật về sản phẩm:** ✅ đã có — từ 2026-12-22 là `san-pham/TLH.md` của dự án video (chép từ [[src-2026-12-18-vietbooks-tlh-product-marketing]]); wiki chép lại ở [[so-tay-cong-thuc-tlh]]. (Trước đây trang này coi "lịch để bàn" là định vị cũ — đã xác nhận đó là mô tả đúng hình thức.)
> 4. Dây chuyền này là ứng viên tự nhiên để đóng gói thành agent workflow ([[ai-agents]], [[workflow]]).

## Rủi ro
- Persona người thật (tác giả) chỉ dùng khi có đồng ý.
- AI dễ "bịa bối cảnh" — prompt hiện đã có ràng buộc, cần giữ.

## Nguồn
[[src-2026-12-18-tlh-nghien-cuu-tep-khach-hang]] · [[src-2026-12-18-content-so-tay-tlh]] · [[src-2026-12-18-content-gieo-mam]] · [[src-2026-12-18-content-tai-sinh]]

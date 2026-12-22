---
title: "Prompt Engineering"
type: topic
domain: he-thong-ai
tags: [ai/prompt]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: ["[[src-2026-12-18-llm-wiki]]", "[[src-2026-12-18-content-so-tay-tlh]]", "[[src-2026-12-18-content-gieo-mam]]", "[[src-2026-12-18-content-tai-sinh]]"]
aliases: []
---

# Prompt Engineering

↑ Hub: [[hub-he-thong-ai]]

## Định nghĩa
Thiết kế chỉ dẫn (prompt, system prompt, file schema) để LLM cho ra hành vi và đầu ra mong muốn một cách ổn định.

## Tổng hợp hiện tại
- **Schema file là prompt bền vững:** `CLAUDE.md` / `AGENTS.md` được agent đọc mỗi phiên, quy định cấu trúc, quy ước và quy trình — "tệp cấu hình quan trọng" biến LLM thành người bảo trì có kỷ luật ([[src-2026-12-18-llm-wiki]]).
- Schema **tiến hoá cùng người dùng** theo thời gian, khi phát hiện điều gì hiệu quả trong lĩnh vực của mình ([[src-2026-12-18-llm-wiki]]).
- "Idea file" là một dạng prompt cấp cao: truyền đạt *mô hình*, để agent tự xây chi tiết cùng người dùng ([[src-2026-12-18-llm-wiki]]).

- **Prompt viết content thực chiến** (5 thư viện MKT) — khuôn chuẩn hoá ở [[thu-vien-prompt-content]]. Các kỹ thuật lặp lại ([[src-2026-12-18-content-so-tay-tlh]], [[src-2026-12-18-content-gieo-mam]], [[src-2026-12-18-content-tai-sinh]]):
  - **Vai chuyên môn cụ thể** ("Senior Direct Response Copywriter cho sản phẩm giáo dục VN"; persona tác giả thật).
  - **Ràng buộc chống bịa:** không thêm bối cảnh, pain, tính năng, số liệu, ưu đãi không có trong input — vấn đề phổ biến nhất khi AI viết ads.
  - **Học cấu trúc từ bài mẫu, không copy câu chữ:** bắt AI bóc tách logic thuyết phục trước rồi mới viết.
  - **Ví dụ tốt/yếu** ngay trong prompt (few-shot tương phản).
  - **Đặt tên prompt như biến** (`KỊCH_BẢN_GPT`, `CHUYỂN_ĐỔI`) để tái dùng.
  - **Cho AI hỏi lại** trước khi viết.

## Nguyên tắc / khung làm việc
> [!note] Suy luận
> Một schema tốt thường có: vai trò · phạm vi · cấu trúc thư mục · quy ước đặt tên · định dạng trang · quy trình từng bước · điều cấm · changelog. (Đây là cách `CLAUDE.md` của vault này được tổ chức.)

## Liên kết
[[ai-agents]] · [[nhan-ban-quy-trinh]] · [[llm-wiki]] · [[thu-vien-prompt-content]]

## Câu hỏi mở
- Prompt nào cho output tốt nhất? Chưa có so sánh có kiểm soát giữa các phiên bản prompt.

---
title: "Wiki LLM — mô hình xây dựng cơ sở tri thức cá nhân bằng LLM"
type: source
domain: he-thong-ai
tags: [ai/agents, ai/data, ai/sop, giao-thoa]
status: stable
created: 2026-12-18
updated: 2026-12-18
author: "Không ghi trong bản dán — nhiều khả năng là 'idea file' LLM Wiki của Andrej Karpathy"
url: ""
raw: "raw/02-he-thong-ai/2026-12-18-llm-wiki.md"
sources: []
aliases: ["LLM Wiki idea file"]
---

# Wiki LLM — mô hình xây dựng cơ sở tri thức cá nhân bằng LLM

**Loại:** idea file (bản dịch tiếng Việt) · **Tác giả:** chưa xác minh #can-xac-minh · **Ngày thu thập:** 2026-12-18
**Nguồn gốc:** `raw/02-he-thong-ai/2026-12-18-llm-wiki.md`

## TL;DR
Thay vì để LLM tìm lại kiến thức từ tài liệu thô mỗi lần hỏi (kiểu [[rag|RAG]]), hãy để LLM **xây và bảo trì một wiki markdown liên kết** nằm giữa người dùng và nguồn thô. Kiến thức được biên soạn một lần, cập nhật liên tục và tích luỹ theo thời gian. Người chọn nguồn và đặt câu hỏi; LLM lo toàn bộ phần "ghi chép sổ sách".

## Key takeaways
1. **Tích luỹ > truy xuất lại.** RAG không tích luỹ gì; [[llm-wiki|LLM Wiki]] là một sản phẩm bền vững, giàu lên sau mỗi nguồn và mỗi câu hỏi.
2. **Ba lớp:** nguồn thô (bất biến) → wiki (LLM sở hữu) → schema (CLAUDE.md/AGENTS.md — biến LLM thành người bảo trì có kỷ luật). Xem [[quan-tri-du-lieu]].
3. **Ba thao tác:** Ingest (1 nguồn có thể chạm 10–15 trang), Query (câu trả lời hay được lưu lại thành trang mới), Lint (kiểm tra mâu thuẫn, trang mồ côi, khoảng trống). Xem [[workflow]].
4. **Hai file điều hướng:** `index.md` (theo nội dung, đọc đầu tiên khi query) và `log.md` (append-only, tiền tố `## [ngày] op | tiêu đề` để grep). Index đủ dùng ở quy mô ~100 nguồn / vài trăm trang, chưa cần embedding.
5. **Schema là tài sản cốt lõi** — được người và LLM cùng tiến hoá; chính nó quyết định chất lượng hành vi của agent. Xem [[prompt-engineering]], [[nhan-ban-quy-trinh]].
6. **Phân vai:** người = chọn lọc nguồn, định hướng, đặt câu hỏi, suy ngẫm; LLM = tóm tắt, đối chiếu, liên kết, bảo trì. Lý do mô hình hiệu quả: chi phí bảo trì — thứ khiến con người bỏ wiki — gần bằng 0 với LLM. Xem [[ai-agents]].
7. **Bộ công cụ gợi ý:** [[obsidian|Obsidian]] làm "IDE" (graph view, Web Clipper, Dataview, Marp), Git để quản lý phiên bản, [[qmd]] làm công cụ tìm kiếm khi wiki lớn.

## Trích dẫn đáng nhớ
> "Obsidian là môi trường phát triển tích hợp (IDE); LLM là lập trình viên; wiki là mã nguồn."

## Trang bị ảnh hưởng
- Tạo mới: [[llm-wiki]], [[rag]], [[memex]], [[obsidian]], [[qmd]], [[gt-llm-wiki-cho-mkt-sach]]
- Cập nhật: [[ai-agents]], [[workflow]], [[prompt-engineering]], [[quan-tri-du-lieu]], [[nhan-ban-quy-trinh]], [[hub-he-thong-ai]], [[hub-giao-thoa]], [[hub-mkt-sach]]

## Mâu thuẫn / khác biệt với wiki hiện có
- Không có (đây là nguồn đầu tiên).

## Câu hỏi mở & nguồn nên tìm thêm
- Xác minh tác giả & bản gốc tiếng Anh của idea file.
- Ở quy mô nào thì `index.md` không còn đủ và cần [[qmd]]/RAG? Cần số liệu thực tế.
- Case study áp dụng LLM Wiki cho đội marketing / phân tích cạnh tranh (bổ trợ cho [[gt-llm-wiki-cho-mkt-sach]]).

---
title: "RAG (Retrieval-Augmented Generation)"
type: concept
domain: he-thong-ai
tags: [ai/data]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: ["[[src-2026-12-18-llm-wiki]]"]
aliases: ["Retrieval-Augmented Generation", "truy xuất tăng cường"]
---

# RAG (Retrieval-Augmented Generation)

↑ Hub: [[hub-he-thong-ai]] · Topic: [[quan-tri-du-lieu]]

## Định nghĩa
Cách dùng LLM với tài liệu: tải tài liệu lên, lúc truy vấn hệ thống truy xuất các đoạn liên quan rồi LLM sinh câu trả lời. Ví dụ được nêu: NotebookLM, upload file vào ChatGPT ([[src-2026-12-18-llm-wiki]]).

## Giải thích
- **Điểm yếu chính:** không tích luỹ — mỗi câu hỏi LLM phải tìm và ghép lại từ đầu; câu hỏi cần tổng hợp nhiều tài liệu càng tốn công ([[src-2026-12-18-llm-wiki]]).
- **Đối lập với** [[llm-wiki]], nơi tri thức được biên soạn trước và cập nhật liên tục.

> [!note] Suy luận
> RAG và LLM Wiki không loại trừ nhau: khi wiki vượt quy mô mà `index.md` xử lý được, có thể dùng tìm kiếm lai (như [[qmd]]) *trên chính các trang wiki* — tức RAG trên tri thức đã được biên soạn.

## Liên quan
[[llm-wiki]] · [[qmd]] · [[quan-tri-du-lieu]]

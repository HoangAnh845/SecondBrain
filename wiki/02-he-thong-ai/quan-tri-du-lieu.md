---
title: "Quản trị dữ liệu"
type: topic
domain: he-thong-ai
tags: [ai/data]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: ["[[src-2026-12-18-llm-wiki]]"]
aliases: []
---

# Quản trị dữ liệu

↑ Hub: [[hub-he-thong-ai]]

## Định nghĩa
Cách thu thập, tổ chức, lưu trữ, bảo vệ và khai thác dữ liệu/tri thức để luôn tin cậy và dùng được.

## Tổng hợp hiện tại
Nguyên tắc rút ra từ [[llm-wiki]] ([[src-2026-12-18-llm-wiki]]):
- **Tách nguồn sự thật khỏi lớp tổng hợp:** nguồn thô bất biến; lớp wiki có thể viết lại bất cứ lúc nào mà không mất gốc.
- **Hai trục điều hướng:** theo nội dung (`index.md`) và theo thời gian (`log.md`, append-only, tiền tố chuẩn để máy đọc được).
- **Metadata có cấu trúc:** YAML frontmatter (tag, ngày, số nguồn) → truy vấn được bằng Dataview.
- **Quản lý phiên bản:** wiki là một repo Git.
- **Ảnh lưu cục bộ** thay vì URL dễ chết.
- **Quy mô:** index đủ cho ~100 nguồn / vài trăm trang; lớn hơn thì cần công cụ tìm kiếm như [[qmd]] — không cần hạ tầng [[rag|RAG]] embedding từ đầu.

## Liên kết
[[llm-wiki]] · [[rag]] · [[qmd]] · [[obsidian]] · [[automation]]

## Câu hỏi mở
- Chuẩn ẩn danh dữ liệu khách hàng khi đưa vào wiki? (liên quan [[khach-hang]])
- Backup & đồng bộ vault giữa các máy?

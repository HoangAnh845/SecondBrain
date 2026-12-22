---
title: "AI Agents"
type: topic
domain: he-thong-ai
tags: [ai/agents]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: ["[[src-2026-12-18-llm-wiki]]"]
aliases: []
---

# AI Agents

↑ Hub: [[hub-he-thong-ai]]

## Định nghĩa
LLM có khả năng hành động (đọc/ghi file, gọi công cụ) theo mục tiêu, thay vì chỉ trả lời chat. Ví dụ được nêu: Claude Code, OpenAI Codex, OpenCode ([[src-2026-12-18-llm-wiki]]).

## Tổng hợp hiện tại
- Một agent trở thành "người bảo trì có kỷ luật" thay vì "chatbot chung chung" nhờ **file schema** mô tả cấu trúc, quy ước và quy trình ([[src-2026-12-18-llm-wiki]]) → xem [[prompt-engineering]].
- Phân vai hiệu quả: **người** chọn nguồn, định hướng, đặt câu hỏi; **agent** làm phần lặp lại, tẻ nhạt, nhiều file cùng lúc (tóm tắt, đối chiếu, cập nhật liên kết) ([[src-2026-12-18-llm-wiki]]).
- Use case tiêu biểu: [[llm-wiki]] — agent bảo trì kho tri thức.

## Nguyên tắc / khung làm việc
- Giao cho agent việc có *chi phí bảo trì cao, giá trị phán đoán thấp*; giữ lại cho người việc *phán đoán & chọn lọc*.
- Luôn có quy trình con người duyệt ở bước quan trọng (ví dụ bước thảo luận khi ingest).

## Liên kết
[[workflow]] · [[prompt-engineering]] · [[nhan-ban-quy-trinh]] · [[llm-wiki]]

## Câu hỏi mở
- Mẫu kiến trúc multi-agent cho marketing (research agent, content agent, ads agent)?
- Cách đo chất lượng output của agent?

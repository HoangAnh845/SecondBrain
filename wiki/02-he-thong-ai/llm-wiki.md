---
title: "LLM Wiki (mô hình bộ não thứ 2 do LLM bảo trì)"
type: concept
domain: he-thong-ai
tags: [ai/agents, ai/data]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: ["[[src-2026-12-18-llm-wiki]]"]
aliases: ["Wiki LLM", "Second Brain LLM", "Bộ não thứ 2"]
---

# LLM Wiki

↑ Hub: [[hub-he-thong-ai]] · Topic: [[quan-tri-du-lieu]], [[ai-agents]]

## Định nghĩa
Mô hình trong đó một LLM agent **xây dựng và duy trì liên tục** một tập trang markdown có cấu trúc, liên kết chéo, nằm giữa người dùng và kho nguồn thô ([[src-2026-12-18-llm-wiki]]).

## Giải thích
| | [[rag\|RAG]] | LLM Wiki |
|---|---|---|
| Khi nào xử lý tri thức | Lúc truy vấn | Lúc ingest (biên soạn trước) |
| Tích luỹ | Không | Có — giàu lên theo từng nguồn & câu hỏi |
| Mâu thuẫn | Không phát hiện | Được đánh dấu khi ingest |
| Hạ tầng | Embedding, vector DB | File markdown + index + log |
| Đầu ra phụ | Câu trả lời trôi trong chat | Câu trả lời tốt được lưu thành trang |

**Ba lớp:** raw (bất biến) · wiki (LLM sở hữu) · schema (CLAUDE.md).
**Ba thao tác:** ingest · query · lint ([[workflow]]).
**Hai file điều hướng:** `index.md` (nội dung) · `log.md` (thời gian).

## Cách áp dụng
- Hệ thống này chính là một LLM Wiki — xem `CLAUDE.md` ở gốc vault.
- Ứng dụng cho marketing sách: [[gt-llm-wiki-cho-mkt-sach]].

## Bằng chứng / nguồn
- Lập luận cốt lõi: con người bỏ wiki vì chi phí bảo trì tăng nhanh hơn giá trị; LLM làm chi phí đó gần bằng 0 ([[src-2026-12-18-llm-wiki]]).
- Tiền thân tư tưởng: [[memex]].

## Liên quan
[[rag]] · [[memex]] · [[obsidian]] · [[qmd]] · [[prompt-engineering]] · [[nhan-ban-quy-trinh]]

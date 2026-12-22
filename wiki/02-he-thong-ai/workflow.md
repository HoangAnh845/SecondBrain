---
title: "Workflow"
type: topic
domain: he-thong-ai
tags: [ai/workflow]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: ["[[src-2026-12-18-ai-thuc-chien-skill]]", "[[src-2026-12-18-llm-wiki]]"]
aliases: []
---

# Workflow

↑ Hub: [[hub-he-thong-ai]]

## Định nghĩa
Chuỗi bước lặp lại có cấu trúc mà người và/hoặc AI thực hiện để biến đầu vào thành đầu ra.

## Tổng hợp hiện tại
Mẫu workflow 3 thao tác của [[llm-wiki]] ([[src-2026-12-18-llm-wiki]]):

| Thao tác | Đầu vào | Agent làm gì | Đầu ra |
|---|---|---|---|
| **Ingest** | 1 nguồn mới | Đọc → thảo luận takeaways → viết trang tóm tắt → cập nhật 10–15 trang liên quan → index → log | Wiki giàu hơn |
| **Query** | Câu hỏi | Đọc index → đọc trang → trả lời có trích dẫn → (lưu lại nếu có giá trị) | Câu trả lời + trang mới |
| **Lint** | Định kỳ | Tìm mâu thuẫn, trang mồ côi, thiếu link, khoảng trống → đề xuất câu hỏi/nguồn | Wiki khoẻ |

- Lựa chọn nhịp: ingest từng nguồn có giám sát (chất lượng cao) hoặc theo lô ít giám sát (nhanh) — ghi lựa chọn vào schema ([[src-2026-12-18-llm-wiki]]).

## Nguyên tắc / khung làm việc
- Mỗi workflow cần: trigger rõ ràng · các bước cố định · điểm duyệt của người · nơi ghi nhật ký.

## Liên kết
[[ai-agents]] · [[automation]] · [[nhan-ban-quy-trinh]]

## Câu hỏi mở
- Workflow ingest có thể áp dụng cho nghiên cứu đối thủ ngành sách thế nào? → [[gt-llm-wiki-cho-mkt-sach]]

## Ví dụ: Ideas → video
Quy trình kênh [[ai-thuc-chien]]: ý tưởng người khác → hồ sơ phân tích → góc mới → kịch bản bằng lời mình ([C] câu Claude thêm) → duyệt → dựng ([[src-2026-12-18-ai-thuc-chien-skill]]).

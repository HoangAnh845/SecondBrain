---
title: "Nhân bản quy trình"
type: topic
domain: he-thong-ai
tags: [ai/sop]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: ["[[src-2026-12-18-video-sach-skill]]", "[[src-2026-12-18-llm-wiki]]", "[[src-2026-12-18-tlh-nghien-cuu-tep-khach-hang]]", "[[src-2026-12-18-content-so-tay-tlh]]"]
aliases: []
---

# Nhân bản quy trình

↑ Hub: [[hub-he-thong-ai]]

## Định nghĩa
Đóng gói một cách làm việc hiệu quả thành tài liệu/quy trình (SOP) để người khác hoặc AI lặp lại được với chất lượng tương đương.

## Tổng hợp hiện tại
- File schema là **SOP dành cho AI**: ghi lại quy trình ingest/query/lint để mọi phiên làm việc sau tuân theo ([[src-2026-12-18-llm-wiki]]).
- Quy trình tự tinh chỉnh: phát hiện cách làm tốt → ghi vào schema → các phiên sau thừa hưởng ([[src-2026-12-18-llm-wiki]]).
- Wiki doanh nghiệp/đội nhóm: LLM duy trì từ Slack, biên bản họp, cuộc gọi khách hàng, có người duyệt ([[src-2026-12-18-llm-wiki]]) — một cách nhân bản tri thức tổ chức.

- **Ví dụ SOP marketing đã có:** [[quy-trinh-nghien-cuu-san-pham]] — 12 bước từ ruột sản phẩm đến kế hoạch test, rút từ bộ nghiên cứu Sổ tay TLH ([[src-2026-12-18-tlh-nghien-cuu-tep-khach-hang]]); và bộ prompt chuẩn hoá [[thu-vien-prompt-content]] ([[src-2026-12-18-content-so-tay-tlh]]).

> [!note] Suy luận
> Công thức nhân bản: *làm thủ công vài lần → viết thành SOP → giao cho agent theo SOP → duyệt & cập nhật SOP*. `CLAUDE.md` của vault này là ví dụ sống.

## Liên kết
[[prompt-engineering]] · [[workflow]] · [[ai-agents]] · [[gt-llm-wiki-cho-mkt-sach]]

## Câu hỏi mở
- Ứng viên SOP agent đầu tiên: [[quy-trinh-nghien-cuu-san-pham]] (đầu vào: ruột sách + thông tin SP → đầu ra: bộ nghiên cứu 4 phần). Cần chạy thử trên một đầu sách mới.

## Ví dụ: skill dựng video
Hai skill dựng video ([[src-2026-12-18-video-sach-skill]], [[src-2026-12-18-ai-thuc-chien-skill]]) là quy trình đã được nhân bản: mỗi góp ý của người dùng được ghi thành quy tắc có ngày trong SKILL.md, thư viện (hook, phong cách, cảnh) gọi bằng tên. Cách nối với wiki: [[gt-skill-video-va-second-brain]].

---
title: "Skill dựng video × Bộ não thứ 2"
type: synthesis
domain: giao-thoa
tags: [giao-thoa, mkt/video, ai/sop, ai/workflow, suy-luan]
status: draft
created: 2026-12-18
updated: 2026-12-22
sources: ["[[src-2026-12-18-video-sach-skill]]", "[[src-2026-12-18-ai-thuc-chien-skill]]", "[[src-2026-12-18-vietbooks-tlh-product-marketing]]"]
aliases: []
---

# Skill dựng video × Bộ não thứ 2

↑ Hub: [[hub-giao-thoa]] · Nối [[video-ngan]] (MKT) với [[nhan-ban-quy-trinh]] · [[workflow]] (AI)

## Luận điểm
Skill là **tay chân** (thực thi), wiki là **trí nhớ** (tích luỹ, liên kết, phán quyết), hồ sơ `san-pham/<ma>.md` là **sự thật sản phẩm**. Ba thứ ở ba chỗ, nối bằng quy tắc đọc/ghi — không chép qua lại.

## Kiến trúc đã nối (2026-12-18)
```
san-pham/<ma>.md      ──(sự thật SP: giá, định vị, từ cấm)──►  Skill edit-video-sach
        ▲                                                         │   ▲
        │ (wiki chép lại có ngày; lệch thì file này thắng)        │   │ đọc: thu-vien-hook, thu-vien-hook-video,
   SecondBrain/wiki  ◄──(ingest)── raw/inbox/video-ket-qua.md ◄───┘   │      nguyen-tac-claim, phong-cach-dung-video
        └──────────────────────────────────────────────────────────────┘
```
- **Skill đọc wiki** trước khi chọn hook/viết lời (ghi trong `CLAUDE.md` của mỗi dự án).
- **Skill ghi kết quả** (video đã duyệt, số liệu nếu có) thành một dòng trong `D:\SecondBrain\raw\inbox\video-ket-qua.md` — không ghi thẳng vào `wiki/`.
- **Wiki ingest định kỳ** file đó → cập nhật trạng thái ✅/🏆 trong [[thu-vien-hook-video]], [[phong-cach-dung-video]].

## Vì sao không nhét skill vào vault / Graphify
- Skill gồm hàng chục nghìn file dựng, script, `node_modules` → nhiễu Graph view, không phải tri thức.
- Kiến thức thật của skill nằm trong ~120 file .md → đã ingest; phần còn lại giữ tại chỗ.

## Vòng học (mục tiêu)
Ra video → chạy ads → số liệu (giữ chân 3s, CTR, CPA) → inbox → ingest → hook/phong cách thắng được đánh dấu 🏆 → skill ưu tiên dùng lại. Hiện **thiếu khâu số liệu** — đây là điểm nghẽn lớn nhất. *(Suy luận của Claude.)*

## Mẫu nhân bản được
Mỗi sản phẩm mới của [[viet-books]] có một file `san-pham/<ma>.md` gồm thông tin sản phẩm + phần riêng của dựng video; skill chỉ giữ kỹ thuật dựng.

> [!info] Thay đổi 2026-12-22
> Theo yêu cầu người dùng, `san-pham/TLH.md` không còn trỏ sang `product-marketing.md` mà chứa trực tiếp thông tin sản phẩm (chép từ bản v12). Skill dựng video và wiki lấy `san-pham/TLH.md` làm nguồn; `product-marketing.md` vẫn còn cho các skill marketing khác và không tự đổi theo.

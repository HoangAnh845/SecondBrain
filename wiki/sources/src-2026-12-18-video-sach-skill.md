---
title: "Dự án skill edit-video-sach (cắt ghép video sách)"
type: source
domain: mkt-sach
author: "Người dùng + Claude (skill tự tích luỹ qua 22 video TLH, 08–17/12/2026)"
url: "D:\\CôngTy\\Calude Edit\\Video"
raw: "raw/01-mkt-sach/2026-12-18-video-sach/"
tags: [mkt/video, mkt/content, ai/sop]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: []
aliases: ["edit-video-sach", "Calude Edit Video"]
---

# Dự án skill edit-video-sach

**Loại:** thư mục dự án (skill Claude Code + hồ sơ kiến thức) · **Ngày thu thập:** 2026-12-18
**Nguồn gốc:** `raw/01-mkt-sach/2026-12-18-video-sach/` — bản chụp **95 file .md** (bỏ video, ảnh, script, `_luu-cu`, `_tmp`). Dự án sống: `D:\CôngTy\Calude Edit\Video\`.

## TL;DR
Skill dựng video dọc quảng cáo sách bằng **cắt ghép clip theo giọng đọc** (hook nảy, phụ đề, nhãn đặc điểm, chuyển cảnh, nhạc). Kiến thức tích luỹ nằm ở 3 thư viện: **34 kiểu hook hình** (`hook/`), **8 hồ sơ phong cách** học từ video mẫu (`phong-cach/`), **danh mục cảnh** đã cắt sạch (`kho-canh/`); cùng 22 kịch bản TLH_1→TLH_22.

## Key takeaways
1. **Tách lớp rõ:** thông tin sản phẩm ở `product-marketing.md` ([[src-2026-12-18-vietbooks-tlh-product-marketing]]); `san-pham/TLH.md` chỉ giữ phần riêng của dựng (ảnh, phong cách hay dùng). → mẫu "một nguồn sự thật" đáng nhân bản ([[gt-skill-video-va-second-brain]]).
2. **Hook hình là thư viện tái dùng:** gọi bằng tên (`Hook: bieu-do-cot-tut`), mỗi kiểu có ý tưởng · câu mở đầu hợp · diễn biến bám giây · cảnh nền · khóa JSON dựng tự động → [[thu-vien-hook-video]].
3. **Phong cách học từ video mẫu:** mỗi hồ sơ ghi bố cục, cấu trúc lời theo **% thời lượng**, nhịp cắt, chữ, nhạc → [[phong-cach-dung-video]].
4. **Sở thích người dùng đã chốt:** video sách nhịp **chậm** (cảnh ≥ 2,5s, TB 4–5s); **có** chuyển cảnh đa dạng (không dùng `dissolve`); không bảng/thẻ lớn che sản phẩm; không phụ đề ở câu ưu đãi; cảnh nền làm tối 0,5.
5. **Gói duyệt trước khi dựng (bắt buộc):** timeline dạng bảng chữ (không ảnh storyboard) Thời gian | Lời | Cảnh | Chuyển cảnh | Chữ → hỏi duyệt một lần → mới dựng.
6. **Kiểm claim ngay trong kịch bản:** kịch bản ghi rõ cụm vi phạm mục "Không được nói" (vd. TLH_10 "điểm bứt phá") để người dùng quyết.

## Trang bị ảnh hưởng
- Tạo mới: [[video-ngan]], [[thu-vien-hook-video]], [[phong-cach-dung-video]], [[gt-skill-video-va-second-brain]]
- Cập nhật: [[thu-vien-hook]], [[cong-thuc-content]], [[nhan-ban-quy-trinh]], [[so-tay-cong-thuc-tlh]]

## Mâu thuẫn / khác biệt với wiki hiện có
- Hook hình nói "chỉ dùng số có trong lời đọc, không hứa điểm" — khớp quy tắc chặt; xem quyết định WIN ở [[nguyen-tac-claim-quang-cao]].

## Câu hỏi mở & nguồn nên tìm thêm
- Chưa có số liệu hiệu quả từng video (giữ chân 3s, CTR, đơn) → chưa biết kiểu hook/phong cách nào thắng.

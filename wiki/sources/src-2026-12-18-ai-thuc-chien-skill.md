---
title: "Dự án kênh AI Thực Chiến (video hoạt hình 2D)"
type: source
domain: he-thong-ai
author: "Người dùng + Claude (06 video, 16–18/12/2026)"
url: "D:\\HA - AI Thực Chiến"
raw: "raw/02-he-thong-ai/2026-12-18-ai-thuc-chien/"
tags: [ai/workflow, ai/sop, mkt/video]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: []
aliases: ["video-ai-thuc-chien"]
---

# Dự án kênh AI Thực Chiến

**Loại:** thư mục dự án (skill Claude Code + hồ sơ) · **Ngày thu thập:** 2026-12-18
**Nguồn gốc:** `raw/02-he-thong-ai/2026-12-18-ai-thuc-chien/` — bản chụp **24 file .md** (bỏ `node_modules`, video, ảnh). Dự án sống: `D:\HA - AI Thực Chiến\`.

## TL;DR
Kênh [[ai-thuc-chien]] làm video giải thích hoạt hình 2D (nhân vật chibi "ha", hình minh họa động, chữ nảy theo lời) bằng HTML + GSAP + Chrome + FFmpeg. Quy trình nội dung: **ý tưởng của người khác → hồ sơ phân tích → góc mới của kênh → kịch bản bằng lời mình**.

## Key takeaways
1. **Ideas pipeline (chống chép):** bóc lời bằng whisper → dàn ý gốc → *ý tưởng lõi đáng giữ* + *góc mới* (ví dụ thật của kênh, thử tay, cảnh báo, cập nhật số liệu) → kịch bản mới, đánh dấu **[C]** mọi câu Claude tự thêm. Bỏ con số không nguồn của bản gốc (vd. "90% người dùng…").
2. **Nhịp NHANH** (khác hẳn video sách): giọng AI ×1,2; cứ 1,5–2,5s một thay đổi; cảnh 3–6s; hook có phần tử ngay ở 0,0s; phụ đề cụm ≤ 6 chữ.
3. **Mốc theo chữ, không gõ tay giây:** mọi thời điểm lấy từ mốc từng chữ của whisper → đổi tốc độ giọng thì chạy lại là khớp.
4. **Soát bố cục tự động** trước khi xem ảnh: tràn khung, đè phụ đề, lấn vùng nút TikTok/Reels (cột phải 12%, cao 45–85%).
5. **Gói đăng bài** mỗi video: tiêu đề theo nền tảng, mô tả, hashtag, bình luận ghim; ghi nguồn emoji (Twemoji CC-BY 4.0); nhạc tự tạo, chọn theo cảm xúc nội dung.
6. **Style-edit:** chỉ học *kiểu dựng*, không chép nhân vật/logo/thiết kế của mẫu.

## Trang bị ảnh hưởng
- Tạo mới: [[ai-thuc-chien]], [[video-ngan]], [[gt-skill-video-va-second-brain]]
- Cập nhật: [[nhan-ban-quy-trinh]], [[workflow]]

## Mâu thuẫn / khác biệt với wiki hiện có
- (không có) — nhịp nhanh/chậm là khác biệt theo kênh, không phải mâu thuẫn.

## Câu hỏi mở & nguồn nên tìm thêm
- Chưa có số liệu xem của kênh (giờ đăng, giữ chân) để chọn nhịp/độ dài tối ưu.

---
title: "Áp dụng LLM Wiki cho Marketing sách"
type: synthesis
domain: giao-thoa
tags: [giao-thoa, suy-luan, mkt/nghien-cuu-thi-truong, ai/sop]
status: draft
created: 2026-12-18
updated: 2026-12-18
sources: ["[[src-2026-12-18-llm-wiki]]", "[[src-2026-12-18-content-tai-sinh]]", "[[src-2026-12-18-content-so-tay-tlh]]"]
aliases: ["LLM Wiki × MKT sách"]
---

# Áp dụng LLM Wiki cho Marketing sách

↑ Hub: [[hub-giao-thoa]] · Nối: [[llm-wiki]] × [[hub-mkt-sach]]

## Luận điểm
Mô hình [[llm-wiki]] không chỉ để lưu kiến thức học được — nó có thể trở thành **bộ nhớ vận hành** của hoạt động marketing sách: mọi nghiên cứu, test quảng cáo, phản hồi khách hàng được biên soạn và tích luỹ, thay vì nằm rải rác trong file và chat.

## Lập luận (dựa trên nguồn)
- Nguồn liệt kê "phân tích cạnh tranh" và "wiki doanh nghiệp từ cuộc gọi khách hàng" là use case phù hợp ([[src-2026-12-18-llm-wiki]]).
- Giá trị nằm ở tích luỹ + phát hiện mâu thuẫn — đúng thứ marketing cần khi số liệu test thay đổi liên tục ([[src-2026-12-18-llm-wiki]]).

> [!note] Suy luận — ứng dụng cụ thể (chưa có nguồn MKT xác nhận)
> | Chủ đề MKT | Nguồn thô đưa vào `raw/` | Wiki tích luỹ được |
> |---|---|---|
> | [[nghien-cuu-thi-truong]] | Bảng xếp hạng, bài báo ngành, ảnh chụp trang đối thủ | Trang entity cho từng đối thủ/nhà phát hành, xu hướng thể loại |
> | [[khach-hang]] | Comment, inbox, khảo sát (đã ẩn danh) | Chân dung, insight, câu hỏi phản đối thường gặp |
> | [[content-marketing]] | Bài viral, hook hay | Thư viện hook & cấu trúc bài theo thể loại sách |
> | [[facebook-ads]] | Báo cáo Ads Manager, ghi chú test | Nhật ký test creative → kết luận cái gì thắng, có mâu thuẫn theo thời gian |
> | [[landing-page]] / [[toi-uu-chuyen-doi]] | Kết quả A/B, heatmap | Bộ nguyên tắc CRO đã được kiểm chứng trên chính sản phẩm |
>
> Lint định kỳ sẽ chỉ ra: kết luận ads cũ đã bị test mới bác bỏ, chủ đề MKT chưa có nguồn, insight khách hàng chưa được dùng trong content.

## Bằng chứng mới (ingest 2026-12-18)
- Thư viện content thực tế đang nằm rải trong nhiều file Notion theo sản phẩm/tháng, với nhãn hiệu quả ghi tay ("Ra số ổn định", "z2 - WIN") ([[src-2026-12-18-content-tai-sinh]]) — đúng kiểu tri thức "không tích luỹ" mà [[llm-wiki]] giải quyết.
- Mâu thuẫn giữa quy tắc nghiên cứu và content thực tế chỉ lộ ra khi đặt cạnh nhau trong wiki → [[nguyen-tac-claim-quang-cao]].
- Hai bảng tích luỹ đã hình thành: [[thu-vien-hook]], [[cong-thuc-content]].

## Ứng dụng cụ thể — bước tiếp theo
1. ✅ Đã ingest bộ nghiên cứu TLH + 5 thư viện content (2026-12-18).
2. Ingest 1 báo cáo Facebook Ads gần nhất → trang `src-` + cập nhật [[facebook-ads]].
3. Viết SOP cho agent (xem [[nhan-ban-quy-trinh]]) khi đã làm thủ công 2–3 lần.

## Rủi ro / giới hạn
- Dữ liệu khách hàng phải ẩn danh (CLAUDE.md mục 12).
- Toàn bộ bảng trên là suy luận cho tới khi có nguồn MKT thực tế xác nhận.

## Nguồn
- [[src-2026-12-18-llm-wiki]]

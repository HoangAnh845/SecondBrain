# Dựng lại mau_video.mp4 theo phong cách hoạt hình

- Nguồn: `style-edit\mau_video.mp4` (dọc 576x1024, 136.7s): giới thiệu repo capcut-cli, nền vũ trụ tối + thẻ thông tin + phụ đề.
- Bản mới: nền giấy kem, nhân vật hoạt hình (đang là nhân vật tạm), mỗi câu một hình minh họa động; giữ đúng nội dung và mốc lời đọc.
- Mốc giây theo whisper của giọng gốc. Lời đã sửa chữ nghe nhầm (CapCut Klee → capcut-cli, 1 cữm 263 → 1.263, tếp → tệp, .bac → .bak, Cloud Code → Claude Code, an tiền → ăn tiền, trạm AI.core → Trạm AI chấm, nesander030 → renezander030).

| # | Thời gian | Lời đọc (tóm) | Cảnh hoạt hình | Chuyển động / chữ nhấn |
|---|---|---|---|---|
| 1 | 0.0–7.6 | Dựng CapCut cứ kéo thả tay… thử capcut-cli cho AI Agent tự dựng | **Hook**: nhân vật mệt mỏi kéo thả các khúc phim trên dòng thời gian → thẻ repo `capcut-cli` (logo GitHub, MIT) bật ra | khúc phim rung lắc, chữ "kéo thả tay" đỏ gạch ngang → thẻ repo nảy vào, nhân vật giơ tay |
| 2 | 7.6–13.9 | Xem short có phụ đề dựng từ capcut-cli… vẫn mở trong CapCut sửa từng track | Khung điện thoại dọc (short mẫu) + 3 nhãn hiện dần: Phụ đề tự động · Không gộp phẳng · Mở ngay trong CapCut | nhãn trượt vào theo lời, dấu ✓ |
| 3 | 13.9–21.6 | MIT, 1.263 sao, 159 fork, 316 commit | **Bộ đếm số**: 3 ô số chạy từ 0 → 1.263 ⭐ · 159 fork · 316 commit | số đếm lên đúng lúc đọc, sao lấp lánh |
| 4 | 21.6–26.3 | Một bản cài hỗ trợ cả CapCut lẫn JianYing qua cờ --jianying | Hai logo CapCut / JianYing nối vào một gói cài, công tắc `--jianying` gạt | công tắc gạt + "1 bản cài" |
| 5 | 26.3–38.5 | CapCut lưu dự án thành tệp JSON… capcut-cli đọc sửa thẳng, tự sao lưu .bak, không cần server/API | **Sơ đồ luồng**: CapCut → `draft_content.json` ⇄ capcut-cli, bản `.bak` tách ra; đám mây/API bị gạch chéo | mũi tên chạy, tệp .bak nhân đôi, dấu ✗ đỏ trên "server / API" |
| 6 | 38.5–43.3 | Ngoại lệ duy nhất gửi audio ra ngoài: tự bật caption --cloud | Thẻ cảnh báo vàng "100% cục bộ · ngoại lệ: caption --cloud" | biểu tượng khiên ✓ + chữ ngoại lệ nhấp nháy |
| 7 | 43.3–59.4 | Bộ lệnh phủ gần đủ: whisper, SRT, lồng tiếng, dịch, cắt short, lọc khoảng lặng; lệnh serve JSONL nối n8n/Make | **Dao đa năng / hộp công cụ**: các lưỡi xòe ra lần lượt theo từng lệnh được đọc; cuối nối dây tới n8n · Make | mỗi lưỡi bật ra đúng lúc lời đọc nhắc |
| 8 | 59.4–76.8 | Ăn tiền nhất: thiết kế cho AI Agent an toàn; skill capcut-edit cho Claude Code/Codex tự soát trước khi sửa; capcut-core.wasm chỉ đọc (inspect, diff, lint-portable) | Nhân vật + robot AI; **3 bước** 1 Soát trước → 2 Sửa có schema → 3 Sao lưu .bak; sau đó ổ khóa "chỉ đọc" với 3 nút inspect · diff · lint | bước sáng dần, ổ khóa đóng "cạch" |
| 9 | 77.1–96.0 | Cài thử nhẹ nhàng: npm install -g capcut-cli, capcut doctor; portable v0.37.1; pip install capcut; quickstart | **Cửa sổ terminal gõ chữ** từng lệnh, ✓ xanh sau mỗi lệnh; cuối bật cửa sổ CapCut có bản nháp | chữ gõ theo lời, con trỏ nhấp nháy |
| 10 | 96.0–99.7 | Git Library của Trạm AI chấm 81/100 | **Đồng hồ đo điểm** kim quay tới 81/100 | kim quay + số đếm |
| 11 | 99.7–113.8 | 3 lưu ý: không chính thức (CapCut đổi định dạng là lỗi); render chỉ ra bản nháp chất lượng thấp; dùng bản > 0.18.0 tránh lỗi bảo mật | Biển cảnh báo vạch vàng đen + **3 thẻ lưu ý** đánh số hiện lần lượt | thẻ rơi xuống, nhân vật chống nạnh |
| 12 | 113.8–125.8 | Hợp ai: hay dựng chuỗi video ngắn / muốn AI làm nháp rồi tự chốt trong CapCut; test dự án mẫu, giữ bản mới | Luồng 3 bước: Dự án mẫu → AI dựng nháp → Bạn chốt trong CapCut | nhân vật chỉ từng bước |
| 13 | 126.0–136.7 | Lưu ngay github.com/renezander030/capcut-cli | **Thanh tìm kiếm** gõ địa chỉ repo + nhân vật vẫy tay | chữ gõ, nút "Lưu" nảy |

Phụ đề: dòng chữ chạy theo lời ở 1/4 dưới khung (tùy chọn).

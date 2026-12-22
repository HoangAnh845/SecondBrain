# HA – AI Thực Chiến · Dự án video hoạt hình 2D

Dự án riêng, **tách khỏi skill edit-video** (cắt ghép clip sản phẩm). Ở đây làm video giải thích bằng hoạt hình:
nhân vật cử động, hình minh họa động, chữ nảy theo lời, dựng bằng HTML + GSAP + Chrome + FFmpeg.

```
D:\HA - AI Thực Chiến\            (gọi là GOC)
  README.md                    file này: sơ đồ + quy ước
  .claude\skills\video-ai-thuc-chien\  SKILL: quy trình dựng video hoạt hình (gọi /video-ai-thuc-chien khi mở Claude Code ở thư mục này)
  thuong-hieu\                 LOGO + ẢNH BÌA kênh (phong cách sticker) – xem thuong-hieu\README.md
  _skill\hoat-hinh\            CÔNG CỤ (code) – không để video hay tài nguyên ở đây
    render.js                  dựng ke-hoach-hh.json ra MP4 (xem README.md trong đó)
    engine\                    stage.html (nền, font, màu) · canh.js (loại cảnh) · phan-tu.js (phần tử) · nhan-vat.js (khớp, tư thế)
    scripts\whisper_words.py   mốc thời gian từng từ của giọng đọc
    node_modules\              gsap, puppeteer-core (cài bằng npm, không sửa tay)
  nhan-vat\<ten>\              BỘ NHÂN VẬT dùng lại: các lớp bộ phận + khop.json + anh-mau.png (xem nhan-vat\README.md)
  tai-nguyen\                  TÀI NGUYÊN dùng chung cho mọi video
    icon\                      biểu tượng SVG/PNG (logo công cụ, đồ vật)
    am-thanh\                  tiếng hiệu ứng: pop, whoosh, ding, gõ phím…
    nhac\                      nhạc nền không lời, tên file có từ chỉ cảm xúc (vui-nhe-120bpm.mp3…)
    font\                      font riêng (.ttf/.otf) nếu không dùng Bahnschrift
  Ideas\                       Ý TƯỞNG của người khác (video/bài) để biến thành nội dung của mình – mỗi ý tưởng một hồ sơ phân tích <ten>.md
  style-edit\                  PHONG CÁCH EDIT để Claude học (nhịp, kiểu hình minh họa, chuyển cảnh) + ghi-chu.md – hồ sơ phong cách <ten>.md
  thuc-thi\<so>_<ten-ngan>\    THƯ MỤC LÀM VIỆC của từng video, đánh số 3 chữ số tăng dần
    kich-ban.md                bảng cảnh để duyệt (thời gian · lời đọc · cảnh · chuyển động)
    ke-hoach-hh.json           đầu vào của render.js
    giong-doc.*                giọng đọc (hoặc trỏ tới video mẫu)
    _tmp\                      file tạm: whisper, ảnh kiểm tra, luồng hình
    <ra>-doc.mp4 / -ngang.mp4  bản dựng
  xuat\                        BẢN CUỐI để đăng: <so>_<ten-ngan>-<khung>.mp4 (render.js --xuat tự chép vào)
```

## Quy ước
- Tên thư mục/file: không dấu, viết thường, nối bằng gạch ngang (trừ file gốc người dùng đưa vào `Ideas\`, `style-edit\`).
- Video mới: tạo `thuc-thi\<số kế tiếp>_<ten-ngan>\` (ví dụ `002_claude-code-tips`), làm `kich-ban.md` → duyệt → `ke-hoach-hh.json` → dựng thử → dựng đủ với `--xuat`.
- Thứ dùng lại cho nhiều video (nhân vật, icon, tiếng, nhạc) đặt ở `nhan-vat\` / `tai-nguyen\`, không chép vào từng thư mục làm việc.
- Không sửa/xóa video gốc trong `Ideas\` và `style-edit\` (chỉ thêm hồ sơ .md); file trung gian luôn để trong `_tmp\` của thư mục làm việc.

## Đang có
- `thuc-thi\000_thu-nghiem\` – video thử bàn cân (dọc + ngang).
- `thuc-thi\001_capcut-cli\` – dựng lại `style-edit\mau_video.mp4` theo phong cách hoạt hình; đã xong 3 cảnh đầu (0–21.6s).
- Nhân vật: `nhan-vat\ha\` (chibi theo ảnh thật). Kế hoạch nào không ghi `"nhan_vat"` thì dùng nhân vật tạm trong `engine\nhan-vat.js`.

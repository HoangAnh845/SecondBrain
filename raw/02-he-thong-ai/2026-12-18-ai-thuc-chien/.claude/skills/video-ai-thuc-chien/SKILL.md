---
name: video-ai-thuc-chien
description: Dựng video giải thích hoạt hình 2D (nhân vật "ha" cử động, hình minh họa động, chữ nảy theo lời, phụ đề chạy) ra MP4 dọc 9:16 hoặc ngang 16:9 từ giọng đọc hoặc video mẫu, bằng HTML + GSAP + Chrome + FFmpeg; kèm bộ nhận diện kênh "AI Thực Chiến". Dùng khi người dùng muốn làm video hoạt hình, dựng lại một video theo phong cách hoạt hình, thêm cảnh/tư thế/nhân vật, hoặc làm logo/banner kênh.
---

# Skill video-ai-thuc-chien – video hoạt hình 2D kênh "AI Thực Chiến"

Dự án gốc (GOC): `D:\HA - AI Thực Chiến\`. Sơ đồ thư mục + quy ước: `GOC\README.md`. Chi tiết tham số công cụ: `GOC\_skill\hoat-hinh\README.md`.
Đây là dự án **tách riêng** khỏi skill edit-video (cắt ghép clip sản phẩm) – không trộn thư mục, không dùng chung đầu ra.

## Bước 0 – kiểm tra máy (một lệnh, chỉ báo khi thiếu)
- `node -v` (cần ≥ 18), `ffmpeg -version`, Chrome ở `C:/Program Files/Google/Chrome/Application/chrome.exe`.
- `GOC\_skill\hoat-hinh\node_modules` có `gsap` và `puppeteer-core`; thiếu thì `npm install` trong thư mục đó.
- Lấy mốc thời gian từng từ: Python + faster-whisper (`python -I scripts\whisper_words.py`).

## Hai thư mục đầu vào do người dùng thêm
- **`GOC\Ideas\`** – ý tưởng của người khác (video TikTok/YouTube, bài viết) để **biến thành nội dung của mình**. Với mỗi file, tạo hồ sơ `Ideas\<ten-file>.md`:
  1. Bóc lời (whisper) + xem tờ khung hình; ghi: chủ đề, hook mở đầu, dàn ý từng ý, số liệu/nguồn được nhắc, lời kêu gọi cuối, thời lượng, khung.
  2. Ghi rõ **ý tưởng lõi** (cái đáng giữ) và **góc mới của kênh AI Thực Chiến**: ví dụ thực tế của mình, thử tay và kết quả thật, cập nhật số liệu, cảnh báo/lưu ý thêm.
  3. Viết **kịch bản lời đọc mới bằng lời của mình** – không chép nguyên văn câu nào, đổi hook, đổi trình tự nếu hợp lý, kiểm lại số liệu/tên riêng (ghi chỗ chưa kiểm được). Đánh dấu câu/số nào Claude tự thêm để người dùng duyệt.
  4. Được duyệt → sang Quy trình một video (bước 1) với kịch bản mới; giọng đọc do người dùng thu hoặc giọng AI (hỏi).
- **`GOC\style-edit\`** – video mẫu về **phong cách edit để học**. Với mỗi file, tạo hồ sơ `style-edit\<ten-file>.md` (cập nhật `ghi-chu.md`): khung, nhịp (thời lượng cảnh TB/ngắn nhất), bố cục chữ + cỡ + màu, kiểu hình minh họa theo loại câu (so sánh, số liệu, các bước, cảnh báo…), cách nhân vật phản ứng, chuyển cảnh, phụ đề, nhạc/tiếng hiệu ứng, tờ khung hình 8–12 ảnh. Cuối hồ sơ: **những gì engine đã làm được / còn thiếu** → gợi ý cảnh/phần tử mới cần thêm.
  Chỉ học kiểu dựng; **không** chép nhân vật, logo, thiết kế, hình vẽ của mẫu. Kịch bản mới chọn phong cách bằng cách ghi tên hồ sơ style-edit vào đầu `kich-ban.md`.
- Không sửa/xóa video gốc trong hai thư mục này; chỉ thêm file .md.

## Nhịp – NHANH, không lê thê (người dùng chê bản 002 đầu "hơi chậm", 16/12/2026)
Video hoạt hình của kênh là nhịp TikTok/Reels, **khác** skill edit-video (bên đó người dùng muốn chậm).
- **Giọng AI**: edge-tts `vi-VN-NamMinhNeural` rồi tăng tốc **×1.2** (ffmpeg `atempo`, giữ cao độ) – hoặc `rate="+20%"`. Nghỉ **0.15 s giữa câu, 0.35 s giữa ý**; cắt lặng đầu/cuối mỗi câu. ~200 chữ ≈ 65–75 s. Giọng người dùng thu: cắt khoảng lặng > 0.4 s.
- **Hình đổi liên tục**: cứ **1.5–2.5 s** phải có một thay đổi nhìn thấy (phần tử mới, đổi tư thế ha, chữ nhấn, rung/đập). Không khung nào đứng yên > 2 s.
- **Cảnh 3–6 s**, tối đa 8 s; câu dài thì tách 2 cảnh hoặc hiện dần nhiều phần tử theo từng chữ.
- **Hook 1.5 s đầu**: phần tử đầu tiên có mặt ngay ở 0.0 s, câu hỏi/chữ nhấn hiện trong 1 s. Engine tự lo: phần tử và nhân vật có `luc`/`vao` < 0.05 s hiện sẵn, không nảy; `__toi(0)` nhích 0.0005 s để lệnh hiện cảnh ở giây 0 có chạy (trước 18/12/2026 khung đầu bị trống).
- **Mốc theo chữ**: mọi `luc` lấy từ mốc từng chữ của giọng (hàm `W(câu, chữ)` trong `tao-ke-hoach.py`), không gõ tay giây – đổi tốc độ giọng thì chạy lại là khớp.
- Chữ gõ trong chat ≤ 1.2 s; pop 0.3–0.4 s; nhân vật đổi tư thế mỗi câu.
- Phụ đề cụm ≤ 6 chữ, tắt ngay khi cụm sau bắt đầu.

## Công cụ dùng chung (16/12/2026) – mỗi video chỉ viết lời + cảnh
- **Giọng AI**: viết lời vào `_tmp\cau.txt` (mỗi dòng `ý|câu`), rồi trong thư mục làm việc chạy `python -I ..\..\_skill\hoat-hinh\scripts\tao_giong.py [--giong NamMinh|HoaiMy] [--toc 1.2]` → `giong-doc.mp3`, `_tmp\moc-cau.json`, `_tmp\whisper.json` (tự chạy whisper). Bộ đệm theo lời từng câu: sửa một câu chỉ đọc lại câu đó; dịch vụ ngắt thì tự thử lại 8 lần. **Đọc sai** (tên riêng, viết tắt, số) → thêm dòng `chữ = cách đọc` vào `GOC\tai-nguyen\doc-dung.txt` (phụ đề vẫn giữ chữ gốc).
- **Kế hoạch**: file `canh.py` ở thư mục làm việc (mẫu: `thuc-thi\002_ai-phan-tich-nguoi-chon\canh.py`) – `from ke_hoach import KeHoach`, rồi chỉ khai báo cảnh với `T(câu, chữ)`, `C(câu)`, `NV(...)`; `KH.in_chu()` ghi `_tmp\chu.txt` (chữ + số thứ tự + giây) để chọn mốc; `KH.xuat(canh, ra=..., nhac=..., bia=...)`. Phụ đề, tô màu (`to_mau`), mốc chữ do `scripts\ke_hoach.py` lo.
- **Soát bố cục tự động** (thay cho chỉ nhìn ảnh): `node render.js ke-hoach-hh.json --soat [--khung ngang]` → liệt kê theo cảnh: tràn khung, chữ bị cắt, phần tử đè nhau, đè phụ đề, lấn vùng nút TikTok/Reels (cột phải 12 %, cao 45–85 %). Chạy trước khi dựng thử; sửa hết rồi mới xem ảnh `--xem` ở cảnh có lỗi.
- **Dựng song song**: tự chia N Chrome (mặc định nửa số lõi, tối đa 6; `--luong N`) rồi nối – máy 12 lõi: 12.8 s video mất 21 s (trước ~54 s). Video 1 phút ≈ 1.5–2 phút.
- **Ảnh bìa**: khóa `"bia": {"luc": giây, "tieu_de": "chữ [do:nhấn]", "phu": "dòng phụ"}` → `node render.js ke-hoach-hh.json --bia [--khung ngang]` → `bia-doc.png`, `bia-ngang.png` + `bia-ngang-1280.png`. Chọn `luc` lúc khung hình đông vui nhất (đủ phần tử).
- **Bài đăng**: mỗi video viết `dang-bai.md` (tiêu đề theo nền tảng, mô tả, hashtag, ghim bình luận, ghi "Emoji: Twemoji (CC-BY 4.0)"), đánh dấu [C] mọi câu Claude tự viết.
- **Khung ngang 16:9**: mặc định dùng **khung dọc ảo** – dựng đúng bố cục bản dọc đã duyệt trên 1080×1920 ảo, lấy phần 0–70 % chiều cao, thu nhỏ đặt giữa khung ngang, phụ đề rộng ở đáy (y 0.85, cỡ 0.034 W). Ưu: không phải bố cục lại, chữ không tràn. Nhược: hai bên trống, hình nhỏ hơn bản dọc. Cần bản ngang đẹp riêng (YouTube dài) → `"ngang": "rieng"` và viết tọa độ cảnh cho 16:9.
- **Nhạc nền** (`GOC\tai-nguyen\nhac\`, tự tạo, không bản quyền): `nen-vui` 112 BPM (mặc định – mẹo, ví dụ đời thường) · `nen-tap-trung` 84 BPM (giải thích, phân tích, số liệu) · `nen-cong-nghe` 124 BPM (công cụ AI, thao tác) · `nen-cam-hung` 100 BPM (câu chuyện, kết luận). Chọn theo nội dung, ghi vào `nhac={"file": "..."}`; tránh hai video liền nhau cùng bài.

## Nhân vật nhép, chuyển cảnh, emoji (16/12/2026)
- **Miệng nhép theo giọng**: `render.js` đo mức giọng từng khung → miệng ha mở 4 mức (đóng/hé/mở/mở to), tự động với mọi nhân vật có bộ phận `nv-mieng`. Tắt: `"nhep_mieng": false`.
- **Chuyển cảnh luân phiên** trượt → phóng → trồi lên → trượt → xoay (0.25 s ra, 0.32 s vào). Đổi cả video: `"chuyen_canh": "truot" | "phong" | "len" | "xoay" | "mo"`; đổi một cảnh: `"chuyen"` trong cảnh đó (kiểu của cảnh sau quyết định lúc chuyển).
- **Emoji vẽ bằng ảnh Twemoji** cố định (`_skill\hoat-hinh\node_modules\@twemoji\svg`, ~3700 hình, đồ họa giấy phép CC-BY 4.0 – ghi "Emoji: Twemoji" ở mô tả video). Emoji ghép (🧑‍🍳) và emoji mới (🛟) đều hiện; máy nào cũng ra cùng hình. Emoji không có trong bộ thì giữ chữ.

## Âm thanh – luôn có nhạc nền + tiếng hiệu ứng (người dùng nhắc 16/12/2026)
- `render.js` tự trộn (module `_skill\hoat-hinh\am-thanh.js`): giọng + **nhạc nền** (mặc định `tai-nguyen\nhac\nen-vui.wav`, lặp, âm lượng 0.13, tự nhỏ lại khi có giọng – sidechain, mờ ra 1.5 s cuối) + **tiếng hiệu ứng tự gắn theo phần tử**: đổi cảnh → whoosh, phần tử hiện → pop, mục danh sách → pop-cao, chữ gõ → go-phim, AI trả lời / chọn nhánh → ding, con dấu / gạch ✗ → dap, robot nói → blip, nhún vai / gạch tin → tut, tiền bay → tien. Cuối cùng chuẩn -14 LUFS.
- Khóa kế hoạch: `"nhac": false | {"file", "am_luong"}` · `"hieu_ung_tu_dong": false` · `"hieu_ung": [[giây, "ten", am_luong]]` (thêm tay) · `"hieu_ung_am_luong"` (nhân chung, mặc định 0.3, whoosh đổi cảnh 0.22 – người dùng hai lần chê tiếng hiệu ứng và chuyển cảnh to: để rất nhỏ, chỉ điểm xuyết dưới giọng).
- Chỉ đổi âm thanh, không dựng lại hình: `node render.js ke-hoach-hh.json --am [--xuat]` (vài giây).
- **Tự cân mức**: đo độ to giọng và nhạc, đặt nhạc thấp hơn giọng **13 dB** (`"nhac": {"duoi_giong": 13}`), tiếng hiệu ứng chỉnh theo độ to giọng. Mỗi lần trộn in một dòng mức (giọng · nhạc · đỉnh hiệu ứng) – dán dòng này vào báo cáo cho người dùng thay vì đoán.
- Bộ tiếng + nhạc do `scripts\tao_am_thanh.py` tổng hợp bằng numpy (tự tạo, không bản quyền). Muốn nhạc khác: bỏ file vào `tai-nguyen\nhac\` (chỉ nhạc có quyền dùng) rồi ghi `"nhac": {"file": "ten.mp3"}`.
- Phần tử mới → thêm một nhánh `case` trong `am-thanh.js` để nó có tiếng.

## Mẫu: kịch bản từ Ideas → giọng AI → kế hoạch
`GOC\thuc-thi\002_ai-phan-tich-nguoi-chon\_tmp\`: `cau.txt` (mỗi dòng `ý|câu`) → `tao-giong.py` (edge-tts NamMinh, tăng tốc ×1.2, nghỉ 0.15 s giữa câu / 0.35 s giữa ý, tự thử lại khi dịch vụ ngắt) → `giong-doc.mp3` + `moc-cau.json`; `tao-ke-hoach.py` (phụ đề lấy mốc whisper nhưng dùng đúng chữ kịch bản, cụm ≤ 6 chữ không để sót 1–2 chữ, tô màu theo danh sách) → `ke-hoach-hh.json`.

## Quy trình một video
1. **Tạo thư mục làm việc** `GOC\thuc-thi\<số 3 chữ số kế tiếp>_<ten-ngan>\` (không dấu, gạch ngang). File trung gian để trong `_tmp\`.
2. **Giọng đọc**: dùng file người dùng đưa (mp3/wav, hoặc tiếng của một video – công cụ tự tách). Không có giọng → hỏi trước khi tự tạo giọng AI.
3. **Mốc lời**: `python -I GOC\_skill\hoat-hinh\scripts\whisper_words.py <giọng> _tmp\whisper.json`; sửa chữ nghe nhầm (tên riêng, thuật ngữ, số) và ghi danh sách sửa vào kich-ban.md.
4. **Bảng cảnh để duyệt** `kich-ban.md`: bảng `# · Thời gian · Lời đọc (tóm) · Cảnh hoạt hình · Chuyển động / chữ nhấn`. Mỗi câu/ý một hình minh họa động; theo mục **Nhịp** (cảnh 3–6 s, hình đổi mỗi 1.5–2.5 s). Gửi bảng cho người dùng **duyệt trước khi dựng**. Gộp mọi câu hỏi vào lần này (tối đa 2 lần hỏi trước khi dựng).
5. **Kế hoạch** `ke-hoach-hh.json` (mẫu đầy đủ: `GOC\thuc-thi\001_capcut-cli\ke-hoach-hh.json`):
   ```json
   {"khung": "doc", "fps": 30, "giong": "giong-doc.mp3", "ra": "ten-video", "nhan_vat": "ha",
    "phu_de": [[0.0, 1.34, "chữ có [cam:tô màu]"]],
    "canh": [{"loai": "tu_do", "bat_dau": 0, "ket_thuc": 7.66, "phan_tu": [ ... ]}]}
   ```
   `khung`: `doc` (1080×1920) · `ngang` (1920×1080) · `ca-hai`. `do_dai` để cắt ngắn khi dựng thử.
6. **Xem nhanh** từng cảnh trước khi dựng: `node ..\..\_skill\hoat-hinh\render.js ke-hoach-hh.json --xem <giây>` → PNG; đọc ảnh, sửa chữ tràn, chồng lấn, mép an toàn.
7. **Dựng thử** vài cảnh đầu (dùng `do_dai`), gửi người dùng xem; được duyệt mới dựng đủ.
8. **Dựng bản cuối**: `node ..\..\_skill\hoat-hinh\render.js ke-hoach-hh.json --xuat` → `<ra>-<khung>.mp4` trong thư mục làm việc + chép sang `GOC\xuat\<thư mục làm việc>-<khung>.mp4`. Tốc độ ~4–5 s máy cho 1 s video: video > 1 phút chạy nền (`run_in_background`).
9. **Kiểm tra**: ffprobe thời lượng; ghép tờ khung hình (`select='not(mod(n\,80))',scale=270:-1,tile=8x1`) và xem; đo âm lượng (giọng chuẩn -14 LUFS, đỉnh -1.5 dB). Nói rõ phần nào chỉ đo chứ chưa nghe.

## Thành phần có sẵn
- **Cảnh** (`engine/canh.js`): `tu_do` (ghép phần tử tự do – dùng cho hầu hết), `can_so_sanh` (bàn cân).
- **Phần tử của `tu_do`** (`engine/phan-tu.js`), vị trí theo tỉ lệ khung, `luc` = lúc hiện, `an` = lúc ẩn:
  `tieu_de` {text, y, co} · `nhan_vat` {hop_vi_tri: [x, y_đỉnh, cao], tu_the: [{tu_the, luc}]} · `dong_thoi_gian` {keo, gach} · `the_repo` {ten, co_ten, mo_ta, chip, chip_luc} · `dien_thoai` {phu_de} · `nhan` {muc: [{text, luc}], co} · `bo_dem` {muc: [{so, nhan, emoji, luc, dem}]} · `huy_hieu` {text, giua, co}.
  `cua_so_chat` {hop_vi_tri:[x,y,w,h], tieu_de, co, tin: [{ai, text, luc, go, gach, cam_xuc}]} (chữ gõ từng ký tự, gạch đỏ một tin) · `robot` {hop_vi_tri:[x,y_đỉnh,cao], nhun:[luc], noi:[luc]} (robot AI tự vẽ) · `vi_tien` {hop_vi_tri:[x,y,w], bay} (tiền bay khỏi ví) · `dau_do` {hop_vi_tri:[x,y], text, giua, co} (con dấu đỏ đập xuống, rung cảnh).
  `chu_lon` {hop_vi_tri:[x,y,w], dong:[{text, luc, co, xoay}]} · `bang_tinh` {hop_vi_tri:[x,y,w,h], tieu_de, o:[ô…], cot, quet, gach} · `danh_sach_so` {hop_vi_tri:[x,y,w], co, muc:[{text, luc}]} (dòng trước mờ khi dòng sau hiện) · `nga_ba` {hop_vi_tri:[x,y,w,h], nhanh:[..], chon, chon_luc} · `anh` {hop_vi_tri:[x,y,w], src (file:///…), giua, xoay}.
- `can_so_sanh` khung dọc đặt nhân vật đè vùng phụ đề → `"nhan_vat_hien": false`.
- **Chữ**: thẻ `[cam:…]` `[do:…]` `[xanh:…]` `[e:🤖]`; cụm tô màu ≤ 3 chữ không bị ngắt dòng.
- **Phụ đề chạy**: khóa gốc `phu_de`, `phu_de_y` (mặc định 0.71), `phu_de_co` (0.062). Dọc: tránh 15 % trên, 22 % dưới, 15 % phải (vùng nút TikTok/Reels).
- **Nhân vật** `"nhan_vat": "ha"` (`GOC\nhan-vat\ha\`: nhan-vat.svg + khop.json, vẽ từ ảnh thật người dùng). Tư thế: `dung` · `chi` · `chi_trai` · `gio_tay` · `dang_tay` · `chong_nanh` · `nhun_vai` · `vay_tay`; tự nhún thở + chớp mắt; tay gập khuỷu. Thêm tư thế = thêm góc vai/khuỷu/đầu vào `tu_the` trong khop.json, rồi xem lại bằng `nhan-vat\ha\_tmp\xem1.json`/`xem2.json`. Không ghi `nhan_vat` → nhân vật tạm.
- **Màu / phong cách**: nền giấy kem có vân, font Bahnschrift đậm hẹp, cam #e0662f · đỏ #d23b34 · xanh #2f7d6d · đen #1d1d21.

## Thêm loại cảnh / phần tử mới
Viết hàm vào `engine/phan-tu.js` (phần tử, đăng ký vào `window.PHAN_TU`) hoặc `engine/canh.js` (cảnh, `CANH`), tự bố cục theo khung dọc/ngang; thêm vào timeline đã dừng (paused) theo `luc`. Thử bằng `--xem` ở vài mốc, rồi ghi tham số mới vào `_skill\hoat-hinh\README.md` và mục "Thành phần có sẵn" ở trên.
Chưa có (làm khi kịch bản cần): đồng hồ đo, terminal gõ chữ, sơ đồ luồng, thẻ chia phần.

## Thương hiệu kênh "AI Thực Chiến" (đã chốt phong cách STICKER)
`GOC\thuong-hieu\`: logo-dai-dien, logo-vuong, logo-ngang, logo-chu (watermark), banner-youtube (2560×1440, vùng an toàn 1546×423), banner-facebook (1640×624). Nền vàng #f2b33d sọc chéo, đầu nhân vật viền trắng, bóng thoại "AI!", nhãn đen "THỰC CHIẾN".
Sửa/xuất lại: `node thuong-hieu/_nguon/tao.js [ten]` (từ GOC); khẩu hiệu ở hằng `KHAU_HIEU`. Luôn kiểm tra cắt tròn (ảnh đại diện) và vùng điện thoại (banner) trước khi gửi.

## Quy tắc
- Không sao chép nhân vật, thiết kế hay hình ảnh của video mẫu – chỉ học kiểu dựng (nhịp, loại hình minh họa).
- Không để video/tài nguyên trong `_skill\`.
- Khẩu hiệu, nhãn, câu chữ Claude tự đặt thì nói rõ để người dùng đổi.
- Người dùng bảo dừng → dừng tiến trình dựng đang chạy, báo file nào còn là bản cũ.

# hoat-hinh – công cụ riêng (sơ đồ thư mục dự án: `D:\HA - AI Thực Chiến\README.md`)
# công cụ dựng video hoạt hình 2D (HTML + GSAP + Chrome + FFmpeg)

Bản đầu (14/12/2026): đã chạy được từ kế hoạch tới MP4, **dọc 1080x1920 và ngang 1920x1080**, khớp giọng đọc. Hiện có 2 loại cảnh và nhân vật riêng `ha`. Quy trình dùng: skill `/hoat-hinh` (`GOC\.claude\skills\hoat-hinh\SKILL.md`).

## Cách chạy
```
node render.js <thư mục làm việc>\ke-hoach-hh.json                 # xuất theo "khung": doc | ngang | ca-hai
node render.js <...>\ke-hoach-hh.json --khung ngang                # ép một khung
node render.js <...>\ke-hoach-hh.json --khung doc --xem 11.5       # chụp 1 khung PNG ở giây 11.5 để xem nhanh
node render.js <...>\ke-hoach-hh.json --xuat                         # bản cuối: chép thêm sang GOC\xuat\<thư mục làm việc>-<khung>.mp4
```
Tốc độ: khoảng 4–5 giây máy cho 1 giây video (mỗi khung).
Đầu ra: `<ra>-doc.mp4`, `<ra>-ngang.mp4` trong thư mục làm việc; giọng chuẩn hóa -14 LUFS, đỉnh -1.5 dB.

## Cấu trúc
- `render.js` – mở Chrome (không giao diện), tua timeline tới từng khung, chụp PNG, đẩy vào FFmpeg, ghép giọng.
- `engine/stage.html` – sân khấu: nền giấy kem có vân, font Bahnschrift, màu nhấn `cam` / `do` / `xanh`.
- `engine/canh.js` – các loại cảnh (`CANH`), mỗi cảnh tự bố cục theo khung dọc/ngang.
- `engine/nhan-vat.js` – nhân vật cắt ghép: bộ phận + khớp (vai, khuỷu, cổ) + tư thế; nhân vật riêng đọc từ `GOC\nhan-vat\<ten>\`.

## Kế hoạch (ke-hoach-hh.json)
Mẫu chạy thật: `D:\HA - AI Thực Chiến\thuc-thi\000_thu-nghiem\ke-hoach-hh.json`. Thời gian theo giây của giọng đọc, lấy bằng `python -I scripts\whisper_words.py giong-doc.mp3 _tmp\whisper.json` (chép từ skill edit-video, chạy độc lập).
```json
{"khung": "ca-hai", "fps": 30, "giong": "giong-doc.mp3", "ra": "ten-video",
 "canh": [{"loai": "can_so_sanh", "bat_dau": 0, "ket_thuc": 13.2, "...": "tham số riêng của cảnh"}]}
```
Chữ dùng thẻ `[cam:…]`, `[do:…]`, `[xanh:…]`, `[e:🤯]`.

## Loại cảnh
- `can_so_sanh` – bàn cân: `tieu_de`, `tieu_de_luc`, `trai`/`phai` = `{chu, emoji, luc}` (vật rơi vào đĩa), `nghieng` = `{ben, luc}` (bên nặng chìm xuống), `dau_an` = `{chu, ben, luc}` (dấu đỏ đập xuống), `nhan_vat` = `[{tu_the, luc}]`, `nhan_vat_hien`.

- `tu_do` – ghép tự do các phần tử (engine/phan-tu.js), mỗi phần tử có `hop_vi_tri` = [x, y, rộng, cao] theo tỉ lệ khung, `luc`, `an`:
  `tieu_de` {text, y, co} · `nhan_vat` {hop_vi_tri: [x, y_đỉnh, cao], tu_the} · `dong_thoi_gian` {keo: [từ, đến], gach} · `the_repo` {ten, mo_ta, chip, chip_luc} ·
  `dien_thoai` {phu_de} · `nhan` {muc: [{text, luc}], co} · `bo_dem` {muc: [{so, nhan, emoji, luc, dem}]} · `huy_hieu` {text, giua, co}.
  `cua_so_chat` {hop_vi_tri:[x,y,w,h], tieu_de, co, tin: [{ai, text, luc, go, gach, cam_xuc}]} (chữ gõ từng ký tự, gạch đỏ một tin) · `robot` {hop_vi_tri:[x,y_đỉnh,cao], nhun:[luc], noi:[luc]} (robot AI tự vẽ) · `vi_tien` {hop_vi_tri:[x,y,w], bay} (tiền bay khỏi ví) · `dau_do` {hop_vi_tri:[x,y], text, giua, co} (con dấu đỏ đập xuống, rung cảnh).
  `chu_lon` {hop_vi_tri:[x,y,w], dong:[{text, luc, co, xoay}]} · `bang_tinh` {hop_vi_tri:[x,y,w,h], tieu_de, o:[ô…], cot, quet, gach} · `danh_sach_so` {hop_vi_tri:[x,y,w], co, muc:[{text, luc}]} (dòng trước mờ khi dòng sau hiện) · `nga_ba` {hop_vi_tri:[x,y,w,h], nhanh:[..], chon, chon_luc} · `anh` {hop_vi_tri:[x,y,w], src (file:///…), giua, xoay}.
  Mẫu: `D:\HA - AI Thực Chiến\thuc-thi\001_capcut-cli\ke-hoach-hh.json` (3 cảnh đầu video capcut-cli).
- Phụ đề chạy: khóa gốc `phu_de` = [[bắt đầu, kết thúc, "chữ [cam:…]"]], `phu_de_y` (mặc định 0.71), `phu_de_co`. Cụm tô màu ≤ 3 chữ không bị ngắt dòng.
- `giong` có thể là file video (lấy tiếng của nó); `do_dai` cắt ngắn để dựng thử.

## Nhân vật
Chọn nhân vật riêng bằng `"nhan_vat": "<ten>"` ở gốc kế hoạch → đọc `GOC\nhan-vat\<ten>\nhan-vat.svg` + `khop.json` (khớp, tâm mắt, tư thế thêm). Hiện có: `ha`.
Tư thế: `dung`, `chi` (chỉ sang phải), `chi_trai`, `gio_tay`, `dang_tay`, `chong_nanh`, `nhun_vai`, `vay_tay` (ha); tự nhún thở + chớp mắt; nhóm `nv-khuyuT`/`nv-khuyuP` trong SVG thì gập được khuỷu.
Thay nhân vật riêng: tách thành lớp (đầu, mắt, thân, tay trái, tay phải, chân – PNG nền trong hoặc SVG), ghi vị trí khớp vai/cổ, rồi thay phần `SVG` + `KHOP` trong `nhan-vat.js`.

## Còn làm tiếp
Thêm loại cảnh (chữ lớn, danh sách hiện dần, đồng hồ đo, cửa sổ chat gõ chữ, thẻ chia phần, chuyển cảnh), tiếng hiệu ứng (pop, whoosh) + nhạc nền.

## Âm thanh (am-thanh.js)
Nhạc nền `GOC\tai-nguyen\nhac\nen-vui.wav` (112 BPM, 68.6 s, lặp) + 9 tiếng hiệu ứng `GOC\tai-nguyen\am-thanh\` (pop, pop-cao, whoosh, dap, ding, go-phim, tien, tut, blip), tạo lại bằng `python -I scripts\tao_am_thanh.py`.
Tiếng tự gắn theo kiểu phần tử (xem hàm `suKien`). Khóa: `nhac`, `hieu_ung_tu_dong`, `hieu_ung`, `hieu_ung_am_luong`. Trộn lại riêng âm: `--am`.

## Nhép miệng · chuyển cảnh · emoji
- `render.js` → `mucMieng()` đo RMS giọng mỗi khung → `cfg.__mieng`; `engine/nhan-vat.js` thêm miệng mở cạnh `nv-mieng`; `engine/canh.js` `__toi` đặt độ mở. Khóa `nhep_mieng: false`.
- `engine/canh.js` `kieuChuyen/vao/ra`: `chuyen_canh` (cả video) hoặc `chuyen` (từng cảnh): mo, truot, phong, len, xoay, luan_phien (mặc định).
- `engine/emoji.js`: thay emoji bằng ảnh `node_modules/@twemoji/svg` (npm `@twemoji/svg@15`, đồ họa CC-BY 4.0). Emoji trong SVG dùng `EMOJI.svg(parent, x, y, co, ch, svgEl)`.
- `am-thanh.js`: nhạc đặt thấp hơn giọng `nhac.duoi_giong` dB (mặc định 13), hiệu ứng theo độ to giọng; in dòng mức sau mỗi lần trộn.

## Dùng chung cho mọi video (16/12/2026)
- `scripts/tao_giong.py` – giọng AI (edge-tts, bộ đệm theo lời, thử lại 8 lần, `tai-nguyen/doc-dung.txt`, atempo, nối, whisper).
- `scripts/ke_hoach.py` – lớp `KeHoach`: mốc chữ `T/C`, phụ đề, tô màu, `xuat()`. Mỗi video chỉ có `canh.py`.
- `render.js --soat` (engine `__soat`), `--bia` (engine `__bia`, khóa `bia`), dựng song song `--luong N` (mặc định nửa số lõi, ≤ 6).
- Khung ngang: khung dọc ảo (engine `__dung`, `#vung-ao`); `"ngang": "rieng"` để tự bố cục.
- `scripts/tao_am_thanh.py` – 9 tiếng hiệu ứng + 4 bài nhạc (nen-vui, nen-tap-trung, nen-cong-nghe, nen-cam-hung).

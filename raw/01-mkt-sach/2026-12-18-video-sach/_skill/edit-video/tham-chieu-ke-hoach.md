# Tham chiếu khóa ke-hoach.json theo phong cách / kiểu hook

Đọc file này khi dùng một phong cách hoặc kiểu hook có khóa riêng. Khóa chung (scenes, captions, chips, music, hook mặc định) ở mục 9 của SKILL.md. Mỗi phong cách có hồ sơ cùng tên trong `GOC\phong-cach\`.

## Khóa chung bổ sung (dùng được cho mọi phong cách)
- `stickers`: `[st, en, emoji, cx, cy, size?, angle?, "pulse"|"bob"|"pop"?]` sticker emoji viền trắng cắt dán ở câu trọng tâm (góc trên phải ~(880,330) để tránh mặt người); `chips[].rows` đổi vị trí hàng pop list (ví dụ `[1540, 1640]` dưới phụ đề khi cảnh trang sổ chiếm nửa trên); `music.fade_out`: số giây nhạc nhỏ dần cuối video (mặc định 2). `caption_style.weight`: `Bold` (mặc định) | `SemiBold` | `Regular` cho kiểu `pop`. `music.duck_threshold`/`duck_ratio` (mặc định 0.03/3): mức tự hạ nhạc khi có giọng — người dùng thấy nhạc bé thì dùng lufs -21 + 0.08/1.5 (nhạc ≈12 dB dưới giọng khi nói, không lấn giọng).
- `images`: `[st, en, file, cx, cy, w, h, anim?, sfx?, viền?]` ảnh rời viền vàng (bìa sổ…; viền `null` = ảnh PNG không viền, ví dụ dải băng cảnh báo – hook `GOC\hook\bang-canh-bao.md`); `texts`: `[st, en, text, cx, cy, size, [r,g,b], anim?]` chữ trơn viền đen; anim `drop` (rơi từ trên xuống, nảy nhẹ, 0.45s) dùng được cho `stickers`/`images`; `stickers` thêm phần tử thứ 9 = tiếng (null = im). Mẫu hook heo đất: `thuc-thi\TLH_12\_tmp\plan13.py`, hồ sơ `GOC\hook\heo-dat-dau-tu.md`.

## Khung khác 9:16 / không hook – khung-3-4-mo-bang-uu-dai (mẫu `thuc-thi\TLH_2\ke-hoach.json`)
- `"size": [1080, 1440]` – khung xuất (mặc định 1080x1920). Clip 9:16 tự phóng và cắt; `scenes[j].crop_y` (0 = giữ phần trên, 0.5 giữa, 1 = phần dưới) để giấu băng rôn/cờ hoặc giữ chữ quan trọng trong khung.
- `"caption_style": {"style": "light", "size": 46, "cy": 1130, "cy_cta": 1300}` – `light` = chữ đen in hoa trên hộp trắng mờ; `dark` (mặc định) = hộp xám chữ trắng.
- `"labels": [[start, end, "TEXT [e:🍜]", "vang"|"do", cy, size]]` – nhãn trên đầu cảnh: `vang` hộp vàng chữ đen (ưu đãi), `do` chữ đỏ viền trắng (lợi ích/nỗi đau). Hiện đúng lúc giọng đọc tới ý đó.
- `"x_marks": [[start, end, cx, cy, r]]` – dấu X đỏ lớn trên cảnh "cách cũ".
- `"music": {"drop": 0}` – không có hook thì nhạc vào thẳng phần chính.

## hook-phat-sang-canh-dai (mẫu `thuc-thi\TLH_3\ke-hoach.json`)
- Khóa cho phong cách "chữ khóa + hook phát sáng" (hook-phat-sang-canh-dai): `captions` có thể bỏ trống;
  `glow_texts`: `[st, en, [dòng…], cy, size?]` chữ trắng quầng sáng neon + vệt sáng lướt (thẻ `[xanh:…]` tô xanh ngọc);
  `keywords`: `[st, en, text, cy, size?]` chữ khóa vàng không hộp; `rings`: `[st, en, cx, cy, rx, ry]` vòng sáng cam (chỉ cảnh máy tĩnh);
  `end_card`: `{"start","end","lines","cy","size","arrow":[cx,cy,size]}` hộp ưu đãi trắng mờ chữ đỏ + mũi tên đỏ nhún.

## quay-tay-lien-mach-uu-dai-3d
- Phong cách quay-tay-lien-mach-uu-dai-3d (mẫu `thuc-thi\TLH_4\ke-hoach.json`): `caption_style.style: "pop"` = cụm phụ đề ngắn 1 dòng chữ trắng đậm viền tối, `[vang:…]` xanh viền vàng, `[do:…]` đỏ; `offer_texts`: `[st, en, text, cx, cy, size, "blue3d"|"white"]` chữ ưu đãi 3D lớn ("40%" xanh viền vàng, "freeship" trắng viền xanh).

## vlog-goc-hoc-tap-tuyet-chieu
- Phong cách vlog-goc-hoc-tap-tuyet-chieu (mẫu `thuc-thi\TLH_5\ke-hoach.json`): `tags`: `[st, en, text, cx, cy, size?, "white"|"red"|"orange"|"glow", anim?]` — `white` nhãn trắng chữ xám (dùng `[e:✅]`/`[e:❌]` đầu nhãn cho danh sách), `red` hộp đỏ đậm chữ trắng, `orange` băng vàng cam có ô chuông 🔔 + 🔥 (tiêu đề "1. …", "2. …"), `glow` chữ cam phát sáng ("Tuyệt chiêu"); `doodles`: `[st, en, x1, y1, x2, y2]` mũi tên trắng vẽ tay viền tối.

## podcast-loi-khuyen-nen-toi
- Phong cách podcast-loi-khuyen-nen-toi – khung podcast (mẫu `thuc-thi\TLH_6\ke-hoach.json`, sinh bởi `thuc-thi\TLH_6\_tmp\plan7.py`, vẽ bằng `SK\pod.py`): khóa `podcast` = `{"panel": [x0, y0, w, h]` (khung video bo góc, mặc định 9:16 738x1312 ở (171,195)), `"dim"` (làm tối cảnh, 0.45; `scenes[j].dim` riêng – cảnh sản phẩm ~0.8), `"header": ["GÓC ÔN THI ", "CÙNG CON"]` (vế 2 xanh lá), `"footer": [dòng 1, dòng 2]`, `"fonts": {"title","bold","text","italic","light"}` (đường dẫn .ttf, người dùng có thể đưa font riêng), `"mascot": {"file","h"}` (nhân vật góc dưới phải khung), `"cap_cy"`, `"cap_size"`, `"gfx": [[st, en, kind, {params}, anim?]]`, `"karaoke": [{"start","end","lines":[[từ…],[từ…]],"times":[giây từng từ]}]}`. `gfx` kind: `title` (text, cy, size, color xanh/vang/do/trang), `chip` (ô viền màu), `italic` (chữ nghiêng vàng), `qbox` (ô bo tròn viền xanh, `lines`), `card` (thẻ title + sub, `num` 1-2-3), `strike` (chữ gạch ngang), `bubble` (bong bóng thoại trắng), `arrow` (mũi tên xuống), `note` (2 dòng chữ nhỏ trái), `check` (ô ✅). Phụ đề chạy chữ: chữ đã đọc trắng, chưa đọc xám; 2 dòng cân, ngắt sau dấu phẩy. Font Roboto thiếu ký tự "→" – không dùng.

## neon-do-hoa-chia-phan
- Phong cách neon-do-hoa-chia-phan – neon chia phần (mẫu `thuc-thi\TLH_8\ke-hoach.json`, sinh bởi `thuc-thi\TLH_8\_tmp\plan10.py`, vẽ bằng `SK\neo.py`): khóa `neon` = `{"corner", "fonts": {"title","bold","text"}, "gfx": [[st, en, kind, {params}, anim?, sfx?]]}`; `scenes[j].box` = [x0,y0,x1,y1] khung bo góc chứa cảnh trên nền neon, cảnh `"file": null` = chỉ nền. `gfx` kind: `glow` (chữ phát sáng, color vang/xanh/hong/la/trang), `strike`, `emoji` (n bản), `arrow`, `frame` (viền neon theo box), `header` (chip môn + số lớn + tiêu đề + `sub` + `bar`), `bar`, `pill`, `edge` (cạnh tam giác i=0..2), `cap` (phụ đề 1 dòng trắng), `progress` (tam giác tiến độ k/n), `image` (nhân vật).

## do-hoa-giai-thich-nen-xanh-tim (mã cũ cat-ghep-010)
- Phong cách do-hoa-giai-thich-nen-xanh-tim – đồ họa giải thích nền xanh tím (mẫu `thuc-thi\TLH_14\ke-hoach.json` sinh bởi `_tmp\plan15.py`, vẽ bằng `SK\kk.py`): khóa `explainer` = `{"fonts": {"black","bold"}, "box": [x0,y0,x1,y1], "gfx": [[st, en, kind, {params}, anim?, sfx?]], "bubbles": [[giây, "chữ *cụm cam*"]]}`; cảnh nằm trong khung bo góc trên nền xanh tím, `"file": null` = chỉ nền. gfx kind: `corner`, `series`, `title`, `sub`, `frame`, `chip`, `steps` (thanh bước 1–2–3, `on`/`done`), `summary` (thẻ "Chụp màn hình nhé"), `row_check`, `pink`, `podium`, `qmark`, `confetti`, `image`. Phụ đề = bong bóng thoại cạnh nhân vật (`bubbles`, tự xuống dòng). Chi tiết: `GOC\phong-cach\do-hoa-giai-thich-nen-xanh-tim.md`. anim `up` (trồi từ dưới lên) dùng được cho mọi phần tử. `scenes[j].dim` > 1 làm sáng cảnh quá tối.

## Kiểu hook có khóa riêng
- `bar_chart` (hook so sánh điểm, mẫu `thuc-thi\TLH_11\ke-hoach.json` sinh bởi `_tmp\plan12.py`): `{"start","end","base","axis":[x1,x2],"unit","bar_w","bars":[[tên, giá trị, [r,g,b], giây mọc, giây hiện số, x]],"titles":[[giây, chữ, cy, cỡ, [r,g,b]]],"emoji":[giây, ký tự, cx, cy, cỡ]}` – trục trắng, cột bo góc mọc lên (tiếng whoosh), số nảy trên đỉnh; cảnh nền nên `dim` 0.5. Chỉ dùng con số có trong lời đọc. Hồ sơ kiểu hook: `GOC\hook\bieu-do-cot-tut.md`.
- `journey` (hook hành trình, mẫu `thuc-thi\TLH_10\ke-hoach.json` sinh bởi `_tmp\plan11.py`): `{"start","end","y","x1","x2","stops":[[giây, nhãn, [r,g,b], x]],"titles":[[giây, chữ, cy, cỡ, [r,g,b]]],"image":{"file","w","h","dy"}}` – đường kẻ trắng, chấm mốc nảy theo lời, ảnh (bìa sổ) trượt từ mốc này sang mốc kế. Hồ sơ: `GOC\hook\hanh-trinh-3-nam.md`.

---
name: "edit-video-sach"
description: "Dựng video ngắn dọc quảng cáo sách/sản phẩm ra MP4 hoàn chỉnh bằng cách cắt ghép clip theo giọng đọc (hook nảy, phụ đề, nhãn đặc điểm, chuyển cảnh, nhạc nền tự tạo), có nối đoạn sản phẩm; dùng cho mọi sản phẩm và phong cách."
---

# Edit video sách / sản phẩm

Skill dùng chung cho mọi cuốn sách, sản phẩm, kịch bản và phong cách, chỉ làm **dạng cắt ghép theo giọng đọc** (dạng câu chuyện AI/Veo đã bỏ 14/12/2026). Thông tin sản phẩm (tên, giá, đối tượng, nỗi đau, lợi ích, "Không được nói"…) nằm trong `product-marketing.md` của sản phẩm (xem mục Hồ sơ sản phẩm); phần riêng của dựng video (thư viện clip, ảnh, phong cách hay dùng) nằm trong `san-pham\<ma>.md` và **hồ sơ phong cách**, không nằm trong skill. Đầu ra luôn là một file MP4 hoàn chỉnh.

Bộ script dựng nằm trong `scripts\` cạnh file này (gọi là `SK`):
- `SK\whisper_words.py` – mốc thời gian từng từ (faster-whisper).
- `SK\dung.py` – dựng toàn bộ video cắt ghép từ `ke-hoach.json` (cảnh, chuyển cảnh, hook, phụ đề, nhãn, nhạc, hiệu ứng âm thanh, xuất).
- `SK\fx.py` – vẽ chữ/emoji/nhãn có hiệu ứng nảy (dùng bởi dung.py).
- `SK\nhac.py` – tự tạo nhạc nền (piano ấm áp, vui-hồi hộp, nhẹ nhàng) + hiệu ứng âm thanh (không bản quyền).
- `SK\pod.py`, `SK\neo.py`, `SK\kk.py` – vẽ đồ họa riêng cho phong cách podcast-loi-khuyen-nen-toi, neon-do-hoa-chia-phan, do-hoa-giai-thich-nen-xanh-tim (dung.py tự gọi khi ke-hoach.json có khóa `podcast` / `neon` / `explainer`).

Khóa `ke-hoach.json` riêng của từng phong cách và kiểu hook nằm ở `tham-chieu-ke-hoach.md` cạnh file này; chỉ đọc mục cần dùng.

## Thư mục gốc

`GOC` = `D:\CôngTy\Calude Edit\Video` (người dùng sửa dòng này nếu đổi máy). Bên trong:

```
GOC\
  san-pham\<ma>.md        hồ sơ dựng video (clip, ảnh, phong cách); thông tin sản phẩm ở .agents\VietBooks\<ma>\product-marketing.md
  phong-cach\<ten>.md     hồ sơ phong cách đã phân tích (phụ đề, màu, nhịp, cấu trúc)
  kho-phong-cach\         video mẫu gốc của các phong cách (tên file hoặc thư mục con = tên phong cách = tên hồ sơ trong phong-cach\, đặt theo mô tả phong cách, ví dụ hook-noi-dau-phu-de-hop-xam; mã cũ cat-ghep-… ghi trong dòng "Mã cũ" của hồ sơ)
  thuc-thi\<ma>_<so>\     thư mục làm việc của từng video (giọng đọc, clip lẻ, kế hoạch, file xuất), ví dụ thuc-thi\TLH_1
  xuat\                   bản cuối của mọi video: <ma>_<so>.mp4 (chép từ thuc-thi sau khi xuất)
  thu-vien\<ma>\          clip quay thật của từng sản phẩm + danh-muc-clip.md
  kho-canh\<ma>\          cảnh minh họa theo lời đọc (Douyin, TikTok, AI, tự quay) + danh-muc-canh.md + ten-goc.txt
  nhac\                   nhạc nền (kể cả nhạc tự tạo đã lưu), tên file có từ chỉ cảm xúc
  hook\                   thư viện kiểu hook: README.md (bảng tên kiểu) + <ten-kieu>.md (cách làm) + <ten-kieu>.png (ảnh mẫu); _tong-quan\ ảnh 5 kiểu gợi ý của từng video; _cong-cu\ script vẽ
  _skill\                 bản gốc của skill; _luu-cu\ chứa bản cũ và file tạm đã dọn
```

Thư mục hoặc file nào chưa có thì tạo khi cần. Đường dẫn có dấu và khoảng trắng nên luôn đặt trong ngoặc kép; file danh sách cho ffmpeg (concat) ghi UTF-8 và dùng tên file tương đối.

## Bước 0 – Gom thông tin (hỏi gộp một lần, chỉ hỏi thứ còn thiếu)

1. **Sản phẩm nào?** Nếu thư mục làm việc nằm trong `thuc-thi\` và có tên dạng `<ma>_<so>` (ví dụ `TLH_1`), lấy phần trước dấu `_` làm mã sản phẩm và dùng luôn, không hỏi lại. Nếu không suy ra được thì đọc danh sách `san-pham\`. Nếu chỉ có 1 sản phẩm thì dùng luôn. Nếu là sản phẩm mới thì tạo hồ sơ (xem mục Hồ sơ sản phẩm).
2. **Đầu vào:** giọng đọc (hoặc lời đọc/kịch bản) và clip lẻ → cắt ghép bám phụ đề. Không có gì thì tự viết kịch bản (mục Giọng đọc).
3. **Phong cách nào?** Liệt kê các phong cách có trong `phong-cach\` (đã phân tích) và `kho-phong-cach\` (chỉ có video mẫu, chưa có hồ sơ cùng tên), mỗi cái kèm mô tả 1 dòng, để người dùng chọn hoặc gọi theo tên.
   - Phong cách đã có hồ sơ → dùng luôn.
   - Phong cách chỉ có video mẫu trong kho → tự chạy mục Học phong cách trước, rồi dùng.
   - Người dùng đưa video mẫu mới → chép vào `kho-phong-cach\` và học phong cách.
   - Chưa có phong cách nào → dùng mặc định ở cuối file này.
4. **Tỉ lệ và độ dài:** theo hồ sơ phong cách (ví dụ khung-3-4-mo-bang-uu-dai là 3:4 → 1080x1440), không ghi thì dọc 9:16; độ dài theo kịch bản hoặc giọng đọc. Chỉ hỏi nếu người dùng nhắc tới nền tảng khác hoặc giới hạn thời lượng.
5. **Đoạn nối sản phẩm:** dùng đoạn dựng sẵn (`noi-*.mp4` trong thư viện), dựng mới từ clip lẻ, hay không nối (kịch bản/giọng đọc đã có sản phẩm).
6. **Kêu gọi mua / ưu đãi:** người dùng báo riêng từng video. Không bao giờ tự đặt con số; không có thì dùng câu kêu gọi trong hồ sơ sản phẩm.

Ghi mọi lựa chọn vào đầu `ke-hoach.md` trong thư mục làm việc.

## Kiểm tra công cụ

- FFmpeg (bản full có `zscale`, `xfade`); Python với `faster-whisper`, `edge-tts`, `numpy`, `Pillow`. Kiểm tra bằng `python -c "import faster_whisper, edge_tts, numpy, PIL"`; thiếu gói nào thì cài gói đó.
- Font: `C:\Windows\Fonts\bahnschrift.ttf` (chữ, biến thể SemiBold/Bold Condensed) và `seguiemj.ttf` (emoji màu). Máy khác thiếu font thì báo và chọn font condensed hỗ trợ tiếng Việt thay thế.
- Giọng edge-tts: `vi-VN-HoaiMyNeural` (nữ), `vi-VN-NamMinhNeural` (nam). faster-whisper dùng model `medium`, `compute_type="int8"` khi không có GPU.

---

## Dạng cắt ghép theo giọng đọc

Toàn bộ quy tắc dưới đây rút từ góp ý thật của người dùng; làm đúng ngay từ bản đầu, không chờ góp ý lại.

### 1. Giọng đọc
- Có file âm thanh trong thư mục thì dùng; chỉ có lời đọc thì tạo bằng edge-tts theo giọng trong hồ sơ phong cách.
- **Không có cả giọng đọc lẫn kịch bản → tự viết kịch bản** rồi mới tạo giọng:
  1. Lấy khung từ hồ sơ phong cách: thứ tự các phần, tỉ lệ thời gian, số lần nhắc ưu đãi, ngôi xưng (ví dụ nói với "bố mẹ", gọi "con"), độ dài video mẫu. Nếu hồ sơ chưa có lời mẫu thì cho whisper nghe video mẫu để lấy.
  2. Viết lời **mới** theo khung đó, nội dung lấy từ hồ sơ sản phẩm (nỗi đau, lợi ích, cách dùng, hook có sẵn); không chép câu của video mẫu. Ưu đãi chỉ dùng thông tin người dùng đưa. Con số trong video mẫu mà hồ sơ không có (ví dụ "66 chuyên đề") thì không dùng.
  3. Độ dài: đếm chữ, chia cho tốc độ đọc trong hồ sơ phong cách (thường ~3.6 chữ/giây) để khớp độ dài mẫu ±10%.
  4. Kiểm theo mục "Không được nói"; số và giá viết sao cho TTS đọc đúng ("169 nghìn", "miễn phí vận chuyển" thay vì "169K", "freeship").
  5. Lưu `kich-ban.md` dạng bảng: # | Lời đọc | Nhãn/chữ nhấn | Cảnh gợi ý (`lib:` / `kho:`). Duyệt lời đọc cùng **Gói duyệt** (bước 1), không hỏi riêng.
  6. Duyệt xong → tạo giọng edge-tts, lưu `giong-doc.mp3`, rồi làm tiếp như có giọng đọc (phụ đề lấy chữ đúng từ kịch bản).
- **Tạo giọng AI:** tốc độ bình thường (`+0%`), tạo **từng câu rồi ghép, nghỉ 0.45s giữa câu** (0.6s sau câu mở đầu); dịch vụ edge-tts hay ngắt kết nối → thử lại nhiều lần, chờ tăng dần.
- Chạy `python -I "SK\whisper_words.py" giong-doc.mp3 _tmp\whisper-giong.json` → có câu + "từ|giây".
- **Cắt câu quảng cáo của dịch vụ đọc** (ví dụ "Nội dung audio được sản xuất bởi …") ở cuối/đầu: đặt `voice.cut_end` trước câu đó.
- **Đối chiếu lời đọc với mục "Không được nói"** của hồ sơ sản phẩm (hứa điểm, con số không căn cứ, "số 1"…). Câu vi phạm → nêu rõ và hỏi trong Gói duyệt (bước 5): cắt câu đó (đề xuất), giữ nguyên, hoặc lồng lại. Làm theo lựa chọn của người dùng.

### 2. Phụ đề
- Chữ theo kịch bản nếu có (sửa lỗi whisper nghe nhầm, ví dụ "trồng sách" → "chồng sách"), thời gian theo whisper.
- Mỗi khối phụ đề 1–2 dòng, mỗi dòng 3–7 chữ, bắt đầu đúng giây của từ đầu tiên, kết thúc khi khối sau bắt đầu.
- Tô màu theo hồ sơ phong cách: `[vang:…]` lợi ích/tên sản phẩm, `[do:…]` nỗi đau/lỗi; tối đa 2 cụm/khối.
- **Emoji tiết chế:** chỉ 6–8 emoji cho cả video, đặt cuối khối ở điểm nhấn thật (tên sản phẩm 📘, lợi ích chính ✅, tính năng nổi bật ⚡, cảnh báo ⚠️, hành động 🔍, kêu gọi 👇, ưu đãi 🔥). Không gắn emoji cho mọi câu — người dùng đã chê "quá nhiều" khi có 31.
- Không hiện hộp phụ đề trong đoạn hook. Ở cảnh kêu gọi cuối có chữ ưu đãi in sẵn thì hạ phụ đề xuống (`cta_from`) để không đè.

### 3. Danh mục clip
- Với mỗi clip mới: lấy 3 khung hình, xem, ghi mô tả ngắn vào `danh-muc-clip.md` của nơi chứa clip. Danh mục đã có thì chỉ bổ sung clip mới.
- **Clip có nhiều cảnh bên trong** (ghép sẵn): xem dải khung 4 hình/giây để tìm mốc đổi cảnh, ghi mốc vào danh mục (ví dụ "0–3.0s viết vở; 3.25s→ lớp học").
- **Clip có khung lỗi** (lẫn giao diện phần mềm dựng, khung đen, con trỏ chuột): ghi "⚠ chỉ dùng đoạn …" vào danh mục và chỉ cắt đoạn sạch.
- **Kho cảnh** (`kho-canh\<ma>\`): cảnh người/bối cảnh minh họa lời đọc (lớp học, học khuya, áp lực, điểm kém…), danh mục riêng `danh-muc-canh.md`. Khi người dùng thả clip mới vào kho:
  - Đổi tên theo nội dung `<chủ đề>_<hành động>_<nguồn>_<số>.mp4` (nguồn: dou, tiktok, ai, tuquay, khac), ghi tên gốc vào `ten-goc.txt`. Tên tải từ Douyin thường dài hàng trăm ký tự tiếng Trung, làm hỏng lệnh; đổi bằng PowerShell `Rename-Item -LiteralPath`.
  - Xem dải 6 khung hình + dò điểm đổi cảnh (`select='gt(scene,0.35)'`), ghi vào danh mục: nội dung, hợp câu nói về gì, độ dài/độ nét, đoạn dùng, mức hợp bối cảnh Việt (✅ / ⚠ cắt cận được / ❌ lộ rõ), cột "Đã dùng ở".
  - Đánh dấu **không dùng**: clip có sản phẩm của shop khác, phụ đề/watermark in sẵn không cắt được.
  - Cập nhật mục "Còn thiếu" cuối danh mục.
- Ghi chú clip nào **quay HDR** (ffprobe `color_transfer=arib-std-b67` hoặc `smpte2084`, thường là .MOV iPhone): `dung.py` tự chuyển dải màu sang SDR; nếu không chuyển, hình bị bạc, nhòe sáng.

### 4. Ghép clip với câu
- Mỗi câu chọn clip đúng nghĩa nhất: câu nỗi đau → cảnh minh họa nỗi đau; câu về sản phẩm → cảnh sản phẩm khớp đúng chi tiết được nhắc (trang Dễ sai khi nói "lỗi dễ sai", tab 3 môn khi nói "Toán – Lý – Hóa").
- Nguồn clip theo thứ tự: thư mục làm việc → `thu-vien\<ma>` cho cảnh **sản phẩm** → `kho-canh\<ma>` cho cảnh **minh họa** (hook, nỗi đau, bối cảnh). Thư mục làm việc chỉ có giọng đọc vẫn dựng được: lấy hết từ thư viện + kho cảnh.
- Tìm cảnh trong kho theo cột "Hợp câu nói về" của `danh-muc-canh.md`; ưu tiên ✅, rồi ⚠ (cắt cận/phóng để giấu chữ Trung); ❌ không dùng (nếu không còn cảnh nào thì báo là câu thiếu clip).
- Tránh lặp: trong một video không dùng một đoạn hai lần; ưu tiên cảnh chưa có trong cột "Đã dùng ở". Sau khi xuất, ghi tên video vào cột đó cho mỗi cảnh đã dùng.
- **Nhịp chậm, không vội** (người dùng góp ý 08/12/2026: video cắt quá nhanh, người xem chưa kịp hình dung): mỗi cảnh **tối thiểu 2.5s, trung bình 4–5s**; thường một câu lời đọc = một cảnh, câu dài lắm mới chia 2. Đổi cảnh trong khoảng nghỉ giữa câu, không giữa cụm từ. Không dùng chuỗi cắt nhanh dưới 1s (kể cả khi liệt kê Toán/Lý/Hóa — để một cảnh lật/chỉ tab là đủ). Clip ngắn hơn câu thì làm chậm tối đa 0.85x hoặc nối thêm clip.
- Nhãn trên màn hình cũng giữ lâu: mỗi nhãn ≥ 2s, ưu tiên một nhãn cho cả câu thay vì đổi theo từng vế.
- Hai cảnh mở đầu (hook) bật `pushin` (zoom chậm vào).
- Câu nào không có clip phù hợp → liệt kê trong **Gói duyệt** (bước 5), mỗi câu kèm 2 lựa chọn: (a) cảnh gần nghĩa nhất có sẵn kèm đoạn cắt; (b) mô tả cảnh cần tìm thêm trên Douyin/quay thêm (hành động, góc máy, 3–8s, dọc).
- Tắt tiếng gốc của clip trừ khi người dùng muốn giữ.

### 5. Hook (0 → lúc lộ sản phẩm)
- **Chọn kiểu hook:** lệnh edit có dòng `Hook: <ten-kieu>` → đọc `GOC\hook\<ten-kieu>.md` và làm đúng theo đó, thay chữ/số theo câu mở đầu của giọng đọc. Không ghi → đưa 5 kiểu bằng ảnh ở **Gói duyệt** bước 2 (cách vẽ, lưu kiểu mới, xử lý kiểu ⏳ đều ở đó). Luôn tuân thủ "Không được nói", không tự đặt số.
- **Hook mặc định** (khi phong cách không quy định hook riêng và người dùng không chọn kiểu khác):
  - Hai khối chữ ở 1/4 trên khung: khối **đỏ** chữ trắng (ngữ cảnh/con số, ví dụ "HỌC 3 NĂM") nảy vào trước, khối **vàng** chữ đen là câu hỏi gây sốc có 1 emoji (ví dụ "QUÊN TRONG 3 GIÂY? 😱") nảy vào sau 0.45s và đập nhịp nhẹ suốt hook.
  - Dòng dưới (chữ trắng viền đen, ~61% chiều cao) bám đúng lời đọc, đổi 1–2 lần theo câu nói (ví dụ "Học trước – quên sau" → "Mất điểm vì lỗi sai đáng tiếc ❌").
- Mọi kiểu hook kết thúc đúng lúc giọng giới thiệu sản phẩm; tại đó có tiếng dồn lên (riser) + "bùm" (impact) và chuyển cảnh phóng to.

### 6. Nhãn đặc điểm (đoạn liệt kê tính năng / cách dùng)
- **Không dùng bảng/thẻ lớn** — người dùng chê che mất sản phẩm, và khung bảng trống hiện trước khi giọng đọc nhắc tới.
- Mỗi đặc điểm là một **nhãn nhỏ** (emoji + 2–4 chữ), xếp 2 cột × tối đa 2 hàng **ngay TRÊN phụ đề** (y ≈ 1030 và 1140 trên khung 1080x1920).
- Nhãn chỉ nảy lên khi **cả giọng đọc lẫn phụ đề đã tới đúng chữ đó** (dung.py tự lấy max(giây của từ, lúc khối phụ đề chứa nó bắt đầu)); giữ đến hết đoạn để thành danh sách tăng dần.
- Màu: nền vàng chữ đen cho lợi ích; nền đỏ chữ trắng cho cảnh báo / "cách cũ" / con số nhấn (ví dụ "⚠️ Lỗi dễ sai", "🚫 Không lật chồng sách", "3 NĂM ➡️ 1 CUỐN").

### 7. Chuyển cảnh (hình + tiếng)
- Không cắt thẳng toàn bộ. Dùng `xfade` 0.3s; `dung.py` kéo dài cảnh trước 0.3s nên mốc cảnh sau vẫn đúng lời đọc.
- **Đa dạng theo nội dung**, không lặp một kiểu; mỗi kiểu một tiếng riêng, vài chỗ để im:

| Tình huống | `trans` | `sfx` |
|---|---|---|
| Lộ sản phẩm / bìa sổ | `zoomin` | `tr_zoom` |
| Sang cảnh lật trang, giấy | `hlslice`, `coverleft` | `tr_paper` |
| Cảnh thường | `smoothup`/`smoothdown`, `slideleft`, `revealright`, `diagtl` | `tr_low`, `tr_b`, `tr_a` |
| Cảm xúc → hành động | `hblur` | `tr_soft` |
| Bỏ điện thoại/laptop (số → giấy) | `pixelize` | `tr_glitch` |
| Đoạn nhấn "đặc biệt", phụ huynh | `radial`, `circleopen` | `tr_shimmer` |
| Đổi nhịp sang "cách dùng" | `squeezeh` | `tr_thump` |
| Sang cảnh lộn xộn / "cách cũ" | `hrwind` | `tr_wind` |
| Chuyển nhẹ, nối ý | `fade`, `fadegrays`, `vertopen` | `null` (im) |
| Vào cảnh ưu đãi cuối | `fadewhite` | `tr_flash` (+ `ding`) |

### 8. Nhạc nền và hiệu ứng âm thanh
- **Chọn nhạc ở Gói duyệt bước 4.** Người dùng chọn bài trong `nhac\` → `music.file`; chọn nhạc tự tạo hoặc không chọn gì → `nhac.py` tạo (dung.py tự gọi), kiểu theo hồ sơ phong cách.
- **Nhạc tự tạo mặc định:** piano ấm áp, truyền cảm hứng 84 BPM có vang. Hook: Am–F–Dm–E căng, tích tắc + nhịp tim khẽ → "drop" sang C–G/B–Am–F đúng lúc lộ sản phẩm → thêm nhịp nhẹ → chuông từ `lifts[0]` (đoạn "đặc biệt") → cao trào từ `lifts[1]` (đoạn kêu gọi) → kết ngân hợp âm C, mờ 2s. Người dùng đã chê bản pop/EDM 100 BPM là chưa hợp.
- **Kiểu nhạc thứ hai** `music.style: "vui-hoi-hop"`: vui tươi + hồi hộp 128 BPM (dây gảy pizzicato, marimba, búng tay, tích tắc ở hook), dùng cho hook-phat-sang-canh-dai hoặc khi người dùng muốn nhạc nhộn hơn. Mặc định vẫn là piano ấm áp.
- **Kiểu nhạc thứ ba** `music.style: "nhe-nhang"`: nhẹ nhàng 70 BPM (đàn phím điện Rhodes, bass ngân, trống chổi nhẹ vào từ `drop`), dùng cho quay-tay-lien-mach-uu-dai-3d.
- Muốn dùng nhạc có sẵn: `music.file` (file trong `nhac\`), vẫn tự lặp/mờ cuối.
- **Mức âm** (đã chỉnh theo góp ý): giọng -14 LUFS; nhạc `lufs` -23.5 trước khi trộn (≈12–14 dB dưới giọng, -31 là quá bé) và tự giảm khi có tiếng nói; hiệu ứng `sfx_db` -17 dB (−9 dB là quá to). Tiếng "pop" cho mỗi chữ/nhãn nảy, "ding" ở cảnh ưu đãi.
- Lưu bản nhạc đã tạo vào `nhac\` với tên có từ cảm xúc để dùng lại.

### 9. ke-hoach.json (đầu vào của dung.py)
Lập song song với bảng trong `ke-hoach.md`. Thời gian tính theo giọng đọc gốc (giây). Đường dẫn tương đối thư mục làm việc; `lib:<tên>` = file trong thư viện (`library`), `kho:<tên>` = file trong kho cảnh (`scene_bank`).

```json
{
 "library": "D:\\CôngTy\\Calude Edit\\Video\\thu-vien\\TLH",
 "scene_bank": "D:\\CôngTy\\Calude Edit\\Video\\kho-canh\\TLH",
 "voice": {"file": "giong-doc.mp3", "cut_end": 73.5},
 "out": "TLH_1-final.mp4",
 "transition_dur": 0.3,
 "hook": {"top": "HỌC 3 NĂM", "main": "QUÊN TRONG 3 GIÂY? [e:😱]", "end": 8.92,
          "lines": [[3.8, 6.84, "[do:Học trước – quên sau]"], [6.84, 8.92, "[do:Mất điểm] vì lỗi sai đáng tiếc [e:❌]"]]},
 "scenes": [
  {"start": 0, "end": 4.4, "file": "1.mp4", "src": [0, 4.4], "pushin": true},
  {"start": 4.4, "end": 8.92, "file": "2.mp4", "src": [0, 4.52], "pushin": true, "trans": "hblur", "sfx": "tr_soft"},
  {"start": 62.4, "end": 66.3, "file": "17.mp4", "src": [0.4, 4.3], "trans": "diagtl", "sfx": "tr_b", "src_max": 4.4},
  {"start": 66.3, "end": 70.0, "file": "lib:chi-but-tab-3-mon.mp4", "src": [0.2, 3.9], "trans": "hlslice", "sfx": "tr_paper"}
 ],
 "captions": [[8.92, ["thì ba mẹ đừng bỏ qua", "cuốn [vang:sổ tay công thức] [e:📘]"]]],
 "caption_end": 73.4, "cta_from": 70.0,
 "chips": [{"end": 37.76, "items": [["[e:⚡] Mẹo nhanh", 33.7, "vang"], ["[e:⚠️] Lỗi dễ sai", 35.82, "do"]]}],
 "music": {"lifts": [30.62, 62.4], "lufs": -23.5, "sfx_db": -17, "file": null},
 "sfx_extra": [[70.0, "ding"]]
}
```
- `scenes[j].trans`: kiểu chuyển cảnh **vào** cảnh j (`null` = cắt thẳng); `sfx`: tiếng chuyển cảnh (`null` = im). `src_max`: giới hạn đọc nguồn khi kéo dài 0.3s cho chuyển cảnh (dùng khi ngay sau đoạn cắt trong clip là cảnh khác hoặc khung lỗi).
- Văn bản hỗ trợ thẻ `[vang:…]`, `[do:…]`, `[e:😀]`.
- Ví dụ trên chỉ để minh họa cấu trúc; mỗi cảnh vẫn theo luật nhịp chậm (≥2.5s). Mẫu đầy đủ đã chạy thật: `GOC\thuc-thi\TLH_1\ke-hoach.json` (9:16, hook) và `GOC\thuc-thi\TLH_2\ke-hoach.json` (3:4, nhãn trên đầu, kịch bản tự viết), `GOC\thuc-thi\TLH_3\ke-hoach.json` (9:16, hook phát sáng + chữ khóa, không phụ đề chạy). Mẫu của từng phong cách khác: xem `tham-chieu-ke-hoach.md`.
- `scenes[j].zoom` (+ `zoom_x`, `zoom_y` 0..1): phóng cố định để giấu chi tiết lạ (cờ, băng rôn chữ Trung), ví dụ `zoom 1.35, zoom_y 1` giữ phần dưới.
- Không dùng `trans: "dissolve"` (xfade ra hạt nhiễu lấm tấm); hòa tan mềm dùng `fade`.
- Clip nguồn có đoạn tự tối/mờ dần (fade có sẵn trong clip) → đo độ sáng (`scale=1:1`, `-pix_fmt gray`) và chọn `src` tránh đoạn đó.

### 10. Dựng
`python "SK\dung.py" "<thư mục làm việc>\ke-hoach.json"` (thêm `--reseg` khi đổi cảnh/nguồn; `--chi-am-thanh` khi chỉ sửa nhạc/hiệu ứng, giữ hình). Chỉ chạy sau khi Gói duyệt đã được duyệt.

---

## Nối sản phẩm

- **Đoạn dựng sẵn:** nối nguyên file `noi-*.mp4` trong thư viện; chỉ thêm chữ ưu đãi nếu đoạn đó chưa có.
- **Dựng mới cho khớp với phần đầu:**
  1. Đọc phần đầu (thoại hoặc phụ đề) để tìm nỗi đau / vấn đề chính.
  2. Viết lời đọc nối 15–40 giây trả lời đúng vấn đề đó, lấy lợi ích từ hồ sơ sản phẩm. Thứ tự: giới thiệu sản phẩm → lợi ích khớp vấn đề → cách dùng → gọi đúng đối tượng → kêu gọi mua.
  3. Có file giọng đọc riêng cho đoạn nối thì dùng, không thì tạo bằng edge-tts.
  4. Chọn clip trong thư viện theo từng câu như dạng cắt ghép.
  5. Cảnh cuối: sản phẩm rõ nét kèm kêu gọi mua (clip ưu đãi có chữ sẵn thì dùng, không chèn chữ trùng).

## Gói duyệt TRƯỚC khi dựng (bắt buộc – người dùng yêu cầu 10/12/2026, sửa 14/12/2026)

Mỗi khi người dùng ra lệnh edit một video, trước khi dựng phải gửi gói duyệt theo đúng thứ tự dưới đây, ghi vào `kich-ban.md`, rồi **dừng chờ duyệt**:

1. **Phụ đề – chỉ khi thư mục làm việc KHÔNG có file giọng đọc** (không có `giong-doc.*` hay file âm thanh giọng nào): đưa toàn bộ lời đọc thành **một đoạn văn trên một dòng** để duyệt trước khi tạo giọng. Đã có giọng đọc thì **không** in đoạn phụ đề ra chat; chỉ ghi vào `kich-ban.md`, và báo riêng chỗ cần quyết (câu vi phạm "Không được nói", chữ whisper nghe nhầm đã sửa).
2. **5 kiểu hook bằng ảnh** cho câu mở đầu (0 → hết câu đầu):
   - Đọc `GOC\hook\README.md`; chọn/nghĩ ra **5 kiểu khác nhau** hợp nội dung câu mở đầu (được dùng kiểu cũ trong `hook\` nếu hợp, ghi rõ tên kiểu cũ).
   - Vẽ mỗi kiểu 1 khung 1080x1920 trên cảnh thật trong thư viện/kho cảnh (chữ, số đúng theo lời đọc; không tự đặt số; tuân thủ "Không được nói"), ghép thành 1 ảnh tổng quan `hook-goi-y-<ma>_<so>.png` trong thư mục làm việc, gửi bằng SendUserFile kèm 1–2 dòng mô tả chuyển động + tiếng của từng kiểu, bám giây lời đọc. Mẫu script vẽ: `GOC\hook\_cong-cu\ve-hook-TLH_10.py`, `ve-anh-mau-hook.py` (Bahnschrift không có ✓ ✗ ✔ → dùng ảnh emoji; ô trong suốt vẽ trên lớp riêng rồi `alpha_composite`).
   - **Kiểu mới** (không trùng kiểu nào đã có trong `hook\`) → lưu ngay `hook\<ten-kieu>.md` (ý tưởng, câu mở đầu hợp, diễn biến bám lời, cảnh nền, kỹ thuật/khóa json, trạng thái) + `hook\<ten-kieu>.png` + 1 dòng vào bảng README (⏳ nếu dung.py chưa dựng được). **Trùng kiểu cũ → không lưu thêm** (chỉ khác cảnh/chữ thì thêm ảnh `<ten-kieu>-2.png` + 1 dòng "Biến thể" trong file .md cũ). Ảnh tổng quan chép thành `hook\_tong-quan\_tong-quan-<ma>_<so>.png`.
   - Kiểu được chọn dùng cho timeline; kiểu ⏳ được chọn → thêm khóa vào dung.py, sửa file .md + README thành ✅, ảnh mẫu thay bằng khung thật của video.
3. **Timeline dạng bảng chữ – KHÔNG tạo ảnh** (người dùng yêu cầu 14/12/2026, bỏ bản ảnh storyboard): gửi thẳng trong chat bảng markdown **Thời gian | Lời đọc | Cảnh (nguồn · đoạn) | Chuyển cảnh + tiếng | Chữ / nhãn / sticker (kèm giây hiện)**, mỗi cảnh 1 dòng, cảnh hook ghi rõ kiểu hook. Mốc theo whisper nếu đã có giọng; chưa có thì ghi "ước tính". Ghi cùng bảng vào `kich-ban.md`.
4. **Gợi ý nhạc nền** (sau timeline) – trừ khi lệnh đã có `Nhạc nền: <file>` (khi đó chỉ ghi file vào kế hoạch):
   - Xem các bài trong `GOC\nhac\` (tên có từ cảm xúc; đo nhanh nhịp/độ dài bằng ffprobe/librosa nếu cần) và video nào đã dùng bài nào (`ke-hoach.md` các video gần nhất); đề xuất 1 bài chính + 1–2 phương án, mỗi bài 1 dòng lý do (hợp nhịp phong cách, cảm xúc lời đọc, chưa dùng gần đây).
   - Kèm **từ khóa tìm nhạc** để người dùng tự tìm (tiếng Anh, 3–5 cụm, ví dụ "warm inspirational piano 80 bpm", "upbeat ukulele vlog no vocals") + nhịp/cảm xúc gợi ý; nhạc không lời, có quyền dùng (thư viện âm thanh TikTok/CapCut, YouTube Audio Library…).
5. **Việc cần quyết + gợi ý bổ sung** (gộp vào cùng gói, không hỏi vòng riêng):
   - Việc bắt buộc quyết: câu vi phạm "Không được nói" (cắt – đề xuất / giữ / lồng lại), câu thiếu clip (lựa chọn a/b ở mục 4).
   - 3–5 gợi ý **cụ thể cho video này**, mỗi gợi ý 1 dòng kèm lý do: cảnh trước – sau / cách cũ – cách mới; nhãn nhấn ở câu quan trọng; rút đoạn kéo dài, đẩy đoạn hay lên sớm; cảnh kêu gọi rõ hơn (chỉ dùng thông tin người dùng đã đưa); bằng chứng xã hội (chỉ khi có số liệu thật); điểm lệch so với phong cách đã chọn.
6. **Hỏi duyệt một lần** bằng công cụ hỏi dạng lựa chọn: kiểu hook, nhạc (nếu chưa chỉ định), các việc bắt buộc quyết, gợi ý muốn áp dụng (cho chọn nhiều, kèm ô nhập riêng), và duyệt timeline. Chỉ khi người dùng duyệt ("được rồi", "duyệt", "ok", chọn kiểu…) mới lập `ke-hoach.md` / `ke-hoach.json` theo đúng lựa chọn và dựng luôn, không hỏi thêm. "Dựng luôn" → dựng theo timeline đã gửi. Góp ý → sửa rồi gửi lại phần bị đổi (bảng timeline mới).
7. Gợi ý được chọn mang tính lâu dài → sau khi xuất, hỏi có lưu vào hồ sơ phong cách không.

## Dựng và xuất

- Áp dụng hồ sơ phong cách + các bổ sung đã duyệt.
- **Kỹ thuật** (dung.py đã làm sẵn): mọi clip về 1080x1920, 30fps, phóng và cắt giữa cho đầy khung; clip HDR chuyển dải màu `tonemap=mobius` + làm nét nhẹ; chữ vẽ bằng Pillow (Bahnschrift + Segoe UI Emoji) gộp thành **một** luồng phủ qtrle (không nạp hàng chục ảnh lặp vào ffmpeg — dễ hết bộ nhớ); hình và tiếng xử lý riêng rồi ghép (`-c:v copy`); xuất H.264 CRF 20, AAC 192k, -14 LUFS, đỉnh ≤ -1.5 dB. FFmpeg 9 dùng `-/filter_complex <file>` thay cho `-filter_complex_script`. Whisper lỗi `metadata_errors` của PyAV → whisper_words.py đã giải mã bằng ffmpeg.
- **Tự kiểm tra:**
  - Thời lượng **luồng hình** (ffprobe `-select_streams v -count_packets`), không chỉ thời lượng file — file có thể dài theo tiếng trong khi hình bị cụt.
  - Xem khoảng 10 khung rải đều + khung giữa mỗi chuyển cảnh (lưu PNG, không JPG): phụ đề/nhãn không che sản phẩm và mặt người, không tràn khung, dấu tiếng Việt và emoji hiển thị đúng, cảnh khớp lời, màu clip HDR tự nhiên.
  - Đo LUFS tổng và mức nhạc ở khoảng lặng giọng (≈12–14 dB dưới giọng).
- Chép bản cuối sang `GOC\xuat\<ma>_<so>.mp4` (bản sửa thì ghi đè bản trong `xuat\`; file trong `thuc-thi` giữ nguyên).
- Báo ngắn: đường dẫn, thời lượng, số cảnh, chỗ chưa ổn, và nói rõ phần âm thanh mới được đo chứ chưa được nghe.
- Mỗi lần sửa theo góp ý: ghi "Bản sửa N" vào cuối `ke-hoach.md`.

---

## Hồ sơ sản phẩm (`san-pham\<ma>.md`)

**Thông tin sản phẩm có một nguồn duy nhất:** `D:\MKT-BOOKS\Skill_\.agents\VietBooks\<ma>\product-marketing.md` (bối cảnh marketing, dùng chung với các skill marketing khác). Ở mọi chỗ trong skill này nói "lấy từ hồ sơ sản phẩm" (tên, giá/ưu đãi, đối tượng, nỗi đau, lợi ích, cách dùng, hook có sẵn, câu kêu gọi mặc định) thì đọc file đó. Mục **"Không được nói"** = phần **Words to avoid** + **Never use** của file đó; hook, angle, câu kêu gọi, chữ chèn cảnh cuối nằm ở mục **Video & Creative**. Con số chỉ dùng khi có trong file đó.

`san-pham\<ma>.md` chỉ giữ phần riêng của dựng video:

```
# <Tên sản phẩm> — hồ sơ dựng video
- Mã: <ma>  (thư viện clip: thu-vien\<ma>)
## Thông tin sản phẩm: KHÔNG ghi ở đây
→ D:\MKT-BOOKS\Skill_\.agents\VietBooks\<ma>\product-marketing.md
## Phần riêng của dựng video
### Ảnh sản phẩm thật: <đường dẫn>
### Phong cách hay dùng: <ten>
```

Sản phẩm mới chưa có `product-marketing.md`: báo người dùng chạy `/product-marketing` cho sản phẩm đó trước (hoặc đưa bảng phân tích sản phẩm để tạo), rồi mới tạo hồ sơ dựng video. Thông tin sản phẩm mới phát sinh khi dựng (ví dụ ưu đãi mới, claim cấm mới) thì đề xuất ghi vào `product-marketing.md`, không ghi vào `san-pham\<ma>.md`. Hai file lệch nhau thì hỏi người dùng.

## Học phong cách từ video mẫu (`phong-cach\<ten>.md`)

Video mẫu nằm trong `kho-phong-cach\` (một phong cách có thể có nhiều video mẫu trong cùng thư mục con — khi đó phân tích tất cả và rút ra điểm chung). Chạy mục này khi người dùng nói "học phong cách này", khi đưa video mẫu mới, hoặc khi chọn một phong cách trong kho chưa có hồ sơ:
1. Dò điểm chuyển cảnh (`select='gt(scene,0.2)'`), lấy bảng khung hình 1 khung/2 giây, xem cận 2–3 khung để đo cỡ chữ/vị trí, nghe lời bằng whisper_words.py.
2. Rút ra và ghi vào hồ sơ:
   - Cấu trúc nội dung theo từng phần (ví dụ: hook → nỗi đau → sản phẩm → lợi ích → cách dùng → kêu gọi) và tỉ lệ thời gian mỗi phần
   - Nhịp cắt: độ dài cảnh trung bình, ngắn nhất, dài nhất
   - Phụ đề: font, màu chữ, nền, vị trí, số dòng, cỡ chữ
   - Quy tắc tô màu từ khóa
   - Hook, chữ nhấn, nhãn, cảnh kêu gọi cuối
   - Chuyển cảnh, giọng đọc, loại nhạc
3. Đưa bản tóm tắt cho người dùng duyệt rồi mới lưu vào `phong-cach\<ten>.md`, ghi kèm đường dẫn video mẫu gốc và mô tả 1 dòng.
4. Khi người dùng thêm video mẫu mới vào một phong cách đã có, hỏi có cập nhật hồ sơ không trước khi sửa.

## Phong cách mặc định (khi chưa có hồ sơ phong cách nào)

- Phụ đề Bahnschrift SemiBold Condensed trắng trên hộp xám mờ bo góc, tâm ~68% chiều cao, 1–2 dòng.
- Từ khóa: đỏ cho nỗi đau và con số, vàng cho lợi ích và tên sản phẩm; 6–8 emoji cả video.
- Hook 2 khối đỏ + vàng nảy ở 1/4 trên khung, dòng dưới bám lời đọc.
- Nhãn đặc điểm nhỏ phía trên phụ đề; chuyển cảnh đa dạng 0.3s có tiếng riêng.
- Cảnh cuối: dòng kêu gọi/ưu đãi chữ vàng viền đen, mũi tên đỏ chỉ xuống.
- Nhạc piano tự tạo; giọng nữ `vi-VN-HoaiMyNeural` tốc độ +0%, nghỉ 0.45s giữa câu, nếu phải tạo giọng.

## Quy tắc chung

- Trước khi dựng chỉ hỏi hai lần: Bước 0 (chỉ thứ còn thiếu) và Gói duyệt. Ngoài ra tự quyết và ghi lý do trong `ke-hoach.md`.
- Không tự đặt ưu đãi, giá hay con số về sản phẩm.
- Không ghi đè hay đổi tên file gốc; file trung gian để trong `_tmp` của thư mục làm việc (không để file tạm trong `phong-cach\`, `hook\` hay các thư viện dùng chung).
- Người dùng góp ý sau khi xem thì sửa đúng chỗ đó rồi xuất lại (sửa `ke-hoach.json`, chạy lại dung.py). Nếu góp ý mang tính lâu dài ("lần sau phụ đề to hơn") thì hỏi có cập nhật vào hồ sơ phong cách không.
- Trả lời bằng tiếng Việt, ngắn gọn.

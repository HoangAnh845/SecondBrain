# GUIDE — Hướng dẫn vận hành Bộ não thứ 2

> File dành cho **bạn** (người). File dành cho Claude là `CLAUDE.md`.
> Bạn lo chọn nguồn và đặt câu hỏi. Claude lo viết và bảo trì wiki.

---

## Bước 1 — Mở vault trong Obsidian (1 lần)

1. Cài Obsidian (obsidian.md) → **Open folder as vault** → chọn `D:\SecondBrain`.
2. Phần cài đặt đã được cấu hình sẵn trong `.obsidian/`:
   - Ảnh đính kèm lưu vào `raw/assets/`
   - Link kiểu `[[wikilink]]`, thư mục `templates/` bị ẩn khỏi tìm kiếm & graph
3. Tự làm thêm:
   - **Settings → Hotkeys** → tìm "Download attachments for current file" → gán `Ctrl+Shift+D`.
   - **Community plugins** (tuỳ chọn): **Dataview** (bảng động từ frontmatter), **Marp Slides** (slide từ markdown).
   - Cài tiện ích trình duyệt **Obsidian Web Clipper** → đặt thư mục lưu là `raw/inbox`.
4. Mở **Graph view** để xem cấu trúc wiki.

## Bước 2 — Mở Claude Code đúng thư mục (mỗi phiên)

Mở phiên Claude Code với thư mục làm việc là `D:\SecondBrain`. Claude sẽ tự đọc `CLAUDE.md` và làm theo schema.
Bố cục khuyên dùng: Claude Code một bên, Obsidian một bên — xem trang thay đổi theo thời gian thực.

## Bước 3 — Vòng lặp hằng ngày

### 3.1 Thu thập (bạn)
- Bài web → Web Clipper → `raw/inbox/` → nhấn `Ctrl+Shift+D` để tải ảnh.
- PDF, báo cáo Ads (CSV), ghi chú → chép vào `raw/inbox/`.
- Hoặc dán thẳng nội dung vào chat kèm chữ "ingest".

### 3.2 Ingest (Claude, có bạn tham gia)
Nói: `ingest raw/inbox/ten-file.md` hoặc `ingest inbox`.
Claude sẽ: tóm tắt takeaways → hỏi bạn muốn nhấn mạnh gì → viết trang nguồn → cập nhật 5–15 trang → index → log → báo cáo.
Muốn nhanh, nhiều nguồn: `ingest nhanh inbox`.

### 3.3 Hỏi (query)
Hỏi bình thường, ví dụ: *"So sánh RAG và LLM Wiki cho đội marketing 3 người"*.
Câu trả lời hay → nói `lưu lại` → thành trang trong `wiki/queries/` (hoặc `wiki/03-giao-thoa/`).

### 3.4 Lint (mỗi tuần hoặc sau ~10 nguồn)
Nói `lint`. Claude kiểm tra mâu thuẫn, trang mồ côi, link hỏng, khoảng trống và gợi ý nguồn cần tìm.

## Viết content ngay trong Obsidian (thay Notion)

1. Trong Obsidian bấm `Ctrl+N` → ghi chú mới tự vào `raw/content/`. Đặt tên `YYYY-MM-DD-<sp>-<ten-ngan>`.
2. Bấm `Alt+T` → chọn **content-tho** → điền ô đầu file (sản phẩm, loại, trạng thái, mã, kết quả) rồi viết. Viết nháp lộn xộn cũng được.
3. Mục **"Ghi chú — vì sao viết thế này"**: ghi vài dòng lý do — Claude học tư duy của bạn từ đây.
4. Khi muốn Claude học: mở Claude Code ở `D:\SecondBrain`, nói **`học content`**. Claude phân loại từng bài (angle, hook, khung, tệp), cập nhật [[kho-y-tuong-content]], đánh dấu claim cần xem, và gợi ý 3 bài tiếp theo.
5. Bài chạy xong có số → sửa ô `trang-thai` (vd. `WIN`) và `ket-qua` → lần `học content` sau Claude học lại và đưa vào thư viện hook/công thức.
6. Cần ý mới: nói **`ý tưởng content tlh`**.

Chuyển bài cũ từ Notion: trong Notion chọn trang → `...` → Export → Markdown, giải nén vào `raw/content/` rồi nói `học content` (Claude tự suy ra các ô còn trống).

## Phím tắt

> Phím có dấu ⭐ là phím đã gán riêng cho vault này. Muốn đổi: Cài đặt → Phím tắt (Hotkeys).

### Viết content
| Phím | Làm gì |
|---|---|
| `Ctrl+N` | Ghi chú mới (tự vào `raw/content/`) |
| ⭐ `Alt+T` | Chèn template (chọn **content-tho**) |
| ⭐ `Alt+D` | Chèn ngày hôm nay |
| `/` đầu dòng | Mở menu lệnh nhanh (chèn bảng, template, tiêu đề…) |
| `Ctrl+E` | Chuyển giữa chế độ sửa và chế độ đọc |
| `Ctrl+B` / `Ctrl+I` | In đậm / in nghiêng |
| `Ctrl+Enter` | Bật/tắt ô checkbox `- [ ]` |
| `[[` | Gõ tên trang để tạo liên kết |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Hoàn tác / làm lại |

### Tìm và đi lại
| Phím | Làm gì |
|---|---|
| `Ctrl+O` | Mở nhanh một trang theo tên |
| `Ctrl+F` | Tìm trong trang đang mở |
| `Ctrl+Shift+F` | Tìm trong toàn bộ vault |
| `Ctrl+P` | Bảng lệnh (gõ tên lệnh bất kỳ) |
| `Alt+←` / `Alt+→` | Quay lại / tiến tới trang trước |
| `Ctrl+Click` vào link | Mở link ở tab mới |
| ⭐ `Alt+F` | Hiện trang đang mở trong cây thư mục |
| ⭐ `Alt+B` | Mở danh sách đánh dấu (index, hướng dẫn, kho ý tưởng…) |

### Xem liên kết
| Phím | Làm gì |
|---|---|
| `Ctrl+G` | Graph view toàn vault (đã lọc bỏ `raw/`) |
| ⭐ `Alt+L` | Graph của riêng trang đang mở |
| ⭐ `Alt+K` | Những trang đang trỏ tới trang này (backlinks) |
| ⭐ `Alt+O` | Mục lục tiêu đề của trang (outline) |

### Tab và cửa sổ
| Phím | Làm gì |
|---|---|
| `Ctrl+T` / `Ctrl+W` | Mở tab mới / đóng tab |
| `Ctrl+Tab` | Chuyển tab |
| `Ctrl+\` | Chia đôi màn hình (viết bên này, xem wiki bên kia) |
| `Ctrl+,` | Mở Cài đặt |

### Lệnh nói với Claude (trong Claude Code)
`học content` · `ý tưởng content tlh` · `ingest inbox` · `lint` · `lưu lại` · `log gần đây` — xem bảng lệnh nhanh bên dưới.

## Bảng lệnh nhanh

| Bạn nói | Kết quả |
|---|---|
| `ingest <file>` / `ingest inbox` | Nạp nguồn, có thảo luận |
| `ingest nhanh <...>` | Nạp không thảo luận |
| `hỏi: ...` | Trả lời từ wiki, có trích dẫn |
| `lưu lại` | Lưu câu trả lời thành trang |
| `lint` | Kiểm tra sức khoẻ wiki |
| `tổng quan mkt-sach` | Trạng thái một nhánh |
| `log gần đây` | Các hoạt động mới nhất |
| `đề xuất nguồn` | Khoảng trống cần lấp |
| `sửa schema: ...` | Đề xuất thay đổi CLAUDE.md (bạn duyệt) |

## Ví dụ: lần ingest đầu tiên đã làm gì

Nguồn: bài "Wiki LLM" bạn dán → lưu nguyên văn tại `raw/02-he-thong-ai/2026-12-18-llm-wiki.md`.

| Bước | Kết quả |
|---|---|
| Trang nguồn | `wiki/sources/src-2026-12-18-llm-wiki.md` — TL;DR, 7 takeaways, trích dẫn, câu hỏi mở |
| Khái niệm mới | `llm-wiki`, `rag`, `memex` |
| Thực thể mới | `obsidian`, `qmd` |
| Topic cập nhật (stub → draft) | `ai-agents`, `workflow`, `prompt-engineering`, `quan-tri-du-lieu`, `nhan-ban-quy-trinh` |
| Giao thoa | `gt-llm-wiki-cho-mkt-sach` — gắn nhãn *suy luận* vì chưa có nguồn MKT |
| Điều hướng | 3 hub, `index.md`, `log.md` |

→ 1 nguồn chạm 14 trang. Mở `wiki/sources/src-2026-12-18-llm-wiki.md` trong Obsidian rồi theo các link để xem.

## Nên ingest gì tiếp theo

1. Một báo cáo Facebook Ads gần đây (xuất CSV) → lấp [[facebook-ads]].
2. Một bài nghiên cứu thị trường sách Việt Nam → [[nghien-cuu-thi-truong]].
3. Tài liệu Make hoặc n8n → [[automation]].

Mỗi topic `stub` có sẵn phần "Câu hỏi mở" gợi ý nên tìm nguồn gì.

## Tuỳ chọn nâng cao

- **Git:** chạy `git init` trong `D:\SecondBrain` rồi commit sau mỗi phiên → có lịch sử phiên bản.
- **Tìm kiếm:** khi wiki vượt ~100 nguồn, cài [[qmd]] (CLI + MCP) để Claude tìm nhanh hơn index.
- **Xem nhật ký trong PowerShell:** `Select-String -Path log.md -Pattern '^## \[' | Select-Object -Last 5`

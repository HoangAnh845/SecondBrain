# Hook: dung-hinh-khoanh-do – Dừng hình + khoanh đỏ
Ảnh mẫu: `dung-hinh-khoanh-do.png` · Chưa dùng

**Ý tưởng:** cảnh đang chạy thì dừng hình (freeze) + phóng 1.25, chữ vàng "KHOAN ĐÃ…" bật lên, vòng đỏ vẽ tay khoanh quanh con số trên bài kiểm tra, mũi tên đỏ kéo xuống hộp đỏ "LÝ – HÓA: 4,5 ĐIỂM" + hộp trắng "trong khi TOÁN được 8". Gây chú ý mạnh kiểu video tin tức.

**Hợp với câu mở đầu:** có cảnh bài kiểm tra / điểm số cụ thể để khoanh.

**Diễn biến:** 0–0.8s cảnh chạy → dừng hình + tiếng "chụp ảnh"/whoosh → "KHOAN ĐÃ…" nảy (y 190) → vòng đỏ vẽ dần 0.4s quanh số → mũi tên + hộp đỏ nảy khi đọc tới điểm → hộp trắng nảy theo vế sau.

**Cảnh nền:** kho:diem-kem_nhan-bai-4-5-buon_ai_01 khung ~3.4s (cận bài "4,5", số ở khoảng x 560, y 410 sau khi phóng 1.25).

**Kỹ thuật:** đã có sẵn `rings` (vòng sáng) và `doodles` (mũi tên vẽ tay), `tags` red/white; còn thiếu dừng hình – lần đầu dùng, Claude thêm `scenes[j].freeze_at` vào dung.py và ghi lại vào file này.

**Biến thể 2 (đề xuất TLH_13):** ảnh `dung-hinh-khoanh-do-2.png` – bài 4,5 gạch đỏ (kho:diem-kem_nhan-bai-4-5-buon_ai_01 giây 3), khoanh đỏ bước sai + hộp đỏ "QUÊN CÔNG THỨC KHI LÀM BÀI", trên cùng hộp vàng "BỐ MẸ ĐỪNG BỎ QUA" + "sổ tay Toán – Lý – Hóa THPT".

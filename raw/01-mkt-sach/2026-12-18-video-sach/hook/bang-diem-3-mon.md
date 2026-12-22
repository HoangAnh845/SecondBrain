# Hook: bang-diem-3-mon – Bảng điểm 3 môn
Ảnh mẫu: `bang-diem-3-mon.png` · Chưa dùng

**Ý tưởng:** 3 thẻ trắng bo góc (TOÁN / LÝ / HÓA) đập vào lần lượt trên mặt học sinh buồn; số to trong thẻ, viền + dấu ✅ xanh cho môn tốt, ❌ đỏ cho môn yếu; dòng hỏi "Vì sao lệch thế này?" hiện sau. Phụ huynh hiểu ngay trong 1 giây.

**Hợp với câu mở đầu:** nêu điểm từng môn, chuyện học lệch.

**Diễn biến:** 0.1s tiêu đề vàng "BẢNG ĐIỂM KHỐI A" (y 300) → mỗi thẻ nảy đúng lúc đọc tên/số môn đó (thẻ 300x340, y 420–760, x 70/390/710) kèm "pop" → dấu ✅/❌ nảy góc thẻ → hết câu: chữ trắng "Vì sao lệch thế này?" (y 880).

**Cảnh nền:** cận mặt học sinh buồn (kho:diem-kem_nhan-bai-4-5-buon_ai_01 đoạn 4–6.9), `dim` 0.35.

**Kỹ thuật:** chưa có khóa riêng trong dung.py – lần đầu dùng, Claude thêm khóa `score_cards` (giống `bar_chart`) và ghi lại vào file này.

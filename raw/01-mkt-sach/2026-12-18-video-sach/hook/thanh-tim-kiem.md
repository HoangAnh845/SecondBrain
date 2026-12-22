# Kiểu hook: Thanh tìm kiếm
- Ảnh mẫu: `thanh-tim-kiem.png` · Đề xuất lần đầu cho TLH_15 · Trạng thái ✅ dựng tự động (đã dùng TLH_15; ảnh mẫu là khung thật 6.6s)
- Hợp với câu mở đầu dạng: "phải lật / tìm mãi", kiến thức rải rác, tìm không thấy
- Câu mẫu: "Con học Toán, Lý, Hóa mỗi ngày, nhưng khi cần làm bài lại quên công thức, phải lật hết vở ghi và tài liệu để tìm" (0–7.2s)

**Diễn biến bám lời:**
- 0.0: thanh tìm kiếm 🔍 trượt vào, chữ 'công thức Vật lý lớp 11' gõ dần (tiếng gõ phím).
- 4.52 "phải lật hết": 3 dòng kết quả hiện rồi bị gạch đỏ lần lượt.
- 5.90 "tìm": hộp đỏ 0 KẾT QUẢ nảy (impact).

**Kỹ thuật:** vẽ bằng Pillow (mẫu `_cong-cu\ve-hook-TLH_15.py`); khi dựng tách thành PNG trong suốt đưa vào `images` (viền null) + `texts`/`stickers`/`labels` của ke-hoach.json.

**Khóa json đã chạy (TLH_15, `thuc-thi\TLH_15\_tmp\plan16.py`):** lớp PNG vẽ bằng `_cong-cu\ve-lop-thanh-tim-kiem.py <thư mục> "<chữ gõ>" "<kq1>|<kq2>|<kq3>"` rồi đưa vào `images` (viền null):
- `bar.png` 920x120 tại (540,420) anim slide + whoosh; `type_00..NN.png` 760x120 tại cx 585, mỗi ảnh hiện nối tiếp 0.4→2.6s, anim `static`, tick_t cách 1 ảnh.
- `card.png` 920x310 tại (540,665) pop ở "phải lật"; `resN.png` fade + `strikeN.png` slide + swish theo từng từ "vở ghi / tài liệu / tìm".
- `quen.png` hộp đỏ ở "quên" (impact_s), thay bằng `zero.png` "0 KẾT QUẢ" ở "tìm" (impact). Cảnh nền dim 0.55–0.6, phụ đề vẫn chạy ở cy 1400.

- Biến thể 2 (TLH_18): `thanh-tim-kiem-2.png` – gõ "công thức Toán Lý Hóa cần ôn", 3 nguồn Vở ghi / File PDF / Ảnh chụp bị gạch, hộp đỏ TÌM ĐÚNG CÁI CẦN?

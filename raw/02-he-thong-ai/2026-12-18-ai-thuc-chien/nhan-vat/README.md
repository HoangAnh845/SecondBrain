# Bộ nhân vật

Mỗi nhân vật một thư mục `nhan-vat\<ten>\` (ví dụ `nhan-vat\ha-mascot\`):

```
nhan-vat\<ten>\
  goc\              file thiết kế gốc bạn đưa (ảnh, .ai, .psd, .svg…) – giữ nguyên
  lop\              các lớp đã tách, nền trong suốt, cùng kích thước khung vẽ:
    dau.png  mat.png  mat-nham.png  mieng.png  than.png  tay-trai.png  tay-phai.png  chan.png
  khop.json         vị trí khớp (pixel trong khung vẽ): cổ, vai trái, vai phải, tâm mắt
  anh-mau.png       ảnh nhân vật đứng thẳng để xem nhanh
  mo-ta.md          tên, tính cách, màu chủ đạo, tư thế hay dùng
```

Cách đưa nhân vật riêng vào:
- Có file tách lớp sẵn (PSD/AI/SVG nhiều lớp) → chép vào `goc\`, Claude xuất ra `lop\` và đo `khop.json`.
- Chỉ có một ảnh liền → chép vào `goc\`, Claude tách bộ phận (cần tay và đầu không che thân quá nhiều).
- Tay nên vẽ buông thẳng, thân hướng chính diện hoặc 3/4 – để xoay quanh vai cho các tư thế chỉ, giơ tay, dang tay.

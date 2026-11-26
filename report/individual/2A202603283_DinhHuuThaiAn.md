# Báo cáo Day 14 — Đinh Hữu Thái An — 2A202603283

- Mã học viên dùng với `--student`: `2A202603283`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: ngưỡng điểm tin cậy (score threshold), tăng lên so với mặc định.
- Vì sao: ở cấu hình gốc, mô hình dự đoán 86 box trong khi nhãn chuẩn chỉ có 36 box. Số box cần xóa là 55, còn số box cần thêm chỉ là 5 và số box cần sửa là 7. Như vậy vấn đề chính là box thừa (nhiều box điểm thấp, ví dụ ở frame s01f30 có 37 box dự đoán nhưng phải xóa 29), không phải box sót. Tăng ngưỡng điểm sẽ loại bớt box thừa, và vì số box sót rất ít nên rủi ro làm tăng công thêm là nhỏ.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 55 | 5 | 7 | 25.0 |
| `best_config.json` | ... | ... | ... | ... |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

Chi tiết từng frame ở cấu hình gốc:

| Frame | Box dự đoán | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|
| s01f30 | 37 | 29 | 0 | 4 | 10.7 |
| s04f52 | 18 | 8 | 2 | 3 | 5.9 |
| s05f28 | 31 | 18 | 3 | 0 | 8.4 |

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603283/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603283/frames_B.txt --config d14_2A202603283/best_config.json --gt d14_2A202603283/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| ... | ... | ... | ... |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Chỉ có 3 frame ở tập A để tune, nên cấu hình tốt nhất có thể bị overfit vào 3 frame này.
- Mô hình KITTI chỉ có Car, Pedestrian, Cyclist, không có Truck/Bus, nên các xe loại khác bị bỏ sót hoặc gán sai lớp.
- Chi phí là công thức tính từ số box xóa/thêm/sửa, chưa phải thời gian sửa thật trong CVAT.
- Ở frame s01f30 có cảnh báo kích thước (=2), cho thấy một số box dự đoán có kích thước bất thường mà công thức chi phí chưa phản ánh hết.
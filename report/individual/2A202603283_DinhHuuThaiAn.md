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
| `best_config.json` | 10  | 9  | 6 | 15.0 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ 0.1 thành 0.5, `min_points` từ 0 thành 10.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s01f30: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 3.7 (tốt nhất có thể 3.7)
  s04f52: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 5.8 (tốt nhất có thể 5.4)
  s05f28: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 5.5 (tốt nhất có thể 5.5)
```
- Cả 3 lần leave-one-out đều chọn cùng một cấu hình. Trên s01f30 và s05f28, cấu hình này đạt mức tốt nhất có thể; trên s04f52 kém 0.4 (5.8 so với 5.4). Mức lợi không đều: chi phí s01f30 giảm 7.0, s05f28 giảm 2.9, còn s04f52 chỉ giảm 0.1. em vẫn chọn cấu hình này vì tổng chi phí thấp nhất (15.0) và không frame nào tăng chi phí so với cấu hình gốc, nhưng cần lưu ý số box phải thêm tăng từ 5 lên 9.

Chi tiết từng frame ở cấu hình gốc:

| Frame | Box dự đoán | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|
| s01f30 | 37 | 29 → 4	 | 0 → 1 | 4 → 3 | 10.7 → 3.7 |
| s04f52 | 18 | 8 → 1 | 2 → 4 | 3 → 3 | 5.9 → 5.8 |
| s05f28 | 31 | 18 → 5 | 3 → 4 | 0 → 0 | 8.4 → 5.5 |
| Tổng | 86 | 55 → 10 | 5 → 9 | 7 → 6 | 25.0 → 15.0 |

## 3. Trước/sau (bước 8)

- scripts/pp_compare.py báo giảm 40% công sửa trên tập A (chi phí từ 25.0 xuống 15.0).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng phần chính, nhưng đánh giá thấp một phần rủi ro. Trong sweep, khi giữ min_points=0, tăng score_thr từ 0.1 lên 0.5 làm chi phí giảm từ 25.0 xuống 15.3. Khi giữ score_thr=0.1, tăng min_points từ 0 lên 10 chỉ giảm từ 25.0 xuống 23.8. Chi phí không giảm đều theo ngưỡng: ở min_points=0, mức 0.2 (25.7) cao hơn mức 0.1 (25.0). So cấu hình gốc với cấu hình tốt nhất, bớt 45 box phải xóa (giảm 13.5 chi phí) và bớt 1 box phải sửa (giảm 0.5), nhưng thêm 4 box phải vẽ (tăng 4.0), nên giảm ròng 10.0. Vì vậy rủi ro sót box không lớn bằng lợi ích, nhưng cũng không nhỏ như dự đoán: ở s04f52, phần tăng do phải thêm box gần như triệt tiêu phần giảm do bớt box thừa. Frame trong ảnh (s01f30) được lợi nhiều nhất: xóa 29 → 4, thêm 0 → 1, sửa 4 → 3.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603283/frames_B.txt --config d14_2A202603283/best_config.json --gt d14_2A202603283/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 40  | 20  | 4  | 34.0 |

- Tổng 12 frame: 138 box nhãn tham chiếu (trong phạm vi script tính), 158 box dự đoán, 118 box khớp. Tính theo thao tác, thêm box chiếm nhiều chi phí nhất (20.0/34.0), sau đó là xóa (12.0) và sửa (2.0). Frame tốn công nhất là s03f08 (4.8), tiếp theo là s05f44 (4.5).
- Loại box tốn công sửa nhất ở tập B: cycle và pedestrian, vì những box này đa phần sau bụi cây hoặc cây nên rất khó xác định đúng width và height của box.

## 5. Giới hạn

- Chỉ có 3 frame ở tập A để tune, nên cấu hình tốt nhất có thể bị overfit vào 3 frame này.
- Cấu hình tốt nhất nằm ở mép lưới thử (score_thr=0.5 và min_points=10 đều là giá trị lớn nhất), nên chưa biết ngưỡng cao hơn cho kết quả tốt hơn hay kém hơn.
- Mô hình học trên KITTI chỉ có Car, Pedestrian, Cyclist. Truck/Bus chỉ được đổi lớp từ box Car theo luật kích thước ở bước hậu xử lý, nên có thể bị sót hoặc gán sai lớp.
- Chi phí là công thức tính từ số box xóa/thêm/sửa, chưa phải thời gian sửa thật trong CVAT.
- Nhãn tham chiếu là nhãn do tôi tự sửa, nên nếu nhãn có lỗi thì kết quả tune cũng bị ảnh hưởng.
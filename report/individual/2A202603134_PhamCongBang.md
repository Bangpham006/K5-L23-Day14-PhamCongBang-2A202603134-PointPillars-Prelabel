# Báo cáo Day 14 — Phạm Công Bằng — 2A202603134

- Mã học viên dùng với `--student`: `2A202603134`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số em nghĩ giảm công sửa nhiều nhất: `score_thr`, tăng từ 0.1 lên tầm 0.4 hoặc 0.5.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Khi xem 3 ảnh tập A (`s01f47`, `s02f03`, `s05f35`), số box thừa nhiều hơn hẳn box sót. Model nhận nhầm rất nhiều cụm bụi cây, hàng rào hai bên đường và cả xe mình ở gần tâm, nhất là ở frame `s05f35`. Phần lớn các box giả này có điểm tin cậy thấp nên tăng `score_thr` sẽ loại bớt được nhiều hộp phải xóa, dù có thể làm sót thêm một số xe ở xa. Còn `min_points` chắc ít tác dụng hơn vì mấy bụi cây gần xe cũng có khá nhiều điểm LiDAR bên trong.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 81 | 4 | 7 | 31.8 |
| `best_config.json` | 18 | 9 | 4 | 16.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` lên `0.5` (`min_points` giữ nguyên `0`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s01f47: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.5 (tốt nhất có thể 7.9)
  s02f03: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.5 (tốt nhất có thể 4.4)
  s05f35: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 4.9 (tốt nhất có thể 3.4)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao em vẫn chọn (hoặc không chọn) nó: Cấu hình `score_thr=0.5` khá ổn định. Ở `s01f47` và `s02f03` nó được chọn và cho chi phí gần sát mức tốt nhất, còn trên `s05f35` thì `0.5` cho chi phí `3.4` (thấp hơn mức `4.9` khi chọn `0.4`). Tại `score_thr=0.5`, cả ba giá trị `min_points` (`0`, `5`, `10`) đều ra cùng chi phí `16.40` nên em giữ `min_points=0` để tránh lọc nhầm xe ở xa ít điểm.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603134/compare/s02f03.jpg)

- `scripts/pp_compare.py` báo giảm 48% công sửa trên tập A (từ `31.8` xuống `16.4`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán đúng. Khi tăng `score_thr` lên `0.5`, số box cần xóa giảm mạnh từ `81` xuống `18` và số box cần sửa giảm từ `7` xuống `4`. Đổi lại có thêm một số vật thể ở xa bị lọc mất nên số box phải thêm tăng từ `4` lên `9`, nhưng tổng chi phí vẫn giảm gần một nửa. Tham số `min_points` đúng là không ảnh hưởng nhiều vì tại `score_thr=0.5` thì `0`, `5` hay `10` đều cho cùng kết quả.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603134/frames_B.txt --config d14_2A202603134/best_config.json --gt d14_2A202603134/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 33 | 22 | 9 | 36.4 |

- Loại box tốn công sửa nhất ở tập B: Các box bị sót phải vẽ mới (`22` box, chiếm `22.0` trong tổng `36.4` chi phí), chủ yếu là xe tải (`Truck`), xe buýt (`Bus`) và một số xe máy, người đi bộ ở ngã tư. Ngoài ra vẫn phải xóa `33` box thừa trên bụi cây, biển báo và sửa `9` box bị sai lớp hoặc lệch hướng.

## 5. Giới hạn

- Tập tune chỉ có 3 frame nên kết quả chọn `score_thr=0.5` dễ bị phụ thuộc vào vài cảnh cụ thể, sang 12 frame tập B có nhiều xe tải và ngã tư hơn thì số box bị sót lại tăng lên.
- Model pre-trained trên KITTI chỉ có 3 lớp (`Car`, `Cyclist`, `Pedestrian`), không có lớp `Truck` và `Bus` nên trên dữ liệu VF vẫn hay bỏ sót hoặc nhận nhầm sang `Car`.
- Công thức chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ dùng để so sánh các cấu hình với nhau, chưa phản ánh đúng thời gian sửa thật trên CVAT (ví dụ vẽ mới một chiếc xe buýt hoặc xe tải lớn tốn công hơn nhiều so với thêm một xe con).

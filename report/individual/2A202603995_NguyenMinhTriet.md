# Báo cáo Day 22 · Nhánh AV · Nguyễn Minh Triết · 2A202603995

Môi trường: Python 3.12.10, numpy 2.5.5, máy Intel64 Family 6 Model 94 (Skylake, CPU laptop/desktop Intel thế hệ 6), Windows. Lệnh đã chạy: `python run_all.py all`, `python run_all.py select`.

Giữ tám tiêu đề đánh số từ 1 đến 8 khi điền mẫu báo cáo.

## 1. Giai đoạn gây nhiều lỗi nhất

Bảng FN theo giai đoạn và FP theo loại, seed 0–4 (từ `results.json["failures"]`):

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---|---|---|---|---|---|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

Nhận xét (vì sao precision thấp dù recall cao): Recall cao (easy 0,833) vì gần như mọi vật có nhãn đều tạo được cụm. FN ground = 0 nên RANSAC 0,15 m không xoá phần thấp của xe. FN chủ yếu nằm ở `box_or_merge` (40/42 ở easy, 125/149 ở hard): hai vật gần nhau bị gộp thành một cụm, hoặc hộp L-shape lệch tâm quá ngưỡng ghép 2 m. Precision chỉ khoảng 0,07 vì FP gần như toàn là `clutter` (2710/2815 ở easy, 4351/4566 ở hard). Đó là cột, tường, cây trong cảnh, vẫn là vật thật nhưng không có nhãn. Pipeline cổ điển chỉ có bộ lọc kích thước hộp, không phân loại được cụm nào là xe, nên mọi cụm đủ cỡ đều thành một detection. FP `near_object` (105) là các mảnh vỡ của cùng một xe khi cụm bị tách. Ở hard còn có thêm 20 FN `size_filter`: cụm của vật bị che hoặc thưa có kích thước bất thường nên bị lọc bỏ.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Dẫn ít nhất 3 dòng từ `results/sweep.csv` hoặc `results.json["sweep"]["mean_over_seeds"]`: trung bình seed 0–4, mức easy:
- grid, cluster 0,2 m, ground 0,15 m: P 0,0462 · R 0,8748 · mIoU 0,4130
- grid, cluster 0,3 m, ground 0,15 m: P 0,0691 · R 0,8303 · mIoU 0,6281
- grid, cluster 0,5 m, ground 0,15 m: P 0,0850 · R 0,7604 · mIoU 0,8253
- grid, cluster 0,5 m, ground 0,08 / 0,15 / 0,3 m: R 0,7604 cả ba mức, mIoU 0,8272 / 0,8253 / 0,8251
- dbscan, cluster 0,8 m, ground 0,08 / 0,15 / 0,3 m: R 0,7835 / 0,7909 / 0,7909

Tham số nào quan trọng hơn, và khoảng cách gom cụm nhỏ / lớn gây lỗi gì: Khoảng cách gom cụm quan trọng hơn nhiều. Khi đổi ngưỡng mặt đường từ 0,08 lên 0,3 m, recall chỉ thay đổi dưới 0,01 và mIoU dưới 0,01 vì mặt đường tổng hợp phẳng, RANSAC đã tách gần như hoàn toàn. Ngược lại, tăng cluster từ 0,2 lên 0,5 m làm recall giảm 0,875 → 0,760 nhưng mIoU tăng 0,413 → 0,825. Khoảng cách nhỏ (0,2 m) làm một xe bị vỡ thành nhiều mảnh: một mảnh vẫn khớp được trong 2 m nên recall cao, nhưng hộp chỉ phủ một phần xe nên IoU thấp, và các mảnh còn lại thành FP. Khoảng cách lớn (0,5–0,8 m) cho hộp phủ trọn xe (IoU cao) nhưng gộp các vật đứng gần nhau (xe đỗ sát nhau, người cạnh xe) thành một cụm, nên mất recall (FN `box_or_merge`).

## 3. Grid và DBSCAN

Cấu hình mặc định, mức easy, ground 0,15 m, trung bình seed 0–4. Cột ms/frame lấy từ `results.json["latency"]` (mean) trên máy của tôi.

| Thuật toán | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---|---|---|---|---|
| grid | 0,3 | 0,0691 | 0,8303 | 0,6281 | 451,6 |
| dbscan | 0,5 | 0,0751 | 0,8229 | 0,6737 | 506,4 |

Nhận xét: Với cùng "tầm nối" gần tương đương, hai thuật toán cho kết quả gần nhau. DBSCAN có mIoU cao hơn khoảng 0,05 và precision nhỉnh hơn, vì nó đo khoảng cách Euclid thật giữa các điểm, còn grid nối theo ô 0,3 m và 8 láng giềng nên biên cụm bị lượng tử hoá. Đổi lại grid nhanh hơn (451,6 so với 506,4 ms mean) vì chỉ cần băm ô và union-find, không cần cây KD hay truy vấn bán kính. Ở mức hard thì xu hướng giống easy: grid 0,3 m R 0,708, mIoU 0,485; dbscan 0,5 m R 0,699, mIoU 0,525. Trên xe thật có ngân sách thời gian chặt thì grid là lựa chọn an toàn. Khi cần hộp chính xác hơn thì dùng DBSCAN.

## 4. L-shape và hộp thẳng trục (AABB)

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---|---|
| easy | 0,630 | 0,608 |
| hard | 0,484 | 0,484 |

Khi nào L-shape không giúp: L-shape chỉ có lợi khi cụm thể hiện rõ hai cạnh vuông góc của xe và xe nằm xoay so với trục. Nó không giúp khi (1) xe chạy song song với trục xe ego (yaw ≈ 0 hoặc π/2), lúc đó AABB đã đúng hướng; (2) chỉ thấy một cạnh (xe ngay phía trước hoặc bên cạnh), khi đó tiêu chí closeness không xác định được cạnh thứ hai và chiều rộng hay góc dễ sai; (3) cụm thưa, bị che hoặc bị gộp với vật khác (mức hard), vì lúc đó lỗi đến từ cụm chứ không phải từ cách khớp hộp. Ở hard hai cách bằng nhau (0,484), cho thấy lỗi gom cụm đã lấn át lợi ích của việc ước lượng góc.

## 5. Lỗi cảm biến

Recall theo loại lỗi trên dữ liệu tổng hợp (`results.json["faults"]`): không lỗi R 0,833; nhiễu 0,05 m R 0,821; nhiễu 0,1 m R 0,798; nhiễu 0,2 m R 0,623; mất 25 % điểm R 0,829; mất 50 % R 0,738; mất 75 % R 0,425; mất sector 90° R 0,607.

Lỗi nào làm recall giảm mạnh nhất, vì sao: Mất 75 % điểm làm recall giảm mạnh nhất (giảm 0,409, từ 0,833 xuống 0,425). Pipeline có các ngưỡng tuyệt đối theo số điểm: cụm cần tối thiểu 8 điểm, nhãn cần ít nhất 5 điểm. Mất 3/4 điểm khiến vật ở xa hoặc vật nhỏ rơi xuống dưới ngưỡng, và cụm của một xe có thể vỡ thành nhiều mảnh vì khoảng trống giữa các điểm vượt quá 0,3 m. Mất 25 % gần như không ảnh hưởng (giảm 0,004) vì vẫn còn dư điểm, nên tác động phi tuyến và có ngưỡng gãy. Mất sector 90° giảm 0,226: mọi vật trong góc đó biến mất hoàn toàn, không phụ thuộc mật độ. Nhiễu 0,2 m (giảm 0,210) vừa làm điểm nhảy khỏi mặt phẳng, vừa làm cụm loang hoặc vỡ, nên mIoU tụt mạnh (0,630 → 0,358).

## 6. Đề xuất cấu hình và rủi ro còn lại

- Tiêu chí chọn (chỉ dùng seed 0–2): F1 cao nhất trung bình trên seed 0–2, theo `python run_all.py select`. Không dùng seed 3–4 khi chọn.
- Cấu hình chọn: easy dbscan, cluster 0,8 m, ground 0,15 m; hard grid, cluster 0,5 m, ground 0,3 m
- Số đo held-out seed 3–4 (P / R / F1 / mean IoU): easy 0,094 / 0,815 / 0,169 / 0,822; hard 0,071 / 0,500 / 0,125 / 0,681
- Một rủi ro còn lại khi đưa lên xe thật: F1 bị precision kéo xuống nên tiêu chí này ưu tiên cluster lớn. Ở hard, recall held-out chỉ 0,500, tức một nửa vật bị bỏ sót, chủ yếu vì xe đứng sát nhau bị gộp. Trên xe thật, bỏ sót vật nguy hiểm hơn báo nhầm cột, nên cần đặt sàn recall (ví dụ ≥ 0,8) khi chọn cấu hình. Ngoài ra mặt đường thật có dốc và ổ gà, còn dữ liệu tổng hợp thì phẳng, nên ngưỡng mặt đường có thể nhạy hơn nhiều so với sweep cho thấy. Dropout lớn (mưa, bụi) cũng làm recall gãy mạnh như ở Q5.

## 7. Lệch ngoại tham số camera

Tính độ lệch khi yaw 2° ở khoảng cách 30 m. Đối chiếu hai cấu hình easy (0,1 m, 2°) và (0,2 m, 5°) trong `results/extrinsic.csv`. Với mỗi cấu hình, ghi lệch pixel trung vị, IoU 2D, recall và precision sau hợp nhất.

- Kết quả tính tay (m): 1,05
- Số đo thực nghiệm: (0,1 m, 2°) lệch trung vị 39,9 px, IoU 2D 0,439, recall 0,528, precision 0,783; (0,2 m, 5°) lệch trung vị 97,1 px, IoU 2D 0,165, recall 0,268, precision 0,418

Cách tính tay: độ lệch ngang = 30 · tan(2°) = 30 · 0,03492 ≈ 1,05 m. Con số này lớn gấp khoảng 10 lần tịnh tiến 0,1 m.

Vì sao tịnh tiến 0,1–0,2 m ít hại hơn quay 2–5°: Tịnh tiến t gây lệch pixel cỡ f·t/Z, giảm dần theo khoảng cách. Quay một góc θ gây lệch cỡ f·tan θ, không đổi theo khoảng cách, tương đương lệch ngang Z·tan θ trong không gian, tăng tuyến tính với Z. Trong CSV, chỉ tịnh tiến 0,1 m (yaw 0) cho lệch 4,8 px, IoU 2D 0,910 và recall giữ nguyên 0,780; còn chỉ quay 2° (dt 0) đã cho lệch 35,0 px, IoU 2D 0,479 và recall 0,577. Phần lớn sai số ở cả hai cấu hình đến từ góc quay. Vì vậy hiệu chỉnh góc của extrinsic quan trọng hơn vị trí.

## 8. Hợp nhất camera và LiDAR

Từ `results/fusion.csv` (phạm vi trong tầm nhìn camera): precision trước/sau easy 0,087 → 0,923, hard 0,096 → 0,917; recall trước/sau easy 0,846 → 0,780, hard 0,743 → 0,609. Camera ở đây là camera giả lập từ nhãn thật (lạc quan): hộp camera được tạo bằng cách chiếu nhãn thật, cộng nhiễu pixel và bỏ sót 10 %, nhưng không có detection giả. Vì vậy precision tăng gần như tối đa: mọi cụm clutter không trùng với một hộp camera đều bị loại. Recall giảm vì một vật bị camera bỏ sót thì không qua được bước hợp nhất muộn. Detector camera thật (ví dụ YOLO) sẽ có FP riêng, nhầm lớp và lỗi đồng bộ thời gian, nên precision thực tế sẽ thấp hơn 0,92 nhiều. Ngoài FOV camera, LiDAR vẫn giữ detection, nên trên toàn cảnh precision chỉ tăng 0,069 → 0,104 (easy).

Độ trễ (`results.json["latency"]`, p50 / p95 ms, grid và DBSCAN): easy grid 334,1 / 1028,7; easy dbscan 456,6 / 884,0; hard grid 454,4 / 535,9; hard dbscan 607,9 / 808,7 (CPU laptop, Python thuần). Mức này vượt xa 100 ms của một vòng quét LiDAR 10 Hz, nên lên xe cần viết lại bằng C++/CUDA hoặc giảm điểm bằng voxel trước khi gom cụm.

## Bonus (nếu làm)

Không làm bonus.

## Ghi nhận hỗ trợ

Có dùng trợ lý AI (Claude) để gợi ý code các TODO và soạn nháp báo cáo. Tôi đã tự chạy test, `run_all.py all`, `select` và kiểm tra các số trong báo cáo với `results.json` và `results/*.csv`.

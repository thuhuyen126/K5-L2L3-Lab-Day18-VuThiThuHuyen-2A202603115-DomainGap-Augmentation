# Báo cáo Day 18

Mã số: 2A202603115
Link fork GitHub: https://github.com/thuhuyen126/K5-L2L3-Lab-Day18-VuThiThuHuyen-2A202603115-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU (device 0).

## 1. Dữ liệu và rà nhãn

Lệnh `labels` ghi nhận ở tập test 116 box giữ nguyên, 11 chỉnh, 12 thêm và 16 xóa; tập train có 139 giữ nguyên, 4 chỉnh, 11 thêm và 34 xóa. Sau rà soát, test có 111 car và 28 person; train có 139 car và 15 person. Model ban đầu có thể bỏ sót hoặc gán thừa xe nhỏ, xa hay bị che. Ở `r059.jpg` và `r063.jpg`, nhiều xe ở xa nằm trong vùng bóng cây nên khó xác định box sát phần nhìn thấy; em bỏ vật quá nhỏ theo quy tắc lab.

## 2. Baseline và domain gap

Domain gap là AP50 synth 100,0 trừ AP50 thật 39,6, bằng **60,4 điểm AP50**.

Domain gap (điểm AP50): 60.4

Ở ảnh thật `r028.jpg`, mô hình synth-only bỏ sót người đi bộ trên đường; các xe và người ở xa, kích thước nhỏ cũng khó phát hiện. Ảnh thật có bóng cây, ánh sáng và nền đường tự nhiên đa dạng hơn hình ảnh mô phỏng CARLA.

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 49.1 | 59.8 | 38.5 | 82.2 |
| synth_only | 39.6 | 49.3 | 29.9 | 100.0 |

Trong `synth_only_misses.jpg`, khung đỏ là vật bị bỏ sót, xanh là vật tìm được và vàng là dự đoán. Ví dụ ở `r028.jpg`, người đi bộ trên phần đường tối khó phân biệt với nền và các vật thể nhỏ ở xa.

## 3. Quá trình thử nghiệm

Các lượt dùng seed 0, không bật điều kiện lọc synthetic; số ảnh được lấy theo `synth.count`. `thu1` thêm 200 ảnh synthetic vào 30 ảnh thật, đạt AP50 thật 50.8 (tăng 1.7 so với real_only); giả thuyết là dữ liệu bổ sung giúp mô hình tổng quát hóa tốt hơn. `thu2` giảm còn 100 ảnh synthetic, đạt 48.3; giảm số ảnh không cải thiện kết quả nên lượt sau giữ 100 ảnh. `thu3` thêm lật ngang `fliplr=0.5`, đạt 52.4; kết quả tăng 4.1 so với thu2. `thu4` giữ lật ngang và thêm Mosaic, đạt 56.6; đây là kết quả tốt nhất. Quan sát `thu4_batch.jpg`, box vẫn bám các xe và người nhìn thấy trong ảnh ghép; vật thể sát rìa ảnh có thể bị cắt nên cần kiểm tra box sau biến đổi.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 49.1 | 59.8 | 38.5 | 52.5 | 73.0 | 82.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 39.6 | 49.3 | 29.9 | 33.8 | 85.5 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 50.8 | 62.8 | 38.8 | 54.7 | 76.8 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 48.3 | 62.9 | 33.8 | 54.0 | 75.8 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 52.4 | 62.1 | 42.7 | 56.8 | 73.1 | 100.0 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 56.6 | 65.6 | 47.6 | 56.8 | 71.8 | 100.0 |

Em chọn `thu4` (100 ảnh synthetic, lật ngang và Mosaic): AP50 thật 56.6, cao hơn `real_only` 7.5 điểm. Hạn chế là cấu hình được chọn trên cùng 24 ảnh test thật nên số lượng nhỏ, có thể chưa đại diện cho mọi điều kiện đường phố; cần thêm dữ liệu độc lập để xác nhận.

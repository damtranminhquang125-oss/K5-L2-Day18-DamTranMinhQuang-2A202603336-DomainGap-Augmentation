# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603336
Link fork GitHub: https://github.com/damtranminhquang125-oss/K5-L2-Day18-DamTranMinhQuang-2A202603336-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): CPU

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Ở 24 ảnh test, giữ nguyên 125 box, chỉnh 7, thêm 2 và xóa 11; nhãn cuối gồm 101 car và 33 person (134 box). Ở 30 ảnh train, giữ nguyên 140, chỉnh 3, thêm 1 và xóa 34; nhãn cuối gồm 133 car và 11 person (144 box). Các lỗi gặp gồm box gán sẵn lệch/sai lớp, box thừa và vật thể bị bỏ sót. Trong `r049.jpg` và `r052.jpg`, người nhỏ ở xa hoặc sát lề khó phân biệt với nền; chỉ giữ đối tượng nhìn thấy rõ và đặt box sát phần nhìn thấy.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 61.7

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 52.3 | 62.6 | 42.0 | 81.7 |
| synth_only | 38.1 | 48.0 | 28.2 | 99.8 |

`synth_only` đạt 99.8 AP50 trên synthetic nhưng chỉ 38.1 trên ảnh thật, tạo domain gap 61.7 điểm. Trong [results/synth_only_misses.jpg](results/synth_only_misses.jpg), ảnh `r028` còn các xe ở xa bị bỏ sót. Ảnh thật như `r046.jpg` có cảnh đường ban ngày và xe nhỏ ở xa; ảnh mô phỏng như `train-s-04-0006.jpg` có ánh sáng tối/sương mù và bề mặt dựng từ simulator, khác biệt về ánh sáng và kết cấu có thể làm giảm khả năng chuyển miền.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Các lượt dùng seed 0, 30 ảnh thật, `imgsz=480`, `iterations=400`, `freeze=10`; không đặt bộ lọc điều kiện hay danh sách loại synthetic. `thu1` lấy 200 ảnh synthetic, các lượt còn lại lấy 100.

- **thu1:** Giả thuyết thêm 200 ảnh mô phỏng sẽ cải thiện AP50 trên ảnh thật. AP50 thật đạt 58.0 (+5.7 so với `real_only`). Tiếp theo giảm số synthetic còn 100 để kiểm tra ảnh hưởng số lượng.
- **thu2:** Giả thuyết 100 ảnh synthetic vẫn có thể cải thiện baseline. AP50 thật đạt 56.5 (+4.2 so với `real_only`), thấp hơn `thu1` 1.5 điểm. Giữ cấu hình này làm đối chứng cho augmentation.
- **thu3:** Thêm riêng lật ngang `fliplr=0.5` vào cấu hình `thu2`; giả thuyết lật ảnh giúp tăng tính đa dạng. AP50 thật đạt 63.3, cao hơn `thu2` 6.8 điểm. Đây là kết quả tốt nhất, nên chọn làm ứng viên.
- **thu4:** Thêm riêng `mosaic=1` so với đối chứng `thu2`; giả thuyết ghép ảnh giúp mô hình khái quát tốt hơn. AP50 thật đạt 62.5 (+6.0 so với `thu2`), thấp hơn `thu3` 0.8 điểm; chưa có lý do để ưu tiên mosaic thay cho lật ngang.

Trong [results/thu3_batch.jpg](results/thu3_batch.jpg), box vẫn phủ các xe và người nhìn thấy trong các ảnh sau augmentation; [results/thu4_batch.jpg](results/thu4_batch.jpg) cho thấy ảnh ghép mosaic và box trên các vùng ảnh. Các ảnh miss vẫn có xe xa/nhỏ bị bỏ sót, như các khung đỏ trong [results/thu3_misses.jpg](results/thu3_misses.jpg). Không có `*_augmented.jpg` vì các cấu hình không dùng `offline.copies`.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 52.3 | 62.6 | 42.0 | 50.7 | 78.2 | 81.7 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 38.1 | 48.0 | 28.2 | 30.6 | 85.4 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 63.3 | 66.8 | 59.9 | 53.0 | 85.5 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 62.5 | 66.7 | 58.4 | 58.2 | 75.0 | 99.7 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 58.0 | 65.6 | 50.5 | 52.2 | 84.3 | 99.7 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 56.5 | 65.9 | 47.0 | 55.2 | 80.4 | 100.0 |

Chọn `thu3` (30 ảnh thật + 100 synthetic, `fliplr=0.5`): AP50 thật 63.3, tăng 11.0 điểm so với `real_only` (52.3). Đây là lựa chọn tốt nhất trong các lượt đã chạy; tuy nhiên, các cấu hình được chọn trên cùng 24 ảnh thật và chỉ chạy một seed, nên chênh lệch có thể phụ thuộc mẫu test và tính ngẫu nhiên, chưa đảm bảo tổng quát trên dữ liệu mới.

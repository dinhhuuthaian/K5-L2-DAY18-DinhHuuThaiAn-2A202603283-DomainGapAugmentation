# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603283
Link fork GitHub: https://github.com/dinhhuuthaian/K5-L2-DAY18-DinhHuuThaiAn-2A202603283-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, CPU; Ultralytics 8.4.214.

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Kết quả rà nhãn test giữ nguyên 138 box, chỉnh 1, thêm 3 và xóa 4; tập train giữ nguyên 143, chỉnh 2, thêm 4 và xóa 32. Tôi sửa các box bị lệch hoặc sai lớp, đặc biệt vật nhỏ và người bị che. Các ảnh r011.jpg và r020.jpg có xe hoặc người khó quyết định vì vật thể nhỏ và bị che; tôi chỉ giữ phần nhìn thấy.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.7

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 52.8 | 61.5 | 44.1 | 89.1 |
| synth_only | 37.1 | 47.7 | 26.5 | 99.8 |

Mô hình synth_only bỏ sót vật thể trong các ảnh tổng hợp khó, tiêu biểu là kết quả minh họa ở `results/synth_only_misses.jpg`. Ảnh mô phỏng có nền và ánh sáng đều hơn ảnh thật, còn ảnh thật có che khuất, nhiễu và phối cảnh đa dạng hơn; vì vậy AP50 synth cao nhưng AP50 thật thấp.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Tôi giữ 30 ảnh thật và chọn ảnh synthetic theo bộ lọc mặc định, sau đó thay đổi số lượng từ 200 xuống 100. `thu1` dùng 200 synthetic, đạt AP50 thật 57.8; `thu2` dùng 100 synthetic, đạt 58.5 nên tiếp tục tỷ lệ này. `thu3` thêm augmentation lật ngang fliplr=0.5, đạt 63.2; ảnh `results/thu3_batch.jpg` cho thấy box sau biến đổi vẫn bám vật thể. `thu4` dùng mosaic=1 và mixup=0.2, đạt 59.4, thấp hơn thu3 nên không chọn. Tất cả lượt dùng 400 iterations, imgsz 480, freeze 10; không lọc điều kiện night/rain/fog riêng.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---:|---:|---:|---:|---:|---:|
| real_only | 52.8 | 61.5 | 44.1 | 53.5 | 76.8 | 89.1 |
| synth_only | 37.1 | 47.7 | 26.5 | 29.6 | 89.4 | 99.8 |
| thu1 | 57.8 | 66.3 | 49.3 | 54.9 | 83.0 | 99.8 |
| thu2 | 58.5 | 66.7 | 50.3 | 52.8 | 81.5 | 100.0 |
| thu3 | 63.2 | 70.2 | 56.3 | 54.9 | 78.8 | 99.8 |
| thu4 | 59.4 | 67.5 | 51.3 | 54.9 | 75.7 | 100.0 |

Tôi chọn `thu3`: 30 ảnh thật, 100 ảnh synthetic và `fliplr=0.5`. AP50 thật tăng 10.4 điểm so với `real_only` (63.2 so với 52.8), đồng thời car và person đều tăng. Giới hạn là cấu hình được chọn trên cùng 24 ảnh thật nên kết quả có thể bị ảnh hưởng bởi mẫu nhỏ và không đại diện đầy đủ cho các điều kiện giao thông khác.


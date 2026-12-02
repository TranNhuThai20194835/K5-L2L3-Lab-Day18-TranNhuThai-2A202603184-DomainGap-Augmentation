# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: …
Link fork GitHub: …
Nơi train và thiết bị (CPU/GPU): …

## 1. Dữ liệu và rà nhãn
> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

test: 101 car, 24 person · so với gán sẵn: giữ nguyên 118, chỉnh 4, thêm 3, xóa 21
train: 135 car, 13 person · so với gán sẵn: giữ nguyên 144, chỉnh 1, thêm 3, xóa 32

Lỗi gán nhãn: 
+ tự động gán nhãn người đi xe đạp, xe máy
+ gán nhãn nhầm nhiều box cho phía trước của xe chụp ảnh
+ gán nhầm cho vật nhìn giống car nhưng không phải car
+ gán thiếu person có trog các ảnh

Trường hợp khó quyết định: 
+ ảnh r062: xe car'2' bị che trên 80% nhưng vẫn nhận biết là car thì có nên vẽ box không
+ ảnh r024, r025, r026: người đi bộ bị che hoặc làm mờ mặt thì có nên gán cả ô mặt bị che hay gán mỗi phần dưới

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 58.0

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 44.7 | 65.0 | 24.4 | 76.5 |
| synth_only | 42.0 | 53.9 | 30.0 | 100.0 |

- Ảnh r028 : vật bị bỏ sót là chiếc xe bán tải trắng sát camera ở góc phải, được bao bởi khung đỏ lớn mà mô hình không tìm ra
- Một khác biệt giữa ảnh thật và ảnh mô phỏng: ảnh thật có ánh sáng và vật liệu không đồng đều, ví dụ bóng cây loang lổ trên mặt đường, phản chiếu trên thân xe trắng, trời có mây và độ tương phản thay đổi mạnh trong cùng một khung hình. Ảnh mô phỏng thường có ánh sáng đơn giản, bề mặt "sạch" và đổ bóng đều hơn. Vì vậy mô hình chỉ học từ ảnh mô phỏng dễ gặp khó với những vật như chiếc xe trắng bị phản chiếu và nằm trong vùng bóng cây ở ô này.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Cách lọc: không dùng `synth.exclude`, không lọc theo ngày/đêm/mưa/sương; ảnh mô phỏng được lấy ngẫu nhiên với seed 0. 30 ảnh thật lặp 1 lần. Tất cả lượt dùng 400 bước, imgsz 480, freeze 10, train trên CPU. Số ảnh mô phỏng dùng: 200 (thu1) và 100 (thu2, thu3, thu4).

**thu1 (30 thật + 200 mô phỏng, không augmentation).**
- Giả thuyết: ảnh mô phỏng cung cấp thêm xe và người nên AP50 trên ảnh thật cao hơn real_only.
- Thay đổi: thêm 200 ảnh mô phỏng so với real_only.
- Kết quả: AP50 52,8 (car 69,2, person 36,4), tăng 8,1 điểm so với real_only (44,7).
- Quyết định: thử 100 ảnh để xem số lượng mô phỏng có ảnh hưởng thế nào.

**thu2 (30 thật + 100 mô phỏng, không augmentation).**
- Giả thuyết: 200 ảnh mô phỏng có thể lấn át 30 ảnh thật, nên 100 ảnh sẽ không kém hơn.
- Thay đổi: synth.count từ 200 xuống 100.
- Kết quả: AP50 50,2 (car 69,8, person 30,6), thấp hơn thu1 2,6 điểm, nhưng vẫn cao hơn real_only 5,5 điểm. Giả thuyết không được ủng hộ: nhiều ảnh mô phỏng hơn có vẻ hơi tốt hơn, chủ yếu ở lớp person.
- Quyết định: dùng thu2 làm nền để thử augmentation, mỗi lượt đổi đúng một yếu tố.

**thu3 (thu2 + lật ngang, augmentation đơn giản).**
- Giả thuyết: ảnh lái xe lật trái-phải vẫn tự nhiên, nên lật ngang tạo thêm biến thể vị trí xe và người.
- Thay đổi: thêm `augment.fliplr` = 0,5.
- Kết quả: AP50 56,5 (car 72,2, person 40,7, recall 61,6, precision 77,8), tăng 6,3 điểm so với thu2 và 11,8 so với real_only. Đây là lượt tốt nhất.
- Nhận xét ảnh: 🔲 (mở `results/thu3_batch.jpg`, dẫn ít nhất một tên ảnh, nói xe và người sau khi lật còn nhận ra không, box có còn khớp không).
- Quyết định: giữ lật ngang; thử một augmentation nâng cao.

**thu4 (thu2 + đổi phong cách màu `style` = "hist", nâng cao).**
- Giả thuyết: đưa màu ảnh mô phỏng về gần ảnh thật làm giảm domain gap.
- Thay đổi: `offline` với copies 1, style "hist", áp dụng cho ảnh mô phỏng, thêm 100 ảnh biến đổi (tổng 230 ảnh, nên tự động chạy 14 epoch thay vì 24, tổng 400 bước).
- Kết quả: AP50 49,8 (car 70,5, person 29,1, precision 80,4), thấp hơn thu2 0,4 điểm. Car tăng nhẹ nhưng person giảm, tổng thể không cải thiện.
- Nhận xét ảnh: 🔲 (mở `results/thu4_augmented.jpg`, dẫn tên ảnh, nhận xét màu có giống ảnh thật hơn không và box còn khớp không).
- Quyết định: không dùng histogram style. Chọn thu3.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 44.7 | 65.0 | 24.4 | 56.0 | 72.2 | 76.5 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 42.0 | 53.9 | 30.0 | 32.8 | 83.7 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 56.5 | 72.2 | 40.7 | 61.6 | 77.8 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 52.8 | 69.2 | 36.4 | 60.0 | 74.3 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 50.2 | 69.8 | 30.6 | 60.0 | 75.0 | 98.1 |
| thu4 | 30+100+100 | 400 | 480 | 10 | 49.8 | 70.5 | 29.1 | 59.2 | 80.4 | 99.8 |


Cấu hình đã chọn: thu3 (30 ảnh thật, 100 ảnh mô phỏng, `fliplr` = 0,5, 400 bước, imgsz 480, freeze 10), AP50 thật 56,5, cao hơn real_only (44,7) 11,8 điểm. Cả hai baseline cho thấy chỉ dùng ảnh mô phỏng (42,0) kém hơn cả chỉ dùng 30 ảnh thật, trong khi trộn hai nguồn thì AP50 tăng ở cả car (65,0 → 72,2) và person (24,4 → 40,7).

Giới hạn: cấu hình được chọn trên chính 24 ảnh thật dùng để so sánh, nên con số tốt nhất có thể hơi lạc quan do chọn theo bài kiểm tra. Test chỉ có 24 box person nên chênh vài điểm, như −0,4 của thu4 hay một phần của +6,3 ở thu3, có thể chỉ là nhiễu. Mỗi cấu hình chỉ chạy một seed (0), và thu4 có số epoch khác các lượt còn lại nên so sánh chưa hoàn toàn công bằng.
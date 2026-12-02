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

Domain gap (điểm AP50): …

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 44.7 | 65.0 | 24.4 | 76.5 |
| synth_only | 42.0 | 53.9 | 30.0 | 100.0 |

- Ảnh r028 : vật bị bỏ sót là chiếc xe bán tải trắng sát camera ở góc phải, được bao bởi khung đỏ lớn mà mô hình không tìm ra
- Một khác biệt giữa ảnh thật và ảnh mô phỏng: ảnh thật có ánh sáng và vật liệu không đồng đều, ví dụ bóng cây loang lổ trên mặt đường, phản chiếu trên thân xe trắng, trời có mây và độ tương phản thay đổi mạnh trong cùng một khung hình. Ảnh mô phỏng thường có ánh sáng đơn giản, bề mặt "sạch" và đổ bóng đều hơn. Vì vậy mô hình chỉ học từ ảnh mô phỏng dễ gặp khó với những vật như chiếc xe trắng bị phản chiếu và nằm trong vùng bóng cây ở ô này.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

…

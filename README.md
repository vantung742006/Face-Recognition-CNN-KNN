# HỆ THỐNG NHẬN DIỆN KHUÔN MẶT ỨNG DỤNG MẠNG CNN VÀ THUẬT TOÁN KNN

## Giới thiệu

Đây là dự án xây dựng hệ thống nhận diện khuôn mặt người bằng cách kết hợp **mạng nơ-ron tích chập (CNN)** và **thuật toán K-Nearest Neighbors (KNN)**.

Trong hệ thống, mô hình **ResNet50** được sử dụng để trích xuất đặc trưng khuôn mặt dưới dạng vector đặc trưng (Feature Vector). Sau đó, thuật toán **KNN** thực hiện việc so khớp và phân loại danh tính dựa trên khoảng cách giữa các vector đặc trưng.

Dự án được phát triển bằng Python và thực hiện trên Google Colab.

---

## Mục tiêu đề tài

* Tìm hiểu mạng CNN trong xử lý ảnh.
* Tìm hiểu thuật toán KNN trong bài toán phân loại.
* Xây dựng hệ thống nhận diện khuôn mặt người.
* Kết hợp CNN và KNN nhằm nâng cao hiệu quả nhận diện.
* Thực nghiệm trên bộ dữ liệu khuôn mặt tự xây dựng.

---

## Công nghệ sử dụng

* Python
* Google Colab
* TensorFlow / Keras
* OpenCV
* Scikit-learn
* NumPy
* Matplotlib

---

## Mô hình hệ thống

```text
Ảnh khuôn mặt
      │
      ▼
Tiền xử lý ảnh
      │
      ▼
ResNet50 (CNN)
Trích xuất đặc trưng
      │
      ▼
L2 Normalization
      │
      ▼
KNN Classifier
      │
      ▼
Kết quả nhận diện
```

### Vai trò của CNN

* Sử dụng ResNet50 pretrained.
* Trích xuất vector đặc trưng khuôn mặt.
* Giảm ảnh hưởng của ánh sáng, góc chụp và biểu cảm.

### Vai trò của KNN

* So sánh vector đặc trưng mới với dữ liệu đã lưu.
* Tìm K láng giềng gần nhất.
* Thực hiện biểu quyết để xác định danh tính.

---

## Bộ dữ liệu

Dữ liệu thực nghiệm gồm:

* 5 người tham gia.
* Khoảng 50 ảnh mỗi người.
* Tổng cộng khoảng 250 ảnh.

Cấu trúc thư mục:

```text
dataset/
│
├── Person_1/
│   ├── img1.jpg
│   ├── img2.jpg
│   └── ...
│
├── Person_2/
│   └── ...
│
├── Person_3/
├── Person_4/
└── Person_5/
```

---

## Hướng dẫn sử dụng

### Bước 1: Mở Google Colab

Truy cập:

https://colab.research.google.com

Tải notebook của dự án lên Colab.

---

### Bước 2: Kết nối Google Drive

Chạy đoạn mã:

```python
from google.colab import drive
drive.mount('/content/drive')
```
Link dataset: https://drive.google.com/drive/folders/1nF89-hq0YPAw6O5BgNXaO6cMX3sycq2K
---

### Bước 3: Chuẩn bị dữ liệu

Tạo thư mục dữ liệu trên Google Drive:

```text
MyDrive/
└── dataset/
    ├── Person_1/
    ├── Person_2/
    ├── Person_3/
    ├── Person_4/
    └── Person_5/
```

Đặt tất cả ảnh khuôn mặt vào đúng thư mục tương ứng với từng người.

---

### Bước 4: Cài đặt thư viện

```python
!pip install tensorflow
!pip install opencv-python
!pip install scikit-learn
```

---

### Bước 5: Huấn luyện hệ thống

Chạy lần lượt các khối lệnh trong notebook:

1. Đọc dữ liệu.
2. Tiền xử lý ảnh.
3. Trích xuất đặc trưng bằng ResNet50.
4. Chuẩn hóa L2.
5. Huấn luyện KNN.
6. Lưu mô hình.

---

### Bước 6: Nhận diện khuôn mặt mới

* Tải ảnh cần nhận diện lên Google Drive.
* Cập nhật đường dẫn ảnh trong notebook.
* Chạy phần dự đoán.

Hệ thống sẽ:

* Trích xuất đặc trưng khuôn mặt.
* So sánh với cơ sở dữ liệu.
* Trả về danh tính dự đoán.

---

## Thêm người mới vào hệ thống

Ưu điểm của mô hình CNN + KNN là không cần huấn luyện lại ResNet50.

Các bước:

1. Tạo thư mục mới cho người cần thêm.
2. Bổ sung ảnh vào dataset.
3. Chạy lại phần tạo vector đặc trưng.
4. Huấn luyện lại KNN.

Không cần huấn luyện lại mạng CNN.

---

## Kết quả thực nghiệm

Hệ thống:

* Nhận diện thành công các khuôn mặt trong tập thử nghiệm.
* Các ảnh của cùng một người được gom thành cụm gần nhau trong không gian đặc trưng.
* Đạt độ chính xác tương đối tốt trên bộ dữ liệu thực nghiệm.

Hiệu quả nhận diện phụ thuộc vào:

* Chất lượng ảnh.
* Điều kiện ánh sáng.
* Góc chụp khuôn mặt.
* Kích thước tập dữ liệu.

---

## Ưu điểm

* Độ chính xác khá cao trên dữ liệu nhỏ và vừa.
* Dễ dàng mở rộng dữ liệu.
* Không cần huấn luyện lại toàn bộ CNN khi thêm người mới.
* Triển khai đơn giản trên Google Colab.

---

## Hạn chế

* Bộ dữ liệu còn nhỏ.
* Chưa triển khai thời gian thực.
* Độ chính xác giảm khi khuôn mặt bị che khuất hoặc nghiêng nhiều.
* Chưa đánh giá trên tập dữ liệu lớn.

---

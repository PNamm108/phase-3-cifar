# Báo cáo Phase 3 – Phân loại ảnh với CIFAR
CNN là gì?
CNN (Convolutional Neural Network) là mạng neural tích chập dùng để xử lý ảnh. Các bộ lọc quét qua ảnh để học đặc trưng như đường biên, kết cấu và hình dạng. Qua nhiều lớp, mạng kết hợp các đặc trưng này để dự đoán ảnh thuộc lớp nào.

Kiến trúc ResNet-18
ResNet-18 là một kiến trúc CNN có 18 lớp chứa trọng số, được giới thiệu trong nghiên cứu Deep Residual Learning for Image Recognition. Điểm nổi bật là kết nối tắt, cho phép cộng đầu vào của một khối với kết quả biến đổi qua các lớp trong khối đó.
Công thức cơ bản là y = F(x) + x, trong đó x là đầu vào và F(x) là phần biến đổi mạng học được. Cơ chế này hỗ trợ truyền gradient và giúp việc huấn luyện mạng sâu dễ hơn. Bài báo gốc về ResNet

Ứng dụng
ResNet được sử dụng để phân loại ảnh. Phần trích xuất đặc trưng của mạng cũng có thể làm nền tảng cho các hệ thống phát hiện đối tượng và phân đoạn ảnh. Nghiên cứu về ứng dụng ResNet

Thực nghiệm trên CIFAR-100
CIFAR-100 gồm 60.000 ảnh màu kích thước 32 × 32 pixel, thuộc 100 lớp, với 50.000 ảnh huấn luyện và 10.000 ảnh kiểm thử. Mỗi ảnh trong bài thực nghiệm được phân loại vào một trong 100 lớp. Thông tin bộ dữ liệu CIFAR-100
Trong notebook, em sử dụng ResNet-18 với trọng số đã huấn luyện trên ImageNet, thay lớp phân loại cuối bằng lớp có 100 đầu ra, rồi huấn luyện tiếp toàn bộ mạng. Ảnh được đổi kích thước thành 64 × 64 và chuẩn hóa trước khi đưa vào mô hình. Torchvision cung cấp sẵn kiến trúc và trọng số này.

Kết quả thực nghiệm:
- **Bài 3.1** — [CNN cơ bản trên CIFAR-10](01_CNN_CIFAR10.ipynb).
  Huấn luyện từ đầu trong 5 epoch, đạt test accuracy **66,46%**.
- **Bài 3.2** — [ResNet-18 trên CIFAR-100](02_ResNet18_CIFAR100.ipynb).
  Dùng trọng số ImageNet và huấn luyện tiếp trong 5 epoch, đạt test accuracy **65,89%**.

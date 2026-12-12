NGUYỄN THẾ VĂN-26023058



1. Kết quả 14 file code mẫu

Cả 14/14 file chạy thành công, kết quả khớp với slide.

File	Nội dung	Kết quả chính
01_linreg	Hồi quy tuyến tính (giờ học, số buổi vắng → điểm)	Hệ số [0,88; −0,27], chặn 1,6; RMSE 0,71; R² 0,897; dự đoán 6 giờ, vắng 1 buổi = 6,6
02_gradient_descent	Hồi quy bằng hạ gradient	MSE 30,053 → 0,652; w = 0,873, b = 0,915
03_logistic	Hồi quy logistic (xác suất đậu)	Accuracy 0,867; 4 giờ học → P(đậu) = 0,492; 6 giờ → 0,976
04_knn_scratch	k-NN viết từ đầu trên Iris	Accuracy (k=5) = 0,978
05_tree	Cây quyết định độ sâu 3	Accuracy 0,933; in ra luật NẾU–THÌ
06_kmeans_scratch	k-means, 3 cụm khách hàng	Hội tụ sau 8 vòng; kích thước cụm 50 / 60 / 40
07_qlearning	Q-learning lưới 4×4	Chính sách học được đi vòng bẫy và tới đích
08_perceptron	Perceptron trên AND, OR, XOR	AND 1,00; OR 1,00; XOR 0,50
09_forward_backward	Lan truyền tới và ngược	p = 0,542; L = 0,21; dL/dW2 = [−0,147; −0,152]
10_mlp_scratch	Mạng 2–4–1 giải XOR	Loss 0,2749 → 0,0006; dự đoán [0,02; 0,98; 0,98; 0,03]
11_moons	So sánh 4 mô hình trên dữ liệu phi tuyến	Test: k-NN 0,950; MLP 0,942; Logistic 0,908; Cây 0,908
12_digits	MLP nhận dạng chữ số	Train 1,0; Test 0,976
13_conv	Tích chập Sobel	Ảnh 8×8 → bản đồ đặc trưng 6×6
14_regularization	Điều chuẩn mạng nơ-ron	Test: không điều chuẩn 0,850; weight decay 0,858; early stopping 0,800
2. Slide 83: k-NN vs MLP trên Iris

Thiết lập: 150 mẫu, chia train/test = 70/30 (105/45 mẫu), random_state=42, stratify=y. Chuẩn hóa bằng StandardScaler (chỉ fit trên tập train). k-NN dùng k=5; MLP có 2 lớp ẩn (16, 8), max_iter=2000.

Mô hình	Train	Test (Accuracy)	Mẫu nhầm	CV 5 phần (150 mẫu)
k-NN (k=5), có chuẩn hóa	0,981	0,911	4 virginica → versicolor	0,960 ± 0,025
k-NN (k=5), không chuẩn hóa	0,971	0,978	1 virginica → versicolor	0,973 ± 0,025
MLP (16, 8), có chuẩn hóa	0,990	0,956	2 virginica → versicolor	0,967 ± 0,030

Nhận xét:

Cùng có chuẩn hóa thì MLP nhỉnh hơn k-NN: test 0,956 so với 0,911 (hơn 2 mẫu trên 45 mẫu), CV 5 phần 0,967 so với 0,960. Chênh lệch khá nhỏ nên hai mô hình gần như ngang nhau.
Mẫu đoán nhầm đều là virginica bị nhận thành versicolor; setosa đoán đúng 100%.
k-NN không chuẩn hóa (test 0,978; CV 0,973) tốt hơn bản có chuẩn hóa (0,911; CV 0,960). Có thể vì 4 đặc trưng của Iris đều đo bằng cm nên không cần chuẩn hóa.

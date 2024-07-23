# Supervised learning 
- Kết quả đầu ra tương ứng với đầu vào 
- Dữ liệu có thể có các đặc điểm rất khác nhau; Nó có thể rời rạc hoặc liên tục, chiều thấp hoặc chiều cao, và có độ dài không đổi hoặc thay đổi.

- To make the prediction, we need a model f[•] that takes input x and returns y, so
 y =f[x].
- Khi chúng ta tính toán dự đoán y từ đầu vào x, chúng ta gọi đây là suy luận. (inference)
## LOSS
- Chúng ta cần một cách tiếp cận có nguyên tắc để quyết định thông số nào φ tốt hơn các thông số khác. Để kết thúc này, chúng tôi gán một giá trị số cho mỗi lựa chọn tham số định lượng mức độ không khớp giữa mô hình và dữ liệu. Chúng tôi gọi giá trị này là sự mất mát; Mất mát thấp hơn có nghĩa là phù hợp hơn.

## Training
- Quá trình tìm kiếm các thông số giảm thiểu tổn thất được gọi là _model fitting_, _training_ or _learning_. Phương pháp cơ bản là chọn ngẫu nhiên các tham số ban đầu và sau đó cải thiện chúng bằng cách _"đi xuống" (walking down)_ hàm mất cho đến khi chúng chạm đáy. 
- Một cách để làm điều này là đo độ dốc của bề mặt tại vị trí hiện tại và thực hiện một bước theo hướng xuống dốc nhất. Sau đó, chúng tôi lặp lại quá trình này cho đến khi gradient phẳng và chúng tôi không thể cải thiện thêm.

## Testing
- Sau khi đào tạo mô hình, chúng ta muốn biết nó sẽ hoạt động như thế nào trong thế giới thực. Chúng tôi thực hiện điều này bằng cách tính toán tổn thất trên một bộ dữ liệu thử nghiệm riêng biệt. 
- Mức độ mà độ chính xác dự đoán khái quát cho dữ liệu thử nghiệm phụ thuộc một phần vào mức độ đại diện và hoàn thành dữ liệu đào tạo. Tuy nhiên, nó cũng phụ thuộc vào mức độ biểu cảm của mô hình. 
- Một mô hình đơn giản như một đường thẳng có thể không nắm bắt được mối quan hệ thực sự giữa đầu vào và đầu ra. Điều này được gọi là underfitting. 
- Ngược lại, một mô hình có thể mô tả các đặc thù thống kê của dữ liệu đào tạo không điển hình và dẫn đến các dự đoán bất thường. Điều này được gọi là overfitting

##  Loss functions vs. cost functions
### Loss functions
- Đo lường mức độ sai lệch giữa giá trị dự đoán của mô hình và giá trị thực tế cho một lần tính toán duy nhất.
- Được sử dụng để đánh giá hiệu suất của mô hình trên một ví dụ dữ liệu cụ thể.

### Cost functions
-  Đo lường mức độ sai lệch trung bình của mô hình trên toàn bộ tập dữ liệu huấn luyện. Nói cách khác, đây là tổng giá trị loss function của tất cả các ví dụ trong tập dữ liệu, được chia cho số lượng ví dụ.
- Được sử dụng để đánh giá hiệu suất tổng thể của mô hình trên toàn bộ tập dữ liệu huấn luyện. Mục tiêu trong học máy là tối thiểu hóa cost function để tìm ra mô hình có khả năng dự đoán chính xác nhất.

### Ví dụ 
Giả sử bạn đang xây dựng mô hình dự đoán giá nhà.
- Loss function: Khi bạn tính toán giá dự đoán cho một ngôi nhà cụ thể, sự chênh lệch giữa giá dự đoán và giá bán thực tế là loss function cho ví dụ dữ liệu đó.
- Cost function: Sau khi huấn luyện mô hình trên toàn bộ tập dữ liệu nhà, cost function sẽ là giá trị trung bình tuyệt đối của sự chênh lệch giữa giá dự đoán và giá bán thực tế cho tất cả các ngôi nhà trong tập dữ liệu.

### Tóm lại:
Loss function: Đo lường sai số cho một ví dụ dữ liệu.
Cost function: Đo lường sai số trung bình trên toàn bộ tập dữ liệu huấn luyện.

# Unsupervised learning 
- Xây dựng một mô hình từ dữ liệu đầu vào mà không có nhãn đầu ra tương ứng
- Dữ liệu có thể có các đặc điểm rất khác nhau; Nó có thể rời rạc hoặc liên tục, chiều thấp hoặc chiều cao, và có độ dài không đổi hoặc thay đổi.

# Connecting supervised and unsupervised learning
- Điều này có ba lợi thế. 
- Đầu tiên, chúng ta có thể cần ít cặp văn bản / hình ảnh hơn để tìm hiểu ánh xạ này khi đầu vào và đầu ra có chiều thấp hơn. 
- Thứ hai, chúng ta có nhiều khả năng tạo ra một hình ảnh trông hợp lý; Bất kỳ giá trị hợp lý nào của các biến tiềm ẩn sẽ tạo ra một cái gì đó trông giống như một ví dụ hợp lý. 
- Thứ ba, nếu chúng ta giới thiệu tính ngẫu nhiên cho ánh xạ giữa hai tập hợp các biến tiềm ẩn hoặc ánh xạ từ các biến tiềm ẩn đến hình ảnh, thì chúng ta có thể tạo ra nhiều hình ảnh được mô tả tốt bằng chú thích

# Reinforcement learning
- Mô hình này giới thiệu ý tưởng về một tác nhân sống trong một thế giới và có thể thực hiện một số hành động nhất định ở mỗi bước thời gian. Các hành động thay đổi trạng thái của hệ thống nhưng không nhất thiết phải theo cách xác định.
- ex : teaching a robot, learning to play chess


# CHAPTER 3 : Shallow neural networks (Mạng nơ-ron nông)
- Mạng nơ-ron nông là mạng có một lớp ẩn.
- Chúng (i) tính toán một số hàm tuyến tính của đầu vào, (ii) truyền từng kết quả thông qua một hàm kích hoạt và sau đó (iii) lấy một tổ hợp tuyến tính của các kích hoạt này để tạo thành đầu ra. 
- Mạng nơ-ron nông đưa ra dự đoán y dựa trên đầu vào x bằng cách chia không gian đầu vào thành một bề mặt liên tục của các vùng tuyến tính từng phần. Với đủ đơn vị ẩn (tế bào thần kinh), mạng lưới thần kinh nông có thể xấp xỉ bất kỳ chức năng liên tục nào với độ chính xác tùy ý.


### ReLU
- Tuy nhiên, hàm ReLU có nhược điểm là đạo hàm của nó bằng 0 đối với đầu vào âm. Nếu tất cả các ví dụ đào tạo tạo ra đầu vào tiêu cực cho một hàm ReLU nhất định, thì chúng ta không thể cải thiện các tham số đưa vào ReLU này trong quá trình đào tạo. Độ dốc đối với trọng lượng đến là phẳng cục bộ, vì vậy chúng ta không thể "xuống dốc". Điều này được gọi là vấn đề ReLU sắp chết (Dying ReLU problem)

# CHAPTER 4 : DEEP NEURAL NETWORKS
## Hyperparameters 
### Hyperparameter (hay siêu tham số) là một loại tham số đặc biệt trong học máy, có vai trò điều chỉnh và cấu hình quá trình học tập của mô hình. Khác với các tham số thông thường được học từ dữ liệu, hyperparameter được thiết lập thủ công bởi người dùng hoặc được tự động tối ưu hóa thông qua các phương pháp tìm kiếm tốt nhất. 
- Ví dụ : Tốc độ học tập (learning rate): Quyết định tốc độ cập nhật các tham số của mô hình trong quá trình huấn luyện. Số lượng lớp ẩn (number of hidden layers): Xác định số lượng lớp ẩn trong mạng nơ-ron nhân tạo. Kích thước bộ nhớ đệm (batch size): Số lượng mẫu dữ liệu được xử lý cùng một lúc trong quá trình huấn luyện. SIÊU THAM SỐ LÀ NHỮNG CHỈ SỐ SẼ KHÔNG THAY ĐỔI TRONG QUÁ TRÌNH HUẤN LUYỆN DỮ LIỆU vd: batch, epochs, unit,...
- Chúng ta có thể mở rộng việc xây dựng mạng sâu đến nhiều hơn hai lớp ẩn; 
- Các mạng hiện đại có thể có hơn một trăm lớp với hàng ngàn đơn vị ẩn ở mỗi lớp. 
- Số lượng đơn vị ẩn trong mỗi lớp được gọi là chiều rộng của mạng (_width_) và số lớp ẩn là độ sâu(_depth_).
- Tổng số đơn vị ẩn là thước đo dung lượng của mạng.
- Chúng tôi biểu thị số lượng lớp là K và số lượng đơn vị ẩn trong mỗi lớp là D1, D2 ,..., DK. Đây là những ví dụ về siêu tham số. '
- Hyperparameters là các đại lượng được chọn trước khi chúng ta tìm hiểu các tham số mô hình (tức là các thuật ngữ độ dốc và chặn). Đối với các siêu tham số cố định (ví dụ: K = 2 lớp với Dk = 3 đơn vị ẩn trong mỗi lớp), mô hình mô tả một họ hàm và các tham số xác định hàm cụ thể. Do đó, khi chúng ta cũng xem xét các siêu tham số, chúng ta có thể nghĩ về các mạng thần kinh như đại diện cho một họ các họ chức năng liên quan đến đầu vào đến đầu ra




# CHAPTER 5 : LOSS FUNCTION
## Recipe for constructing loss functions (Công thức xây dựng)
Công thức xây dựng các hàm tổn thất cho dữ liệu huấn luyện {xi,yi} bằng cách sử dụng phương pháp maximum
 likelihood : 
- 1. Chọn một phân bố xác suất phù hợp Pr(y|θ) được xác định trên miền của các dự đoán y với các tham số phân phối θ. 
- 2. Đặt mô hình máy học f[x,φ] để dự đoán một hoặc nhiều tham số này, sao cho θ =f[x,φ] và Pr(y|θ) = Pr(y|f[x,φ]). 
- 3. Để huấn luyện mô hình, hãy tìm các tham số mạng ˆ φ giảm thiểu hàm mất khả năng nhật ký âm trên các cặp tập dữ liệu đào tạo {xi,yi}: I ˆ φ=argmin φ L[φ] =argmin φ − i=1 logPr(yi|f[xi,φ]) . 
- 4. Để thực hiện suy luận cho một ví dụ kiểm tra mới x, hãy trả về phân phối đầy đủ Pr(y|f[x, ˆ φ]) hoặc giá trị mà phân phối này được tối đa hóa.
## Least squares loss function (hàm mất mát bình phương nhỏ nhất)

- ĐN1 :  Least squares loss function (hàm mất mát bình phương nhỏ nhất) là một loại hàm mất mát phổ biến được sử dụng trong học máy, đặc biệt là trong các bài toán hồi quy tuyến tính (linear regression). Mục tiêu của hàm này là tìm ra mô hình tốt nhất để dự đoán giá trị liên tục dựa trên dữ liệu huấn luyện.

- ĐN 2 : Hàm mất mát bình phương nhỏ nhất (least squares loss function) là một phương pháp để đo lường sai số giữa các giá trị dự đoán và các giá trị thực tế trong các mô hình học máy. Cụ thể, trong bài toán hồi quy tuyến tính, hàm mất mát này thường được sử dụng để tính toán sai số bình phương trung bình của các dự đoán so với các giá trị quan sát được. Công thức của hàm mất mát bình phương nhỏ nhất được biểu diễn như sau:

![image](https://github.com/user-attachments/assets/e94a70e8-2ec4-4ff1-a4ae-0b8c7c972c43)

## Cross-entropy loss 
Hàm mất mát cross-entropy (cross-entropy loss) là một hàm mất mát phổ biến được sử dụng trong các mô hình phân loại, đặc biệt là trong học sâu (deep learning). Hàm này đo lường sự khác biệt giữa hai xác suất phân phối: phân phối dự đoán (predicted distribution) và phân phối thực tế (true distribution).
![image](https://github.com/user-attachments/assets/198c0d98-5f5d-430c-b8f4-9d76958fe861)

### Ý nghĩa 
Hàm mất mát cross-entropy đo lường mức độ giống nhau giữa phân phối xác suất dự đoán và phân phối xác suất thực tế. Nếu phân phối dự đoán giống với phân phối thực tế, giá trị hàm mất mát sẽ nhỏ, ngược lại, nếu hai phân phối này khác nhau nhiều, giá trị hàm mất mát sẽ lớn. Mục tiêu của việc huấn luyện mô hình là giảm giá trị hàm mất mát này đến mức nhỏ nhất có thể.

## Dưới đây là một danh sách các hàm mất mát (loss functions) phổ biến được sử dụng trong học máy và học sâu
![image](https://github.com/user-attachments/assets/9d0a39ad-47ce-45d8-92d5-c44646a7ecac)
![image](https://github.com/user-attachments/assets/28da9a0b-3f2a-459a-b245-f9a63a8cb798)



# CHAPTER 6 : FITTING MODEL
- Sự mất mát phụ thuộc vào các paramater và chương này xem xét cách tìm các giá trị tham số để giảm thiểu tổn thất này. 
- Điều này được gọi là học các tham số của mạng hoặc đơn giản là training hoặc fitting với mô hình. 
- Quá trình này là chọn các giá trị tham số ban đầu và sau đó lặp lại hai bước sau: (i) tính đạo hàm (gradient) của tổn thất đối với các tham số và (ii) điều chỉnh các tham số dựa trên gradient để giảm tổn thất. Sau nhiều lần lặp lại, chúng tôi hy vọng sẽ đạt được mức tối thiểu tổng thể của chức năng mất mát.

## Gradient descent
- Gradient descent (quyết định dựa trên gradient) là một phương pháp tối ưu hóa phổ biến được sử dụng trong học máy và học sâu để tìm các giá trị tối ưu của các tham số mô hình. Mục tiêu của gradient descent là tìm giá trị tối thiểu của một hàm mất mát (loss function), từ đó cải thiện hiệu suất của mô hình.
![image](https://github.com/user-attachments/assets/1f26c425-aad8-4b1f-bd4d-fea5222fa8b2)

## Stochastic gradient descent
- Một trong những vấn đề chính là đích đến cuối cùng của thuật toán gradient descent hoàn toàn được xác định bởi điểm bắt đầu. Stochastic gradient descent (SGD) cố gắng khắc phục vấn đề này bằng cách thêm một số nhiễu vào gradient ở mỗi bước. Giải pháp vẫn di chuyển xuống dốc trung bình, nhưng tại bất kỳ lần lặp lại nào, hướng được chọn không nhất thiết phải theo hướng xuống dốc nhất. Thật vậy, nó có thể không xuống dốc chút nào. Thuật toán SGD có khả năng di chuyển tạm thời lên dốc và do đó nhảy từ một "thung lũng" của hàm mất mát sang một "thung lũng" khác.


### Batches
- Batch size là một siêu tham số của gradient descent kiểm soát số lượng mẫu đào tạo để làm việc thông qua trước khi các thông số bên trong của mô hình được cập nhật
- Batch size là 1 siêu tham số xác định số lượng mẫu cần xử lý trước khi cập nhật các tham số mô hình bên trong
- Có 3 loại : 
 . Batch Gradient Descent : Batch size = size of training data
 . Stochastic Gradient Descent : Batch size = 1 
 . Mini-Batch Gradient Descent : 1 < Batch size < size of trainning set (ex.32,64,128,..)

### Điều gì xảy ra nếu tập dữ liệu không chia đều  ? 
- Điều này có thể và không xảy ra thường xuyên khi trainning model. Nó chỉ đơn giản có nghĩa là batch cuối cùng có ít mẫu hơn các lô khác.




### Epochs
- *Epoch là một siêu tham số xác định số lần mà thuật toán học tập sẽ hoạt động thông qua toàn bộ tập dữ liệu đào tạo.
- 1 epoch có nghĩa là mỗi mẫu trong tập dữ liệu đào tạo đã có cơ hội cập nhật các tham số mô hình bên trong. 1 epoch bao gồm 1 hoặc nhiều batch. 

### Ví dụ : 
Bộ dữ liệu gồm 200 bức ảnh
Epoch = 10
Batch size = 5

Ta có thể tính toán số lần cập nhật tham số như sau:
1. Tính toán số batch trong một epoch:
- Số batch trong một epoch = Số lượng mẫu trong tập dữ liệu / Kích thước batch
- Số batch = 200 ảnh / 5 ảnh/batch = 40 batch
2. Tính toán tổng số batch được sử dụng trong quá trình huấn luyện:
- Tổng số batch = Số epoch * Số batch/epoch
- Tổng số batch = 10 epoch * 40 batch/epoch = 400 batch
3. Tính toán số lần cập nhật tham số:
- Trong mỗi batch, mô hình sẽ cập nhật tham số dựa trên số lượng mẫu trong batch.
- Do đó, số lần cập nhật tham số bằng tổng số batch * số mẫu/batch
- Số lần cập nhật tham số = 400 batch * 5 ảnh/batch = 2000 lần cập nhật
Kết luận:
Với bộ dữ liệu 200 bức ảnh, epoch = 10, batch size = 5, mô hình sẽ có tổng cộng 2000 lần cập nhật tham số trong quá trình huấn luyện.
Lưu ý:
- Việc tính toán này giả định rằng mô hình duyệt qua toàn bộ tập dữ liệu trong mỗi epoch. Một số mô hình có thể sử dụng các kỹ thuật như shuffling và sampling để thay đổi thứ tự các mẫu trong mỗi epoch, dẫn đến số lần cập nhật tham số có thể thay đổi đôi chút.
- Số lần cập nhật tham số là một chỉ số hữu ích để đánh giá mức độ phức tạp của quá trình huấn luyện. Tuy nhiên, nó không phải là yếu tố duy nhất quyết định hiệu suất của mô hình. Các yếu tố khác như kiến trúc mô hình, hàm kích hoạt, hàm mất mát, v.v. cũng đóng vai trò quan trọng.
Slide 91 


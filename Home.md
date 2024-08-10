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


## Adam - Adaptive moment estimations 
Gradient descent với kích thước bước cố định có đặc tính không mong muốn sau: 
- nó thực hiện các điều chỉnh lớn đối với các tham số liên quan đến gradient lớn (có lẽ chúng ta nên thận trọng hơn) và điều chỉnh nhỏ đối với các tham số liên quan đến gradient nhỏ (nơi có lẽ chúng ta nên khám phá thêm). 
- Khi độ dốc của bề mặt tổn thất dốc hơn nhiều theo hướng này so với hướng khác, rất khó để chọn tốc độ học tập (i) tiến bộ tốt theo cả hai hướng và (ii) ổn định

### Adaptive moment estimations (Ước tính khoảnh khắc thích ứng), hay AME, lấy ý tưởng này và thêm động lượng cho cả ước tính độ dốc và gradient bình phương

- Adapt momentive estimations (AME), hay còn gọi là ước tính khoảnh khắc thích ứng, là một kỹ thuật thống kê được sử dụng để ước tính các tham số của mô hình thống kê theo thời gian thực. Kỹ thuật này đặc biệt hữu ích trong các tình huống mà dữ liệu đến liên tục và cần được phân tích ngay lập tức để đưa ra quyết định.

# CHAPTER 7 :  Gradients and initialization


# CHAPTER 8 :  Measuring performance
 Noise, bias, and variance

## Noise 
- noise có thể phát sinh do có một yếu tố ngẫu nhiên thực sự trong quá trình tạo dữ liệu, vì một số dữ liệu bị gắn nhãn sai hoặc vì có các biến giải thích khác không được quan sát. Trong một số ít trường hợp, noise có thể vắng mặt; 
Ví dụ, một mạng có thể xấp xỉ một hàm xác định nhưng đòi hỏi tính toán quan trọng để đánh giá. Tuy nhiên, noise thường là một hạn chế cơ bản về hiệu suất thử nghiệm có thể'

## Bias 
- Nguồn lỗi tiềm ẩn thứ hai có thể xảy ra do mô hình không đủ linh hoạt để phù hợp với chức năng thực sự một cách hoàn hảo. Ví dụ, mô hình mạng nơ-ron ba vùng không thể mô tả chính xác chức năng bán hình sin, ngay cả khi các tham số được chọn tối ưu. Điều này được gọi là bias.
- bias (độ lệch) là một sai số hệ thống xảy ra khi kết quả dự đoán của mô hình không khớp với giá trị thực tế do một số yếu tố nhất định.
Nói cách khác, bias thể hiện sự thiên vị của mô hình trong việc dự đoán, dẫn đến kết quả không chính xác và không phản ánh đúng bản chất của dữ liệu.

### Có hai loại bias chính trong deep learning:
- Bias dữ liệu: Loại bias này xuất phát từ thiếu sót hoặc sự thiên vị trong tập dữ liệu huấn luyện mô hình. 
Ví dụ: nếu tập dữ liệu huấn luyện chỉ bao gồm hình ảnh mèo và chó, mô hình sẽ có bias đối với hai loại động vật này và có thể gặp khó khăn khi phân biệt các loài động vật khác.
- Bias mô hình: Loại bias này xuất phát từ cấu trúc hoặc kiến trúc của mô hình học máy. 
Ví dụ: một mô hình học máy tuyến tính đơn giản có thể có bias cao khi xử lý các mối quan hệ phi tuyến tính trong dữ liệu.

## Variance
- Trong deep learning, variance (phương sai) là một thước đo mức độ biến động của các dự đoán của mô hình học máy. Nó thể hiện mức độ mà các dự đoán của mô hình thay đổi khi mô hình được huấn luyện trên các tập dữ liệu khác nhau nhưng có cùng kích thước và phân phối dữ liệu.

- Nói cách khác, variance cao cho thấy rằng mô hình học máy rất nhạy cảm với những thay đổi nhỏ trong dữ liệu huấn luyện. Điều này có thể dẫn đến việc mô hình học quá khớp với tập dữ liệu huấn luyện và không thể tổng quát hóa tốt cho các tập dữ liệu mới.

- Chúng tôi có các ví dụ đào tạo hạn chế và không có cách nào để phân biệt các thay đổi tematic của hệ thống trong chức năng cơ bản với nhiễu trong dữ liệu cơ bản. Khi chúng ta lắp một mô hình, chúng ta không có được xấp xỉ gần nhất có thể với hàm ing cơ bản thực sự. Thật vậy, đối với các bộ dữ liệu đào tạo khác nhau, kết quả sẽ hơi khác nhau mỗi lần. Nguồn biến thiên bổ sung này trong hàm được trang bị được gọi là phương sai. Trong thực tế, cũng có thể có phương sai bổ sung do thuật toán học ngẫu nhiên, không nhất thiết phải hội tụ vào cùng một giải pháp mỗi lần.


### Trong phần trước, chúng ta đã thấy rằng lỗi kiểm tra kết quả từ ba nguồn: nhiễu, sai lệch và phương sai. Thành phần noise là không thể vượt qua; Chúng tôi không thể làm gì để phá vỡ điều này và nó đại diện cho một giới hạn cơ bản về hiệu suất mô hình. Tuy nhiên, có thể giảm hai điều khoản còn lại.

## Reducing variance -> tăng số lượng data train
- Hãy nhớ lại rằng phương sai là kết quả của dữ liệu đào tạo ồn ào hạn chế (limmit noyse trainning data). Việc lắp mô hình vào hai bộ đào tạo khác nhau dẫn đến các thông số paramater hơi khác nhau. 
- Theo đó, chúng ta có thể giảm phương sai bằng cách tăng số lượng dữ liệu đào tạo. Điều này tính trung bình tiếng ồn vốn có và đảm bảo rằng không gian đầu vào được lấy mẫu tốt.

## Reducing bias -> tăng công suất mô hình, thêm nhiều unit hoặc layer ẩn
- Thuật ngữ bias là kết quả của việc mô hình không có khả năng mô tả hàm cơ bản thực sự. Điều này cho thấy rằng chúng ta có thể giảm lỗi này bằng cách làm cho mô hình linh hoạt hơn. Điều này thường được thực hiện bằng cách tăng công suất mô hình. Đối với mạng lưới thần kinh, điều này có nghĩa là thêm nhiều đơn vị ẩn và / hoặc các lớp ẩn.

### Tuy nhiên, tác dụng phụ bất ngờ là tăng dung lượng mô hình. Đối với tập dữ liệu đào tạo có kích thước cố định, thuật ngữ phương sai tăng khi dung lượng mô hình tăng. Do đó, việc tăng dung lượng mô hình không nhất thiết làm giảm lỗi kiểm tra. Điều này được gọi là bias-variance trade-off..



##  Choosing hyperparameters

- Đối với một deep network, dung lượng mô hình phụ thuộc vào số lượng hidden layer và hidden unit trên mỗi lớp cũng như các khía cạnh khác của kiến trúc mà chúng tôi chưa giới thiệu. Hơn nữa, việc lựa chọn thuật toán học tập và bất kỳ thông số liên quan nào (tỷ lệ học tập, v.v.) cũng ảnh hưởng đến hiệu suất kiểm tra. Các phần tử này được gọi chung là siêu tham số. Quá trình tìm kiếm các siêu tham số tốt nhất được gọi là hyperparameter search hoặc (khi tập trung vào cấu trúc mạng) neural architecture search.

- Các siêu tham số thường được chọn theo kinh nghiệm; Chúng tôi đào tạo nhiều mô hình với các siêu thông số ent khác nhau trên cùng một bộ đào tạo, đo lường hiệu suất của chúng và giữ lại mô hình tốt nhất. 

- Tuy nhiên, chúng tôi không đo lường hiệu suất của chúng trên bộ thử nghiệm; Điều này sẽ thừa nhận khả năng các siêu tham số này chỉ hoạt động tốt cho bộ thử nghiệm nhưng không khái quát hóa để tiếp tục dữ liệu. Thay vào đó, chúng tôi giới thiệu tập dữ liệu thứ ba được gọi là validation set. Đối với mỗi lựa chọn siêu tham số, chúng tôi đào tạo mô hình liên quan bằng cách sử dụng bộ đào tạo và đánh giá hiệu suất trên validation set.. Cuối cùng, chúng tôi chọn mô hình hoạt động tốt nhất trên bộ xác thực và đo lường hiệu suất của nó trên bộ thử nghiệm. Về nguyên tắc, điều này sẽ đưa ra một ước tính hợp lý về hiệu suất thực sự.

- Không gian siêu tham số thường nhỏ hơn không gian tham số nhưng vẫn quá lớn để thử mọi kết hợp một cách triệt để. Thật không may, nhiều siêu tham số là rời rạc (ví dụ: số lượng lớp ẩn) và các siêu tham số khác có thể có điều kiện với nhau (ví dụ: chúng ta chỉ cần chỉ định số lượng đơn vị ẩn trong lớp ẩn thứ mười nếu có mười lớp trở lên). Do đó, chúng ta không thể dựa vào các phương pháp giảm độ dốc như chúng ta đã làm để học các tham số mô hình. Các thuật toán tối ưu hóa siêu tham số lấy mẫu thông minh không gian của các siêu tham số, phụ thuộc vào các kết quả trước đó. Quy trình này tốn kém về mặt tính toán vì chúng ta phải đào tạo toàn bộ mô hình và đo lường hiệu suất xác thực cho mỗi kết hợp siêu tham số.


# CHAPTER 9 :  Regularization - dùng để giảm overfitting
- Regularization (chính quy hóa) là một kỹ thuật quan trọng trong deep learning nhằm giảm thiểu overfitting và cải thiện khả năng tổng quát hóa của mô hình.
- Overfitting xảy ra khi mô hình học quá khớp với tập dữ liệu huấn luyện, dẫn đến việc mô hình có thể ghi nhớ chính xác từng điểm dữ liệu nhưng lại không thể dự đoán chính xác cho các dữ liệu mới chưa từng gặp trước đây.
- Khả năng tổng quát hóa là khả năng của mô hình học máy có thể hoạt động tốt trên các dữ liệu mới, chưa từng gặp trước đây.

## Explicit regularization
- Explicit regularization (chính quy hóa rõ ràng) là một kỹ thuật trong học máy nhằm giảm thiểu overfitting (học quá khớp) và cải thiện khả năng tổng quát hóa (khả năng hoạt động tốt trên dữ liệu mới) của mô hình học máy.
### Cách thức hoạt động:
Explicit regularization hoạt động bằng cách thêm một hàm penalty (phạt) vào hàm loss (mất mát) của mô hình. Hàm penalty này sẽ penalize (phạt) độ phức tạp của mô hình, giúp ngăn chặn mô hình học quá khớp với dữ liệu huấn luyện.


##  Implicit regularization
- Implicit regularization (chính quy hóa ngầm) là một kỹ thuật trong học máy nhằm giảm thiểu overfitting (học quá khớp) và cải thiện khả năng tổng quát hóa (khả năng hoạt động tốt trên dữ liệu mới) của mô hình học máy.
### Cách thức hoạt động:
Implicit regularization hoạt động bằng cách sử dụng các kiến trúc mạng nơ-ron có cấu trúc phức tạp hơn, giúp giảm thiểu khả năng overfitting của mô hình.


## Heuristics to improve performance
### Early stopping
- Khái niệm: Early stopping là một kỹ thuật giúp ngăn chặn overfitting bằng cách dừng quá trình huấn luyện của mô hình học máy trước khi nó học quá khớp với tập dữ liệu huấn luyện.
- Cách thức hoạt động: Trong quá trình huấn luyện, mô hình sẽ được đánh giá trên một tập dữ liệu riêng biệt gọi là tập validation (xác thực). Early stopping theo dõi hiệu suất của mô hình trên tập validation. Khi hiệu suất trên tập validation bắt đầu giảm nghĩa là mô hình đang bắt đầu học quá khớp với tập dữ liệu huấn luyện, quá trình huấn luyện sẽ dừng lại.
- Ưu điểm: Early stopping là một kỹ thuật đơn giản và hiệu quả để ngăn chặn overfitting. Nó có thể giúp cải thiện hiệu suất của mô hình trên các dữ liệu mới, chưa từng gặp trước đây.
- Nhược điểm: Việc lựa chọn thời điểm dừng tối ưu (khi nào hiệu suất trên tập validation bắt đầu giảm) có thể tốn thời gian và cần kinh nghiệm.
### Ensembling
- Khái niệm: Ensembling là một kỹ thuật kết hợp nhiều mô hình học máy yếu (weak learner) để tạo thành một mô hình mạnh (strong learner). Mục đích là để cải thiện độ chính xác và tính ổn định của mô hình.

Các phương pháp ensembling phổ biến:

- Bagging (Bootstrap Aggregating): Huấn luyện nhiều mô hình trên các tập dữ liệu bootstrap khác nhau được lấy ngẫu nhiên có thay thế từ tập dữ liệu gốc. Dự đoán cuối cùng được đưa ra bằng cách lấy trung bình cộng (đối với các bài toán hồi quy) hoặc lấy biểu quyết đa số (đối với các bài toán phân loại) kết quả dự đoán của các mô hình yếu.
- Boosting: Huấn luyện tuần tự các mô hình yếu, mỗi mô hình tiếp theo sẽ tập trung vào những lỗi mà các mô hình trước đó mắc phải. Dự đoán cuối cùng được đưa ra bằng cách tính tổng hợp các dự đoán của các mô hình yếu.

- Ưu điểm: Ensembling có thể cải thiện đáng kể độ chính xác và tính ổn định của mô hình so với việc sử dụng một mô hình đơn.
- Nhược điểm: Ensembling có thể phức tạp hơn để triển khai và tính toán so với việc sử dụng một mô hình đơn.
### Dropout
- Khái niệm: Dropout là một kỹ thuật ngẫu nhiên loại bỏ một tỷ lệ nhất định các neuron trong mạng nơ-ron trong quá trình huấn luyện. Mục đích là để ngăn chặn các neuron trở nên phụ thuộc quá nhiều vào nhau, từ đó giảm thiểu overfitting.
- Cách thức hoạt động: Trong mỗi lần cập nhật tham số (update) của quá trình huấn luyện, một tỷ lệ nhất định các neuron sẽ bị vô hiệu hóa (set to zero) và không tham gia vào quá trình tính toán. Điều này buộc mạng nơ-ron phải học các đặc trưng của dữ liệu một cách độc lập hơn, thay vì phụ thuộc vào các neuron khác.
- Ưu điểm: Dropout là một kỹ thuật đơn giản và hiệu quả để giảm thiểu overfitting. Nó dễ dàng áp dụng cho các kiến trúc mạng nơ-ron khác nhau.
- Nhược điểm: Dropout có thể làm tăng thời gian huấn luyện của mô hình do cần nhiều lần cập nhật tham số hơn.
### Applying noise
- Khái niệm: Applying noise là kỹ thuật thêm một lượng nhiễu nhỏ vào dữ liệu huấn luyện. Mục đích là để làm cho dữ liệu huấn luyện đa dạng hơn và ngăn chặn mô hình học quá khớp với các đặc điểm nhiễu trong dữ liệu gốc.

Các phương pháp applying noise phổ biến:
- Thêm nhiễu Gaussian: Thêm một lượng nhỏ nhiễu theo phân phối chuẩn (Gaussian) vào các đặc trưng của dữ liệu huấn luyện.
- Random flipping (đảo ngẫu nhiên): Đảo ngẫu nhiên một số pixel của ảnh (đối với bài toán xử lý ảnh) hoặc giá trị của một số thuộc tính (đối với các bài toán khác).

- Ưu điểm: Applying noise có thể là một kỹ thuật đơn giản để cải thiện khả năng tổng quát hóa của mô hình.
- Nhược điểm: Cần lựa chọn mức độ nhiễu phù hợp để tránh làm giảm chất lượng của dữ liệu huấn luyện.
### Bayesian inference
- Khái niệm: Bayesian inference là một phương pháp thống kê để cập nhật niềm tin của chúng ta về các tham số của mô hình học máy dựa trên bằng chứng (dữ liệu).
- Cách thức hoạt động:
+ Thay vì chỉ ước tính một giá trị điểm cho các tham số của mô hình, Bayesian inference sử dụng phân phối xác suất để biểu diễn niềm tin của chúng ta về các tham số này.
+ Trước khi quan sát dữ liệu (prior), chúng ta có thể có một phân phối xác suất ban đầu về các tham số.
+ Sau khi quan sát dữ liệu (likelihood), chúng ta sử dụng định lý Bayes để cập nhật phân phối xác suất ban đầu thành phân phối xác suất hậu nghiệm (posterior), phản ánh niềm tin của chúng ta về các tham số sau khi tính đến dữ liệu.
- Ưu điểm:
+ Bayesian inference cung cấp một cách thống kê để tính toán mức độ không chắc chắn của mô hình.
+ Nó có thể được sử dụng để kết hợp thông tin trước (prior knowledge) vào quá trình học máy.
- Nhược điểm:
+ Bayesian inference có thể phức tạp hơn để tính toán so với các phương pháp học máy truyền thống.
+ Việc lựa chọn phân phối xác suất trước phù hợp có thể ảnh hưởng đến kết quả.
### Transfer learning and multi-task learning
### Self-supervised learning
### Augmentation

# CHAPTER 10 : Convolutional Networks
Hình ảnh có ba thuộc tính cho thấy sự cần thiết của mô hình kiến trúc chuyên dụng. 
1. High-dimensional
2. Nearby image pixels are statistically related
3. The interpretation of an image is stable under geometric transformations

Các lớp tích chập xử lý từng vùng hình ảnh cục bộ một cách độc lập, sử dụng các tham số được chia sẻ trên toàn bộ hình ảnh. Chúng sử dụng ít tham số hơn các lớp được kết nối đầy đủ, khai thác mối quan hệ không gian giữa các pixel gần đó và không phải học lại cách giải thích các pixel ở mọi vị trí. Một mạng chủ yếu bao gồm các lớp tích chập được gọi là mạng nơ-ron tích chập hoặc CNN.

## Convolutional networks for 1D inputs
Mạng tích chập bao gồm một loạt các lớp chập, mỗi lớp đều tương đương với dịch thuật. Chúng cũng thường bao gồm các cơ chế tổng hợp gây ra sự bất biến một phần cho bản dịch. 

### Padding
Có hai cách tiếp cận phổ biến. 
- Đầu tiên là đệm các cạnh của đầu vào với các giá trị mới và tiến hành như bình thường.Zero padding giả định đầu vào bằng 0 ngoài phạm vi hợp lệ của nó. Các khả năng khác bao gồm xử lý đầu vào là hình tròn hoặc phản ánh nó ở ranh giới. 
- Cách tiếp cận thứ hai là loại bỏ các vị trí đầu ra mà kernel vượt quá phạm vi của các vị trí đầu vào. Những valid convolution này có lợi thế là không cung cấp thêm thông tin ở các cạnh của đầu vào. Tuy nhiên, chúng có nhược điểm là biểu diễn giảm kích thước


### Channel 
- Nếu chúng ta chỉ áp dụng một tích chập duy nhất, thông tin chắc chắn sẽ bị mất; 
- chúng tôi đang tính trung bình các đầu vào gần đó và chức năng kích hoạt ReLU cho kết quả nhỏ hơn không. 
- Do đó, người ta thường tính toán song song một số kết cấu. Mỗi tích chập tạo ra một tập hợp các biến ẩn mới, được gọi là feature map hoặc channel.


## Convolutional networks for 2D inputs
- Phần trước đã mô tả các mạng tích chập để xử lý dữ liệu 1D. Các mạng như vậy có thể được áp dụng cho chuỗi thời gian tài chính, âm thanh và văn bản. 
- Tuy nhiên, mạng tích chập thường được áp dụng cho dữ liệu hình ảnh 2D. Hạt nhân tích chập bây giờ là một đối tượng 2D. 

## Downsampling
- Giảm kích thước dữ liệu: Làm cho dữ liệu có kích thước dễ quản lý hơn.
- Giảm chiều dữ liệu: Giảm chiều của dữ liệu, giúp xử lý dữ liệu nhanh hơn (đặc biệt với ảnh).
- Giảm kích thước lưu trữ: Giảm không gian lưu trữ dữ liệu.
Ví dụ: Giảm kích thước một ảnh từ 1920x1080 pixel xuống 640x360 pixel.

### Các phương pháp Downsampling trong CNN
1.Max Pooling:
Nguyên lý: Lấy giá trị lớn nhất trong một vùng lân cận (kernel) để tạo ra một giá trị duy nhất cho vùng đó.
Ưu điểm: Giữ lại các đặc trưng nổi bật nhất, giảm nhiễu và tính toán.
Nhược điểm: Có thể mất một số thông tin chi tiết.

2. Average Pooling:
Nguyên lý: Tính trung bình các giá trị trong một vùng lân cận.
Ưu điểm: Giảm nhiễu hiệu quả hơn max pooling, đặc biệt trong các trường hợp nhiễu Gaussian.
Nhược điểm: Có thể làm mờ các đặc trưng.

3. Stride Convolution:
Nguyên lý: Tăng bước nhảy (stride) của kernel trong quá trình tích chập.
Ưu điểm: Kết hợp downsampling và trích xuất đặc trưng trong một lớp.
Nhược điểm: Có thể gây ra hiệu ứng răng cưa (aliasing) nếu không được xử lý cẩn thận.

4. Dilated Convolution:
Nguyên lý: Tăng khoảng cách giữa các phần tử của kernel mà không thay đổi kích thước kernel.
Ưu điểm: Tăng trường thu nhận mà không làm giảm kích thước biểu diễn, hữu ích cho việc phân đoạn ảnh.
Nhược điểm: Tính toán phức tạp hơn.

5. Global Average Pooling:
Nguyên lý: Tính trung bình các giá trị trên toàn bộ bản đồ đặc trưng.
Ưu điểm: Sử dụng phổ biến trong các lớp cuối cùng của mạng để tạo ra một vector đặc trưng cố định, trước khi đưa vào lớp fully-connected.

## Upsampling
- Ngược lại với downsampling: Tăng số lượng hàng và/hoặc cột (chiều) của dữ liệu.
- Tăng kích thước dữ liệu: Tạo ra dữ liệu có kích thước lớn hơn.
Ví dụ: Tăng kích thước một ảnh từ 640x360 pixel lên 1920x1080 pixel.

### Các phương pháp Upspamling trong CNN 
1. Tích Chập Chuyển Vị (Transposed Convolution)
Nguyên lý: Là một dạng tích chập đặc biệt, nơi các kernel trượt trên một output lớn hơn, tạo ra các vùng chồng lấp để tăng kích thước.
Ưu điểm: Khả năng học được các mẫu phức tạp và tạo ra các output có kích thước tùy ý.
Nhược điểm: Có thể gây ra hiệu ứng lưới (checkerboard artifacts) nếu không được thiết kế cẩn thận.

2. Bilinear Interpolation:
Nguyên lý: Tính toán giá trị của một điểm ảnh mới bằng cách nội suy tuyến tính từ các điểm ảnh lân cận trong bản đồ đặc trưng.
Ưu điểm: Đơn giản, hiệu quả tính toán.
Nhược điểm: Có thể làm mờ các chi tiết.

3. Nearest Neighbor:
Nguyên lý: Gán giá trị của điểm ảnh gần nhất trong bản đồ đặc trưng cho điểm ảnh mới.
Ưu điểm: Rất đơn giản và nhanh.
Nhược điểm: Gây ra hiệu ứng răng cưa và mất thông tin chi tiết.

4. Max Unpooling:
Nguyên lý: Lưu trữ vị trí của giá trị lớn nhất trong mỗi vùng pooling trong quá trình downsampling. Trong quá trình upsampling, giá trị lớn nhất sẽ được đặt lại vào vị trí đã lưu.
Ưu điểm: Giữ lại các đặc trưng nổi bật.
Nhược điểm: Phụ thuộc vào chất lượng của quá trình max pooling ban đầu.

5. Subpixel Convolution:
Nguyên lý: Tăng số lượng kênh của bản đồ đặc trưng trước khi sắp xếp lại các kênh thành một hình ảnh có kích thước lớn hơn.
Ưu điểm: Hiệu quả tính toán, có thể học được các mẫu phức tạp.


# CHAPTER 11 : RESIDUAL NETWORKS
là ResNet là 1 kiến trúc mạng thần kinh sâu được thiết kế để giải quyết vấn đề suy giảm gradient khi huấn luyện các mạng sâu.
Vấn đề gradient trở nên quá nhỏ khi truyền ngược qua nhiều lớp, khiến cho việc huấn luyện trở nên khó khăn.

- ResNet sử dụng Khối dư - Residual block để giải quyết vấn đề này



# CHAPTER 12 :  Transformers
## Định nghĩa
- Transformer là một kiến trúc mô hình học sâu được thiết kế đặc biệt để xử lý các chuỗi dữ liệu, đặc biệt là trong lĩnh vực xử lý ngôn ngữ tự nhiên (NLP). Khác với các mô hình tuần tự truyền thống như RNN (Recurrent Neural Networks) hay LSTM (Long Short-Term Memory), Transformer có khả năng xử lý toàn bộ chuỗi dữ liệu cùng một lúc, nhờ vào cơ chế self-attention.
slide '

## 1. Processing text data
221

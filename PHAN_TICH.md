PHÂN TÍCH – Kiểm tra mã vận đơn trùng
1. Phân tích Input/Output
Input
- codes: list (list[str]) chứa các mã vận đơn dạng chuỗi.
- Mã được chuẩn hóa bằng strip().upper(): bỏ khoảng trắng ở hai đầu và chuyển chữ thường thành chữ hoa.
- Không thay đổi list đầu vào và không thay đổi thứ tự/cách viết ban đầu của list.

Output
- has_duplicate_v1(codes) và has_duplicate_v2(codes) trả về True nếu có ít nhất hai mã trùng sau chuẩn hóa; ngược lại trả về False.
- print_check_message(codes):
  - List rỗng: Chưa có vận đơn để in.
  - Có mã trùng: Phát hiện mã vận đơn trùng, dừng in.
  - Không trùng: Không có mã trùng, in N vận đơn. với N là số phần tử.

Xử lý các bẫy
    1. Khác cách viết: chuẩn hóa trước khi so sánh nên " spx0002" và "SPX0002 " được xem là một mã.
    2. Trùng ở hai đầu: cả hai thuật toán đều xét toàn bộ cặp hoặc sắp xếp để đưa mã trùng về cạnh nhau.
    3. Không sửa list: chỉ tạo danh sách mới chứa mã đã chuẩn hóa.
    4. List rỗng và một phần tử: list rỗng được xử lý riêng; list một phần tử không thể có cặp trùng.
    5. 100.000 mã: giải pháp sắp xếp có độ phức tạp O(n log n), phù hợp hơn giải pháp O(n²).

2. Hai giải pháp
Giải pháp 1 – So sánh từng cặp (hai vòng lặp)
Ý tưởng: Chuẩn hóa toàn bộ mã, sau đó lấy từng mã so sánh với tất cả mã đứng sau nó. Nếu tìm thấy một cặp bằng nhau thì trả về True ngay; nếu duyệt hết mà không thấy thì trả về False.

Ví dụ: Với ["SPX0001", " spx0002", "SPX0003", "SPX0002 "], sau chuẩn hóa thành ["SPX0001", "SPX0002", "SPX0003", "SPX0002"]. Khi so sánh mã ở vị trí 1 với mã ở vị trí 3, phát hiện SPX0002 == SPX0002.

Mã giả:
Tạo danh sách mới gồm các mã đã chuẩn hóa
Cho i từ 0 đến n - 1:
    Cho j từ i + 1 đến n - 1:
        Nếu mã[i] bằng mã[j]:
            Trả về True
Trả về False


- Thời gian: O(n²) trong trường hợp xấu nhất.
- Bộ nhớ phụ: O(n) để lưu danh sách chuẩn hóa.
Giải pháp 2 – Sắp xếp rồi kiểm tra phần tử liền kề
Ý tưởng: Tạo danh sách mới chứa các mã đã chuẩn hóa và sắp xếp danh sách đó. Nếu có hai mã giống nhau, sau khi sắp xếp chúng chắc chắn nằm cạnh nhau; chỉ cần duyệt một lần để so sánh các cặp liền kề.

Ví dụ: Dữ liệu sau chuẩn hóa ["SPX0001", "SPX0002", "SPX0003", "SPX0002"] được sắp xếp thành ["SPX0001", "SPX0002", "SPX0002", "SPX0003"]. Hai phần tử SPX0002 cạnh nhau nên phát hiện trùng.

Mã giả:
Tạo danh sách mới gồm các mã đã chuẩn hóa
Sắp xếp danh sách mới
Cho i từ 0 đến n - 2:
    Nếu mã[i] bằng mã[i + 1]:
        Trả về True
Trả về False

- Thời gian: O(n log n) do sắp xếp; bước kiểm tra liền kề là O(n).
- Bộ nhớ phụ: O(n) để lưu danh sách chuẩn hóa; bộ nhớ phụ của thuật toán sắp xếp phụ thuộc cách cài đặt Python.
3. Đo thời gian bằng timeit
Đo với dữ liệu không trùng để tạo trường hợp xấu nhất: thuật toán phải xét hết danh sách mới kết luận False. Mỗi kích thước được đo bằng timeit; số liệu dưới đây là số đo tham khảo trong môi trường chạy của ChatGPT, không phải máy cá nhân của sinh viên.

Môi trường đo: Python 3.13.5; Linux-6.18.57-x86_64-with-glibc2.41; processor: không được hệ thống cung cấp
Số mã (n)	V1 – hai vòng lặp (giây)	V2 – sắp xếp (giây)
1.000	0,016443	0,000127
2.000	0,065084	0,000319
4.000	0,307035	0,000532


Ghi chú: V1 được chạy 1 lần cho mỗi kích thước vì số phép so sánh tăng nhanh; V2 được chạy 10 lần và lấy trung bình. Khi n tăng gấp đôi, V1 tăng thời gian gần bốn lần, phù hợp xu hướng O(n²). V2 tăng chậm hơn, phù hợp xu hướng O(n log n).

Nên chạy lại trên máy cá nhân để ghi đúng phiên bản Python và cấu hình máy của mình. Có thể dùng đoạn đo sau (đặt cuối một file riêng hoặc chạy sau khi đã có hai hàm):
import timeit
import platform
import sys

print("Python:", sys.version)
print("Máy:", platform.platform(), platform.processor())

for n in [1000, 2000, 4000]:
    codes = [f"SPX{i:06d}" for i in range(n)]
    t1 = timeit.timeit(lambda: has_duplicate_v1(codes), number=1)
    t2 = timeit.timeit(lambda: has_duplicate_v2(codes), number=10) / 10
    print(n, t1, t2)

4. Bảng so sánh
Tiêu chí	V1 – So sánh từng cặp	V2 – Sắp xếp và so sánh liền kề
Thời gian (Big-O)	O(n²)	O(n log n)
Bộ nhớ phụ (Big-O)	O(n)	O(n)
Kết quả đo	4.000 mã: khoảng 0,307035 giây	4.000 mã: khoảng 0,000532 giây
Dễ đọc, bảo trì	Rất dễ hiểu, ít bước	Dễ hiểu; cần biết sắp xếp làm các phần tử bằng nhau đứng cạnh nhau
Phù hợp bối cảnh	Không phù hợp lô 100.000 mã vì tăng rất nhanh	Phù hợp hơn với lô lớn và yêu cầu phản hồi trong 3 giây


5. Lựa chọn giải pháp
Chọn V2 – sắp xếp rồi so sánh phần tử liền kề cho print_check_message.

Lý do:
- Bối cảnh có thể có 100.000 vận đơn, nên cần ưu tiên thuật toán có thời gian O(n log n) thay vì O(n²).
- Kết quả đo tham khảo cho thấy V2 nhanh hơn rõ rệt ở n = 4.000.
- V2 chỉ thao tác trên danh sách mới đã chuẩn hóa nên không làm thay đổi list gốc.
- V2 không dùng set hoặc dict, đúng yêu cầu bài học.

6. Chạy tay trên bẫy 2
Dữ liệu ban đầu:
["SPX0009", "SPX0001", "SPX0002", "SPX0009"]
V1 – So sánh từng cặp
- Bước 1: So sánh phần tử 0 (SPX0009) với phần tử 1 (SPX0001) → khác nhau. (1)
- Bước 2: So sánh phần tử 0 (SPX0009) với phần tử 2 (SPX0002) → khác nhau. (2)
- Bước 3: So sánh phần tử 0 (SPX0009) với phần tử 3 (SPX0009) → bằng nhau, trả về True. (3)
Tổng: 3 lần so sánh hai mã.
V2 – Sắp xếp rồi so sánh liền kề

Sau chuẩn hóa và sắp xếp:
["SPX0001", "SPX0002", "SPX0009", "SPX0009"]
- Bước 1: So sánh SPX0001 với SPX0002 → khác nhau. (1)
- Bước 2: So sánh SPX0002 với SPX0009 → khác nhau. (2)
- Bước 3: So sánh SPX0009 với SPX0009 → bằng nhau, trả về True. (3)
Tổng: 3 lần so sánh hai mã ở bước kiểm tra liền kề. Lưu ý: thao tác sắp xếp cũng thực hiện các phép so sánh nội bộ; con số 3 ở đây chỉ đếm các phép so sánh bằng nhau/khác nhau trong vòng lặp kiểm tra liền kề.

7. Kết luận
Cả hai giải pháp đều cho kết quả đúng, chuẩn hóa mã trước khi so sánh và không sửa list đầu vào. V1 đơn giản, phù hợp để học cách duyệt cặp phần tử; V2 có hiệu năng tốt hơn trên dữ liệu lớn nên được chọn để kiểm tra trước khi in nhãn giao hàng.
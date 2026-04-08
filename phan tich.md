# B-i-t-p-tu-n-6-169185---20252
Bài toán yêu cầu quản lý danh sách file theo cấu trúc Danh sách liên kết đơn (Singly Linked List). Các đặc điểm chính cần lưu ý:
- Tiêu chí sắp xếp chính: Thời gian (tăng dần).
- Thao tác chèn: Phải tìm đúng vị trí để duy trì trật tự thời gian.
- Thao tác lọc (Backup): Đây là phần phức tạp nhất vì phải xóa các file dựa trên kích thước (size) trong khi cấu trúc đang được sắp xếp theo thời gian.

* Mô tả thuộc tính (Attributes):
- Thuộc tính của một File:
  + fileName: Tên file (String).
  + size: Kích thước file (đơn vị: MB hoặc GB).
  + timestamp: Thời gian tạo (kiểu số nguyên hoặc cấu trúc thời gian để dễ so sánh).
- Thuộc tính của Danh sách liên kết:
  + head: Con trỏ quản lý node đầu tiên.
  + totalSize: Biến lưu trữ tổng kích thước (tùy chọn để tối ưu hiệu suất).

* Mô tả các hàm cần thực thi:
createNode	Khởi tạo một node mới chứa thông tin file.
insertByTime	Chèn file vào danh sách sao cho danh sách luôn đúng thứ tự thời gian.
calculateTotalSize	Duyệt toàn bộ danh sách và cộng dồn kích thước các file.
removeSmallestFile	Tìm và xóa node có size nhỏ nhất trong danh sách.
backupToUSBLặp lại việc xóa file nhỏ nhất cho đến khi tổng kích thước <=32 GB.

* Phân tích giải thuật chi tiết:

1. Thuật toán chèn giữ nguyên thứ tự (Task 2)
Để chèn một file mới vào danh sách đã sắp xếp theo thời gian:

Nếu danh sách rỗng hoặc file mới có thời gian nhỏ hơn head, chèn vào đầu.

Nếu không, dùng một con trỏ current duyệt từ đầu, tìm vị trí sao cho current->next có thời gian lớn hơn file mới.

Thực hiện chèn vào giữa current và current->next.

2. Thuật toán sao lưu vào USB 32GB (Task 4)
Giả sử tổng kích thước hiện tại là S và giới hạn L=32 GB.

Bước 1: Tính S=∑size(i).
Bước 2: Nếu S≤L, kết thúc.
Bước 3: Nếu S>L, tìm node có thuộc tính size nhỏ nhất trong danh sách.
Bước 4: Xóa node đó khỏi danh sách, cập nhật S=S−size(min).
Bước 5: Quay lại Bước 2.

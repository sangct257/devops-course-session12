# Bài tập 5: Phân tích Log Truy Cập Nâng Cao (Nginx Access Log)

## 1. Câu lệnh Pipeline tìm Top 5 IP gây lỗi HTTP 404 nhiều nhất

```bash
grep ' 404 ' /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head -n 5

grep ' 404 ' /var/log/nginx/access.log: Lọc các dòng truy cập trả về mã trạng thái HTTP 404. Hai dấu cách bao quanh ' 404 ' giúp khớp chính xác cột mã trạng thái HTTP, tránh trùng lặp với kích thước byte phản hồi hoặc nội dung URL.

awk '{print $1}': Trích xuất cột đầu tiên ($1) trên mỗi dòng log đã lọc, tương ứng với địa chỉ IP nguồn của Client.

sort: Sắp xếp danh sách địa chỉ IP để gom các IP giống nhau nằm liền kề nhau, chuẩn bị đầu vào cho lệnh uniq.

uniq -c: Loại bỏ các IP trùng lặp liền kề và đếm số lần xuất hiện (-c) của từng địa chỉ IP.

sort -nr: Sắp xếp kết quả theo giá trị số (-n) theo chiều giảm dần (-r) để xếp hạng các IP có nhiều request lỗi 404 nhất lên trên cùng.

head -n 5: Giới hạn đầu ra chỉ lấy 5 dòng đầu tiên (Top 5 IP đáng ngờ nhất).
Giải thích cơ chế 127.0.0.1:8080:8080 ngăn chặn truy cập trái phép
Nguyên nhân UFW bị vô hiệu hóa mặc định: Khi khai báo "8080:8080", Docker tự hiểu là "0.0.0.0:8080:8080" — tức là lắng nghe trên tất cả các card mạng của VPS (bao gồm cả card mạng Public Internet eth0). Đồng thời, Docker tự động chèn luật chuyển tiếp vào chuỗi DOCKER của iptables (nằm trước chuỗi UFW nên gói tin từ Internet đi thẳng vào container mà không qua kiểm soát của UFW).

Tác dụng của việc gắn IP 127.0.0.1:

127.0.0.1:8080 (Loopback Interface): Docker chỉ mở cổng 8080 trên giao diện mạng ảo nội bộ (lo) của máy chủ VPS, không lắng nghe trên IP Public.

Chặn đứng bên ngoài: Mọi kết nối từ Internet gửi tới http://<VPS_PUBLIC_IP>:8080 sẽ bị từ chối ngay lập tức (Connection refused) vì không có dịch vụ nào lắng nghe trên card mạng công cộng ở cổng 8080.

Nginx vẫn proxy bình thường: Vì Nginx cài đặt trực tiếp trên cùng máy chủ VPS nên Nginx có thể gọi nội bộ vào proxy_pass [http://127.0.0.1:8080](http://127.0.0.1:8080); (hoặc http://localhost:8080;) để chuyển tiếp lưu lượng từ cổng chuẩn 80/443 vào container Spring Boot an toàn.
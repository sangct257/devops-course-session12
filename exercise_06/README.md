# Bài tập 6: Thiết kế Mô hình Mạng Bảo mật (VPS + Docker Networks)

## 1. Kiến trúc mạng đề xuất
- **Điểm tiếp nhận duy nhất (Entrypoint):** Chỉ container `gateway` (Nginx) được ánh xạ cổng `80:80` ra máy chủ VPS để tiếp nhận lưu lượng từ Internet.
- **Vùng mạng nội bộ (Private Network `app-network`):** Toàn bộ các container (`gateway`, `user-service`, `order-service`, `db`) nằm chung trong mạng ảo Bridge `app-network`. Các dịch vụ Backend và Database **không ánh xạ cổng (`ports`) ra ngoài Host**, đảm bảo cô lập tuyệt đối khỏi các truy cập trái phép từ bên ngoài.

```text
[Internet] ──(Port 80)──> [Nginx Gateway] ──(app-network)──┬──> [user-service] ──> [PostgreSQL DB]
                                                           └──> [order-service] ──┘
														   
Cơ chế Nginx gọi user-service qua Docker DNS
Docker Embedded DNS (127.0.0.11): Khi các container cùng kết nối vào một User-defined Bridge Network (app-network), Docker tự động đăng ký tên của mỗi service làm tên miền nội bộ trong mạng đó.

Định tuyến bằng tên dịch vụ: Thay vì dùng địa chỉ IP tĩnh dễ bị thay đổi khi container restart, Nginx sử dụng trực tiếp tên dịch vụ trong chỉ thị proxy_pass http://user-service:8080;. Docker DNS sẽ tự động phân giải user-service sang địa chỉ IP nội bộ tương ứng của container để giao tiếp an toàn mà không cần mở cổng ra máy host.														   
# Bài tập 2: Tối ưu Timeout cho Proxy (Khắc phục lỗi 504 Gateway Time-out)

## 1. Nguyên nhân lỗi
Mặc định Nginx thiết lập thời gian chờ phản hồi từ Upstream Backend (`proxy_read_timeout`) là **60 giây**. Khi API `/api/export/` của Spring Boot mất **90 giây** để xử lý xuất báo cáo, Nginx tự động ngắt kết nối ở giây thứ 60 và trả về lỗi `504 Gateway Time-out`.

## 2. Cấu hình Nginx sau khi cập nhật (`api.conf`)

```nginx
server {
    listen 80;
    server_name api.example.com;

    location /api/export/ {
        proxy_pass http://localhost:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Cấu hình thời gian chờ lên 120 giây
        proxy_connect_timeout 120s;
        proxy_send_timeout    120s;
        proxy_read_timeout    120s;
    }
}

proxy_read_timeout 120s: Thời gian tối đa Nginx chờ đọc dữ liệu phản hồi từ Spring Boot (giữa hai lần truyền dữ liệu liên tiếp). Đây là thông số chính giúp Nginx chờ đủ 90 giây để Backend xuất xong báo cáo.

proxy_send_timeout 120s: Thời gian tối đa Nginx chờ gửi dữ liệu request sang Backend (giữa hai lần ghi liên tiếp).

proxy_connect_timeout 120s: Thời gian tối đa Nginx chờ thiết lập kết nối ban đầu với máy chủ Upstream (localhost:8080).


# Bài tập 1: Xử lý sự cố sập Nginx

## 1. Phân tích nguyên nhân lỗi
- **Thông báo lỗi:** `nginx: [emerg] unexpected "proxy_set_header" in /etc/nginx/sites-enabled/app.conf:7`
- **Nguyên nhân:** Chỉ thị `proxy_pass http://localhost:8080` ở **dòng 6** bị thiếu dấu chấm phẩy (`;`) kết thúc câu lệnh. Khi Nginx đọc tiếp xuống dòng 7 gặp từ khóa `proxy_set_header`, trình phân tích cú pháp báo lỗi cú pháp ngay tại dòng 7.

## 2. Cấu hình `app.conf` sau khi sửa lỗi

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

Các lệnh kiểm tra và áp dụng cấu hình

Kiểm tra lỗi cú pháp tệp cấu hình:
sudo nginx -t
(Phải đảm bảo trả về syntax is ok và test is successful trước khi tải lại).

Tải lại cấu hình Nginx không gián đoạn:
sudo systemctl reload nginx

Kiểm tra trạng thái dịch vụ:
sudo systemctl status nginx
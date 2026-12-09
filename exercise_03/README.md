# Bài tập 3: Cấu hình HTTP Security Headers trên Nginx

## 1. File cấu hình Nginx hoàn chỉnh (`secure.conf`)

```nginx
server {
    listen 443 ssl;
    server_name secure.example.com;

    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    # Bổ sung các HTTP Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

X-Frame-Options: SAMEORIGIN: Chống tấn công Clickjacking, chỉ cho phép nhúng trang web vào <iframe> trên cùng tên miền gốc.

X-Content-Type-Options: nosniff: Chống MIME-sniffing và XSS, buộc trình duyệt tuân thủ đúng kiểu Content-Type máy chủ trả về, không tự ý thực thi file tĩnh như mã JavaScript.

Strict-Transport-Security: max-age=31536000; includeSubDomains (HSTS): Ép trình duyệt luôn sử dụng kết nối mã hóa HTTPS trong vòng 365 ngày (31536000 giây) cho cả tên miền chính và các tên miền con.

Tham số always: Đảm bảo Nginx luôn trả về các header bảo mật này trong mọi mã trạng thái HTTP (kể cả các trang lỗi 4xx, 5xx).

Kiểm tra cú pháp và tải lại cấu hình:
sudo nginx -t
sudo systemctl reload nginx

Kiểm chứng HTTP Response Headers trả về:
curl -I [https://secure.example.com](https://secure.example.com)
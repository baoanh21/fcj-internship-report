---
title: "Triển khai ứng dụng"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## Chuẩn bị Ubuntu

Kết nối bằng Session Manager, cài các gói hệ thống và tạo swap 2 GB trước khi build React trên instance 1 GB RAM:

```bash
sudo apt update
sudo apt install -y ca-certificates curl nginx git

sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

Cài Node.js 20 LTS từ NodeSource và kiểm tra `node --version` hiển thị v20. Lấy mã nguồn ProShop từ repository GitHub (`Phuc0705/ProShop-v2`); chạy lệnh cài đặt và build:

```bash
cd <proshop-repo>/frontend
npm ci
npm run build

cd ../backend
npm ci --omit=dev
```

Nếu cấu trúc package hoặc script của repository khác, dùng đúng package manager/script được khai báo trong mã nguồn. Chỉ cấu hình biến runtime trên instance. Với demo HTTP đặt `COOKIE_SECURE=false`; chỉ chuyển thành `true` sau khi cấu hình HTTPS. Không thêm AWS access-key variables; EC2 Role cấp thông tin xác thực AWS.

## Nginx và PM2

Cấu hình Nginx phục vụ React build, hỗ trợ client-side routes, proxy `/api/` tới Express ở cổng 5000 và cho phép dung lượng upload theo tài liệu:

```nginx
server {
    listen 80;
    server_name _;
    client_max_body_size 10M;
    root <path-to-frontend-build>;
    index index.html;

    location /api/ {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Thay build path và backend entry point theo cấu trúc repository ứng dụng. Kiểm tra rồi reload Nginx, sau đó chạy backend bằng PM2:

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo npm install --global pm2
pm2 start <backend-entry-point> --name proshop
pm2 startup
```

Chạy startup command mà PM2 in ra, sau đó lưu danh sách tiến trình:

```bash
pm2 save
pm2 status
```

## Minh chứng triển khai ứng dụng & đồng bộ 30/30 ảnh lên S3

{{< asset-image src="images/proshop/aws-s3-migrate.jpg" alt="Script đồng bộ toàn bộ ảnh sản phẩm lên Amazon S3 trên EC2" >}}

{{< asset-image src="images/proshop/aws-live-storefront.jpg" alt="Trang chủ ProShop Cloud chạy trực tuyến qua Public IP EC2" >}}

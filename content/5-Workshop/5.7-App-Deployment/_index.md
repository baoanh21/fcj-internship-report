---
title: "Deploy the application"
date: 2026-11-29
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## Prepare Ubuntu

Connect through Session Manager, then install system packages and create the 2 GB swap file before building React on the 1 GB instance:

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

Install Node.js 18 using an approved package source and verify `node --version` reports v18. Obtain the ProShop application source from its repository; the commands below are run in the corresponding application directories:

```bash
cd <proshop-repo>/frontend
npm ci
npm run build

cd ../backend
npm ci --omit=dev
```

Use the package manager and scripts defined by the application repository if they differ. Configure runtime variables on the instance only. For an HTTP-only demo set `COOKIE_SECURE=false`; set it to `true` only after HTTPS is configured. Do not add AWS access-key variables; the instance role supplies AWS credentials.

## Nginx and PM2

Configure Nginx to serve the React build, preserve client-side routes, proxy `/api/` to Express on port 5000, and allow the documented upload size:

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

Replace the build path and backend entry point with the paths used in the application repository. Validate and reload Nginx, then start the backend with PM2:

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo npm install --global pm2
pm2 start <backend-entry-point> --name proshop
pm2 startup
```

Run the startup command printed by PM2, then persist the process list:

```bash
pm2 save
pm2 status
```


## Live Deployment & 30/30 S3 Image Migration Evidence

{{< asset-image src="images/proshop/aws-s3-migrate.jpg" alt="Migrating all 30 product images to Amazon S3 from EC2" >}}

{{< asset-image src="images/proshop/aws-live-storefront.jpg" alt="ProShop Cloud live storefront served via EC2 Public IP" >}}

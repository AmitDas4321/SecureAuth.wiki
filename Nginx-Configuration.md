# 🌐 Nginx Configuration

This guide explains how to configure Nginx for SecureAuth.

Nginx is used as a reverse proxy to securely route traffic to the SecureAuth backend server.

---

# 🚀 Why Use Nginx?

Benefits of using Nginx:

* Reverse proxy support
* HTTPS/SSL termination
* Better performance
* Security improvements
* Load balancing support

---

# 📋 Requirements

Before starting:

* Ubuntu/Linux server
* Nginx installed
* SecureAuth running on port `3000`

---

# 📦 Install Nginx

Ubuntu installation:

```bash id="v7m2x4"
sudo apt update

sudo apt install nginx -y
```

---

# ▶️ Verify Nginx Status

```bash id="q4v8m1"
sudo systemctl status nginx
```

---

# ⚙️ Basic Reverse Proxy Configuration

Create a new Nginx configuration file.

Example:

```bash id="k9m3x7"
sudo nano /etc/nginx/sites-available/secureauth
```

---

# 🌍 Basic Nginx Configuration

```nginx id="u2v7m5"
server {

    listen 80;

    server_name yourdomain.com;

    location / {

        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_http_version 1.1;
    }
}
```

---

# 🔗 Enable Configuration

```bash id="r6m1v9"
sudo ln -s /etc/nginx/sites-available/secureauth /etc/nginx/sites-enabled/
```

---

# 🔍 Test Nginx Configuration

```bash id="x3v8k2"
sudo nginx -t
```

---

# 🔄 Restart Nginx

```bash id="m7q2x5"
sudo systemctl restart nginx
```

---

# 🔒 Enable HTTPS (Recommended)

HTTPS is strongly recommended for production deployments.

---

# 📦 Install Certbot

```bash id="p1v9m4"
sudo apt install certbot python3-certbot-nginx -y
```

---

# 🔐 Generate SSL Certificate

```bash id="u5m2x8"
sudo certbot --nginx -d yourdomain.com
```

---

# 🌍 HTTPS Configuration Example

```nginx id="t8v4k1"
server {

    listen 443 ssl;

    server_name yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;

    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    location / {

        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_http_version 1.1;
    }
}
```

---

# ⚡ WebSocket Support

If WebSocket support is needed:

```nginx id="n4x7m3"
location / {

    proxy_pass http://127.0.0.1:3000;

    proxy_http_version 1.1;

    proxy_set_header Upgrade $http_upgrade;

    proxy_set_header Connection "upgrade";

    proxy_set_header Host $host;
}
```

---

# 📁 Recommended Nginx Structure

```txt id="w9m1q6"
/etc/nginx/
├── nginx.conf
├── sites-available/
│   └── secureauth
└── sites-enabled/
    └── secureauth
```

---

# 🔥 Firewall Configuration

Allow required ports.

```bash id="f3v8m2"
sudo ufw allow 80

sudo ufw allow 443
```

---

# 🛡️ Security Recommendations

For production deployments:

* Enable HTTPS
* Disable unused ports
* Use strong SSL settings
* Restrict server access

---

# 📊 Recommended Production Flow

```txt id="q7m2x9"
Client
  ↓
Nginx Reverse Proxy
  ↓
SecureAuth Backend
  ↓
Authentication Validation
```

---

# ⚠️ Common Issues

---

## 502 Bad Gateway

Cause:

* Backend server not running

Check backend:

```bash id="m5v1x8"
curl http://127.0.0.1:3000
```

---

## Nginx Configuration Error

Test config:

```bash id="k2m9q4"
sudo nginx -t
```

---

## SSL Certificate Issues

Renew certificates:

```bash id="u8v3m1"
sudo certbot renew
```

---

## Permission Issues

Restart Nginx:

```bash id="r4m7x5"
sudo systemctl restart nginx
```

---

# 🔍 Verify Deployment

Test application:

```bash id="x1v8k6"
curl http://yourdomain.com
```

---

# 📱 PWA Recommendation

For proper PWA support:

* Use HTTPS only
* Ensure service workers load correctly

---

# ✅ Next Steps

Continue with:

* [[Deployment Guide]]
* [[Docker Setup]]
* [[Security Architecture]]
* [[Troubleshooting]]

---

<p align="center">
  <b>Secure • Fast • Modern ⚡</b>
</p>

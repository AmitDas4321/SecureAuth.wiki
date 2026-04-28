# ⚡ PM2 Setup

This guide explains how to run SecureAuth using PM2.

PM2 is a production process manager for Node.js applications that helps keep SecureAuth running continuously.

---

# 🚀 Why Use PM2?

Benefits of PM2:

* Automatic restarts
* Crash recovery
* Process monitoring
* Background execution
* Startup on server reboot

---

# 📋 Requirements

Before starting:

* Node.js installed
* npm installed
* SecureAuth project configured

---

# 📦 Install PM2

Install PM2 globally.

```bash id="m7v2x4"
npm install -g pm2
```

---

# 🔍 Verify Installation

```bash id="q4m8k1"
pm2 -v
```

---

# 📂 Navigate to Project

```bash id="u9v3m5"
cd SecureAuth
```

---

# 🔐 Configure Environment Variables

Ensure `.env` is properly configured.

Example:

```env id="k2m7x8"
# ===============================================
# SecureAuth - ENVIRONMENT CONFIGURATION
# ===============================================

APP_NAME="SecureAuth"
APP_URL="https://example.com"

# TEXTSNAP CONFIG
TEXTSNAP_INSTANCE_ID="YOUR_INSTANCE_ID"
TEXTSNAP_ACCESS_TOKEN="YOUR_ACCESS_TOKEN"

# FIREBASE CONFIG
FIREBASE_DATABASE_URL="YOUR_FIREBASE_DATABASE_URL"
FIREBASE_DATABASE_SECRET="YOUR_FIREBASE_DATABASE_SECRET"

# SECURITY CONFIG
JWT_SECRET="YOUR_SECRET_KEY"
ENCRYPTION_KEY="YOUR_ENCRYPTION_KEY"
```

---

# 🏗 Build Project

Before starting production server:

```bash id="r6m1v4"
npm run build
```

---

# ▶️ Start Application with PM2

Run SecureAuth using PM2.

```bash id="x3v8k2"
pm2 start npm --name secureauth -- start
```

---

# 📊 View Running Processes

```bash id="p8m4x7"
pm2 list
```

---

# 📜 View Logs

View application logs.

```bash id="w1v9m3"
pm2 logs secureauth
```

---

# 🔄 Restart Application

```bash id="f5m2x8"
pm2 restart secureauth
```

---

# ⏹ Stop Application

```bash id="n7v3k1"
pm2 stop secureauth
```

---

# ❌ Delete Application

```bash id="q2m8x5"
pm2 delete secureauth
```

---

# 💾 Save PM2 Processes

Save active processes.

```bash id="u6v1m9"
pm2 save
```

---

# 🔁 Enable Auto Startup

Enable PM2 startup on server reboot.

```bash id="k4m7x2"
pm2 startup
```

Run the command PM2 provides after execution.

---

# 📊 Monitor Application

Open PM2 monitoring dashboard.

```bash id="t9v2m4"
pm2 monit
```

---

# 📁 PM2 Ecosystem Configuration (Optional)

Create ecosystem config file.

Example:

```javascript id="m3x8q1"
module.exports = {

  apps: [

    {

      name: "secureauth",

      script: "npm",

      args: "start",

      cwd: "/path/to/SecureAuth",

      env: {

        NODE_ENV: "production"

      }

    }

  ]

}
```

---

# ▶️ Start Using Ecosystem File

```bash id="r8m1v5"
pm2 start ecosystem.config.cjs
```

---

# 🔄 Reload Without Downtime

```bash id="x5v7k2"
pm2 reload secureauth
```

---

# 📦 Recommended Production Setup

Recommended architecture:

```txt id="v1m8q4"
Client
  ↓
Nginx Reverse Proxy
  ↓
PM2 Managed SecureAuth Process
  ↓
Authentication & API Handling
```

---

# 🔒 Security Recommendations

For production:

* Use HTTPS
* Restrict server access
* Use strong environment secrets
* Monitor logs regularly

---

# ⚠️ Common Issues

---

## App Not Starting

Check logs:

```bash id="u4m2x9"
pm2 logs secureauth
```

---

## Port Already In Use

Check port usage:

```bash id="k7v1m3"
lsof -i :3000
```

---

## App Crashing Repeatedly

Restart app:

```bash id="p5m9x6"
pm2 restart secureauth
```

---

## PM2 Not Found

Reinstall globally:

```bash id="w2v8m1"
npm install -g pm2
```

---

# 🔍 Verify Application

Test locally:

```bash id="n6m3x7"
curl http://127.0.0.1:3000
```

---

# 📱 Recommended with Nginx

PM2 should be combined with Nginx for:

* Reverse proxy support
* HTTPS handling
* Better security

---

# ✅ Next Steps

Continue with:

* [[Nginx Configuration]]
* [[Deployment Guide]]
* [[Security Architecture]]
* [[Troubleshooting]]

---

<p align="center">
  <b>Secure • Fast • Modern ⚡</b>
</p>

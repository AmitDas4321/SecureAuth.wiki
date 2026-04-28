# 🛠️ Troubleshooting

This page helps resolve common issues that may occur while running or deploying SecureAuth.

---

# 🚀 General Troubleshooting Steps

Before debugging:

* Check server logs
* Verify environment variables
* Confirm dependencies are installed
* Restart services if needed

---

# 🔌 Application Not Starting

---

## Problem

Application fails to start.

Example error:

```txt id="m7x2q4"
Application crashed
```

---

## Solution

Install dependencies again:

```bash id="v4m8k1"
npm install
```

Start application:

```bash id="p9v3m6"
npm run dev
```

---

# ⚠️ Port Already In Use

---

## Problem

Example error:

```txt id="r1v7k2"
EADDRINUSE
```

---

## Solution

Check port usage:

```bash id="u5m2x9"
lsof -i :3000
```

Kill process:

```bash id="k8v1m4"
kill -9 PID
```

---

# 🌐 Vite Host Blocked

---

## Problem

Example error:

```txt id="q3m8x5"
Blocked request. This host is not allowed.
```

---

## Solution

Update `vite.config.ts`

```ts id="n7v2k1"
server: {
  allowedHosts: ['yourdomain.com']
}
```

Restart application afterward.

---

# 🔐 Environment Variables Missing

---

## Problem

Example error:

```txt id="x6m1q8"
Missing required environment variable
```

---

## Solution

Verify `.env` exists.

Example:

```bash id="f4v9m2"
cat .env
```

Restart server after changes.

---

# 📲 OTP Not Sending

---

## Possible Causes

* Invalid TextSnap credentials
* Internet issues
* API limits reached

---

## Solution

Verify credentials:

```env id="w2m7x4"
TEXTSNAP_INSTANCE_ID="YOUR_INSTANCE_ID"

TEXTSNAP_ACCESS_TOKEN="YOUR_ACCESS_TOKEN"
```

---

# ☁️ Firebase Connection Issues

---

## Problem

Database connection failing.

---

## Solution

Verify Firebase configuration.

Example:

```env id="t8v3m1"
FIREBASE_DATABASE_URL="YOUR_DATABASE_URL"

FIREBASE_DATABASE_SECRET="YOUR_SECRET"
```

---

# 🔒 Session Expired

---

## Problem

Example response:

```json id="p5m8x6"
{
  "error": "Session expired"
}
```

---

## Solution

Login again.

---

# 🔑 Invalid JWT Token

---

## Problem

Example response:

```json id="k1v9m4"
{
  "error": "Unauthorized"
}
```

---

## Solution

* Clear cookies
* Re-login
* Verify JWT_SECRET

---

# 📦 Build Failure

---

## Problem

Build process fails.

---

## Solution

Clear dependencies:

```bash id="u7m2x5"
rm -rf node_modules package-lock.json
```

Reinstall:

```bash id="q4v8m1"
npm install
```

Build again:

```bash id="m9x3k7"
npm run build
```

---

# 🐳 Docker Issues

---

## Container Crashing

Check logs:

```bash id="r6v1m2"
docker logs secureauth-app
```

---

## Port Conflict

Check running services:

```bash id="x8m4q5"
docker ps
```

---

# ⚡ PM2 Issues

---

## PM2 App Not Starting

Check logs:

```bash id="f2v7m9"
pm2 logs secureauth
```

---

## Restart PM2 Process

```bash id="n5m1x8"
pm2 restart secureauth
```

---

# 🌐 Nginx Issues

---

## 502 Bad Gateway

Backend may not be running.

Test backend:

```bash id="u3v9k1"
curl http://127.0.0.1:3000
```

---

## Nginx Config Error

Check config:

```bash id="p8m2x6"
sudo nginx -t
```

---

## Restart Nginx

```bash id="w1v7m4"
sudo systemctl restart nginx
```

---

# 🔒 HTTPS Issues

---

## SSL Certificate Failure

Renew certificates:

```bash id="k6m3x9"
sudo certbot renew
```

---

# 📱 PWA Issues

---

## PWA Not Updating

Solution:

* Clear browser cache
* Unregister service workers
* Reload application

---

## Install Prompt Not Showing

Ensure:

* HTTPS enabled
* Manifest configured correctly
* Icons accessible

---

# 🧠 Debugging Commands

Useful commands:

---

## Check Running Ports

```bash id="r9v4m2"
ss -tulnp
```

---

## Check PM2 Processes

```bash id="x2m7k5"
pm2 list
```

---

## Check Docker Containers

```bash id="f8v1m3"
docker ps
```

---

## Check Logs

```bash id="u4m9x7"
pm2 logs
```

---

# 🛡️ Security Recommendations

If issues involve authentication:

* Rotate secrets
* Revoke active sessions
* Check suspicious activity

---

# 🔍 Recommended Troubleshooting Workflow

```txt id="m3v8q1"
Check Logs
    ↓
Verify Environment Variables
    ↓
Test Backend
    ↓
Check Reverse Proxy
    ↓
Restart Services
```

---

# 📬 Need More Help?

If issues continue:

* Check logs carefully
* Verify deployment configuration
* Confirm environment variables
* Test services individually

---

# ✅ Related Pages

Continue with:

* [[Deployment Guide]]
* [[Nginx Configuration]]
* [[Docker Setup]]
* [[PM2 Setup]]

---

<p align="center">
  <b>Secure • Fast • Modern ⚡</b>
</p>

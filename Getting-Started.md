# 🚀 Getting Started

Welcome to the SecureAuth setup guide.

This guide will help you install and run SecureAuth locally for development.

---

# 📋 Requirements

Before starting, make sure you have:

* Node.js 18+
* npm
* Firebase Realtime Database
* TextSnap API credentials

---

# 📦 Clone Repository

```bash id="h6o2x1"
git clone https://github.com/AmitDas4321/SecureAuth.git

cd SecureAuth
```

---

# 📥 Install Dependencies

```bash id="4yq0x9"
npm install
```

---

# ⚙️ Configure Environment Variables

Create a `.env` file in the project root.

Example:

```env id="g2m8v7"
# ===============================================
# SecureAuth Environment Configuration
# ===============================================

APP_NAME="SecureAuth"

APP_URL="http://localhost:3000"

# TEXTSNAP CONFIGURATION

TEXTSNAP_INSTANCE_ID="YOUR_INSTANCE_ID"

TEXTSNAP_ACCESS_TOKEN="YOUR_ACCESS_TOKEN"

# FIREBASE CONFIGURATION

FIREBASE_DATABASE_URL="YOUR_FIREBASE_DATABASE_URL"

FIREBASE_DATABASE_SECRET="YOUR_FIREBASE_DATABASE_SECRET"

# SECURITY CONFIGURATION

JWT_SECRET="YOUR_SUPER_SECRET_KEY"

ENCRYPTION_KEY="YOUR_ENCRYPTION_KEY"
```

---

# ▶️ Start Development Server

Run:

```bash id="q9v1c5"
npm run dev
```

Open:

```txt id="u4m8k2"
http://localhost:3000
```

---

# 🔐 Authentication Flow

SecureAuth authentication process:

1. User enters phone number
2. OTP generated securely
3. OTP sent via WhatsApp
4. User verifies OTP
5. JWT session created securely
6. Session stored securely
7. User accesses protected dashboard

---

# 📱 Features Available After Login

* Authenticator account management
* Multi-device sessions
* Encrypted cloud sync
* Backup & restore system
* App lock protection
* Session monitoring

---

# 🛠 Development Commands

## Start Development Mode

```bash id="a7t3r8"
npm run dev
```

---

## Build Project

```bash id="d5k1m9"
npm run build
```

---

## Start Production Server

```bash id="n8x4w2"
npm start
```

---

# 📂 Recommended Project Structure

```txt id="z3v7p1"
SecureAuth
├── src/
├── public/
├── server.ts
├── package.json
├── vite.config.ts
├── .env
└── README.md
```

---

# ⚠️ Common Issues

## Port Already In Use

```bash id="w2m6y4"
lsof -i :3000
```

Kill process:

```bash id="k8r5p3"
kill -9 PID
```

---

## Vite Host Blocked

Add allowed hosts inside `vite.config.ts`

```ts id="f1t9q6"
server: {
  allowedHosts: ['yourdomain.com']
}
```

---

# ✅ Next Steps

Continue with:

* [[Installation]]
* [[Environment Variables]]
* [[Authentication Flow]]
* [[Deployment Guide]]

---

<p align="center">
  <b>Secure • Fast • Modern ⚡</b>
</p>

# 📡 API Documentation

This page documents all major API endpoints available in SecureAuth.

The API is responsible for authentication, session management, authenticator account handling, backups, and security operations.

---

# 🌐 Base URL

Example:

```txt id="x4m8q2"
http://localhost:3000
```

Production example:

```txt id="n7v1k5"
https://yourdomain.com
```

---

# 🔐 Authentication APIs

Authentication endpoints handle OTP verification, login sessions, and account access.

---

## Send OTP

Send OTP to user phone number.

### Endpoint

```http id="p2x7m4"
POST /api/auth/send-otp
```

### Request Body

```json id="r9v3k1"
{
  "phone": "+1234567890"
}
```

### Success Response

```json id="u5m8q7"
{
  "success": true,
  "message": "OTP sent successfully"
}
```

---

## Verify OTP

Verify user OTP and create session.

### Endpoint

```http id="w1x6k9"
POST /api/auth/verify-otp
```

### Request Body

```json id="t4m2v8"
{
  "phone": "+1234567890",
  "otp": "123456"
}
```

### Success Response

```json id="f8q1m3"
{
  "success": true,
  "message": "Authentication successful"
}
```

---

## Get Current User

Returns authenticated user information.

### Endpoint

```http id="y6k2v4"
GET /api/auth/me
```

---

## Logout User

Destroy active session.

### Endpoint

```http id="m3x8q1"
POST /api/auth/logout
```

---

# 📱 Session Management APIs

Manage active sessions and connected devices.

---

## Get Active Sessions

### Endpoint

```http id="q8v5m2"
GET /api/auth/sessions
```

---

## Revoke Specific Session

### Endpoint

```http id="z1m7x4"
DELETE /api/auth/sessions/:sessionId
```

---

## Revoke Other Sessions

### Endpoint

```http id="k5v2q9"
DELETE /api/auth/sessions/others
```

---

# 🔒 App Lock APIs

Secure local app access with PIN protection.

---

## Setup App Lock

### Endpoint

```http id="u7m4x8"
POST /api/auth/app-lock/setup
```

---

## Verify PIN

### Endpoint

```http id="r3v9k1"
POST /api/auth/app-lock/verify
```

---

## Toggle App Lock

### Endpoint

```http id="n6x2m5"
POST /api/auth/app-lock/toggle
```

---

## Update App Lock Settings

### Endpoint

```http id="w8q1v7"
POST /api/auth/app-lock/settings
```

---

# 🔑 Authenticator Account APIs

Manage encrypted authenticator accounts.

---

## Get Accounts

### Endpoint

```http id="t2m7x9"
GET /api/accounts
```

---

## Add Account

### Endpoint

```http id="f4v8k2"
POST /api/accounts
```

### Example Request

```json id="p9x3m6"
{
  "name": "GitHub",
  "secret": "SECRET_KEY"
}
```

---

## Update Account

### Endpoint

```http id="x5m1q8"
PUT /api/accounts/:id
```

---

## Rename Account

### Endpoint

```http id="v2k7m4"
PATCH /api/accounts/:id/rename
```

---

## Delete Account

### Endpoint

```http id="y8v3q1"
DELETE /api/accounts/:id
```

---

# 📦 Backup APIs

Manage encrypted backups.

---

## Export Backup

### Endpoint

```http id="m7x1k5"
POST /api/backup/export
```

---

## Import Backup

### Endpoint

```http id="q4v9m2"
POST /api/backup/import
```

---

# 🔐 Authentication Requirements

Protected endpoints require authentication.

Authentication uses:

* JWT validation
* Secure cookies
* Session verification

---

# 🚨 Error Responses

---

## Unauthorized

```json id="k1m8v3"
{
  "error": "Unauthorized"
}
```

---

## Invalid OTP

```json id="u9x2q5"
{
  "error": "Invalid OTP"
}
```

---

## Session Expired

```json id="r6v4m1"
{
  "error": "Session expired"
}
```

---

## Too Many Requests

```json id="w3m7k9"
{
  "error": "Too many requests"
}
```

---

# 🛡️ Security Features

API protection includes:

* Rate limiting
* JWT validation
* Secure cookie authentication
* Request validation
* Session verification

---

# ⚠️ Best Practices

When using the API:

* Always use HTTPS
* Validate inputs
* Protect authentication tokens
* Avoid exposing secrets

---

# 🔍 API Architecture Overview

```txt id="z7m2x4"
Client
  ↓
API Request
  ↓
Authentication Validation
  ↓
Session Verification
  ↓
Protected Route Access
  ↓
Secure Response
```

---

# ✅ Next Steps

Continue with:

* [[Security Architecture]]
* [[Session Management]]
* [[Deployment Guide]]
* [[Troubleshooting]]

---

<p align="center">
  <b>Secure • Fast • Modern ⚡</b>
</p>

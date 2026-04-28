# 📁 Project Structure

This page explains the folder structure and architecture used in SecureAuth.

Understanding the project structure helps developers navigate the codebase more efficiently.

---

# 🏗️ Project Overview

SecureAuth is built using:

* React + TypeScript frontend
* Express.js backend
* Vite build system
* Firebase integration
* Secure authentication architecture

---

# 📂 Root Structure

```txt id="q4m8x1"
SecureAuth
├── public/
├── src/
├── server.ts
├── package.json
├── vite.config.ts
├── tsconfig.json
├── .env
├── README.md
└── metadata.json
```

---

# 📁 public/

Contains static assets used by the application.

Example:

```txt id="k7v2m5"
public/
├── banner.jpg
├── preview.gif
├── favicon.ico
├── apple-touch-icon.png
└── icons/
```

---

## Purpose

Used for:

* Images
* Icons
* PWA assets
* Static resources

---

# 📁 src/

Main frontend application source code.

Example structure:

```txt id="p3x9m1"
src/
├── components/
├── pages/
├── hooks/
├── services/
├── utils/
├── types/
├── contexts/
└── main.tsx
```

---

# 📁 components/

Reusable UI components.

Examples:

```txt id="u6m2q8"
components/
├── Button.tsx
├── Modal.tsx
├── Navbar.tsx
└── SessionCard.tsx
```

---

## Purpose

Used for reusable UI logic and layouts.

---

# 📁 pages/

Application pages and route-level views.

Examples:

```txt id="r1v7k4"
pages/
├── Login.tsx
├── Dashboard.tsx
├── Settings.tsx
└── Sessions.tsx
```

---

# 📁 hooks/

Custom React hooks.

Examples:

```txt id="x5m8q2"
hooks/
├── useAuth.ts
├── useTheme.ts
└── useSession.ts
```

---

# 📁 services/

Handles API communication and external integrations.

Examples:

```txt id="m9v3k7"
services/
├── auth.ts
├── api.ts
├── firebase.ts
└── textsnap.ts
```

---

# 📁 utils/

Utility/helper functions.

Examples:

```txt id="t2x6m4"
utils/
├── encryption.ts
├── validation.ts
└── formatters.ts
```

---

# 📁 contexts/

Global application state management.

Examples:

```txt id="f8v1q5"
contexts/
├── AuthContext.tsx
├── ThemeContext.tsx
└── SessionContext.tsx
```

---

# 📁 types/

TypeScript type definitions.

Examples:

```txt id="y4m9x3"
types/
├── auth.ts
├── session.ts
└── account.ts
```

---

# 🖥️ server.ts

Main backend server entry point.

Responsibilities:

* API routes
* Authentication handling
* Session validation
* OTP verification
* Database communication

---

# ⚙️ vite.config.ts

Vite configuration file.

Used for:

* Build configuration
* PWA setup
* Allowed hosts
* Development server settings

---

# 📦 package.json

Project metadata and dependency configuration.

Contains:

* Scripts
* Dependencies
* Build commands

---

# 🔐 .env

Environment variables and secrets.

Contains:

* JWT secrets
* Encryption keys
* Firebase credentials
* API tokens

⚠️ Never commit this file publicly.

---

# 🧠 Architecture Flow

```txt id="w7m2k8"
Frontend (React)
        ↓
API Requests
        ↓
Express Backend
        ↓
Authentication Validation
        ↓
Firebase Storage
        ↓
Encrypted Data Handling
```

---

# 🔒 Security Related Files

Important security-related areas:

```txt id="n3v8q1"
utils/encryption.ts
services/auth.ts
server.ts
.env
```

---

# 📱 PWA Related Files

PWA support files:

```txt id="q9m4x6"
public/icons/
vite.config.ts
manifest configuration
service worker files
```

---

# 🚀 Deployment Related Files

Deployment-related files:

```txt id="v2k7m9"
package.json
server.ts
vite.config.ts
Dockerfile
ecosystem.config.cjs
```

---

# 🛠 Recommended Development Practices

* Keep components reusable
* Separate API logic into services
* Store utilities in utils/
* Use TypeScript types consistently
* Keep secrets inside `.env`

---

# ⚠️ Important Notes

## Never Commit Secrets

Avoid committing:

* `.env`
* API keys
* Firebase secrets
* JWT secrets

---

## Keep Components Modular

Avoid large monolithic components.

---

# ✅ Next Steps

Continue with:

* [[Tech Stack]]
* [[API Documentation]]
* [[Deployment Guide]]
* [[Security Architecture]]

---

<p align="center">
  <b>Secure • Fast • Modern ⚡</b>
</p>

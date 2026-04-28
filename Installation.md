<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Installation</h1><p>This guide explains how to properly install and configure SecureAuth for development or production environments.</p><hr><h1>📋 System Requirements</h1><p>Before installing SecureAuth, ensure your system meets the following requirements.</p>
Requirement | Recommended
-- | --
Node.js | v18+
npm | Latest
RAM | 2 GB Recommended
OS | Ubuntu / Linux Recommended

<hr><h1>📦 Clone the Repository</h1><pre><code class="language-bash">git clone https://github.com/AmitDas4321/SecureAuth.git

cd SecureAuth
</code></pre><hr><h1>📥 Install Dependencies</h1><p>Install all required packages.</p><pre><code class="language-bash">npm install
</code></pre><hr><h1>🔐 Configure Environment Variables</h1><p>Create a <code inline="">.env</code> file in the project root directory.</p><p>Example configuration:</p><pre><code class="language-env"># ===============================================
# SecureAuth Environment Configuration
# ===============================================

APP_NAME="SecureAuth"

APP_URL="http://localhost:3000"

# ===============================================
# TEXTSNAP CONFIGURATION
# ===============================================

TEXTSNAP_INSTANCE_ID="YOUR_INSTANCE_ID"

TEXTSNAP_ACCESS_TOKEN="YOUR_ACCESS_TOKEN"

# ===============================================
# FIREBASE CONFIGURATION
# ===============================================

FIREBASE_DATABASE_URL="YOUR_FIREBASE_DATABASE_URL"

FIREBASE_DATABASE_SECRET="YOUR_FIREBASE_DATABASE_SECRET"

# ===============================================
# SECURITY CONFIGURATION
# ===============================================

JWT_SECRET="YOUR_SUPER_SECRET_KEY"

ENCRYPTION_KEY="YOUR_ENCRYPTION_KEY"
</code></pre><hr><h1>▶️ Start Development Server</h1><p>Run the application in development mode.</p><pre><code class="language-bash">npm run dev
</code></pre><p>Application will be available at:</p><pre><code class="language-txt">http://localhost:3000
</code></pre><hr><h1>🏗 Build for Production</h1><p>Generate production build files.</p><pre><code class="language-bash">npm run build
</code></pre><hr><h1>🚀 Start Production Server</h1><p>Run SecureAuth in production mode.</p><pre><code class="language-bash">npm start
</code></pre><hr><h1>📁 Recommended Directory Structure</h1><pre><code class="language-txt">SecureAuth
├── public/
├── src/
├── server.ts
├── package.json
├── vite.config.ts
├── tsconfig.json
├── .env
└── README.md
</code></pre><hr><h1>⚡ PM2 Setup (Recommended)</h1><p>Install PM2 globally:</p><pre><code class="language-bash">npm install -g pm2
</code></pre><p>Start application:</p><pre><code class="language-bash">pm2 start npm --name secureauth -- start
</code></pre><p>Save PM2 process:</p><pre><code class="language-bash">pm2 save
</code></pre><p>Enable startup:</p><pre><code class="language-bash">pm2 startup
</code></pre><hr><h1>🌍 Nginx Reverse Proxy Setup</h1><p>Example Nginx configuration:</p><pre><code class="language-nginx">server {
    listen 80;

    server_name yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_http_version 1.1;
    }
}
</code></pre><hr><h1>🐳 Docker Installation</h1><p>Build Docker image:</p><pre><code class="language-bash">docker build -t secureauth .
</code></pre><p>Run container:</p><pre><code class="language-bash">docker run -d -p 3000:3000 \
--env-file .env \
--name secureauth-app \
secureauth
</code></pre><hr><h1>🔒 Production Recommendations</h1><p>For production deployments:</p><ul><li><p>Use HTTPS</p></li><li><p>Enable firewall protection</p></li><li><p>Use strong JWT secrets</p></li><li><p>Rotate credentials regularly</p></li><li><p>Restrict server access</p></li><li><p>Monitor logs continuously</p></li></ul><hr><h1>⚠️ Common Installation Issues</h1><h2>Port Already In Use</h2><p>Check port usage:</p><pre><code class="language-bash">lsof -i :3000
</code></pre><p>Kill process:</p><pre><code class="language-bash">kill -9 PID
</code></pre><hr><h2>Vite Host Blocked</h2><p>Update <code inline="">vite.config.ts</code></p><pre><code class="language-ts">server: {
  allowedHosts: ['yourdomain.com']
}
</code></pre><hr><h2>Missing Dependencies</h2><p>Reinstall dependencies:</p><pre><code class="language-bash">rm -rf node_modules package-lock.json

npm install
</code></pre><hr><h1>✅ Next Steps</h1><p>Continue with:</p><ul><li><p>[[Environment Variables]]</p></li><li><p>[[Authentication Flow]]</p></li><li><p>[[Deployment Guide]]</p></li><li><p>[[Security Architecture]]</p></li></ul><hr></body></html><!--EndFragment-->
</body>
</html>
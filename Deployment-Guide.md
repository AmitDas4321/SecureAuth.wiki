<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌍 Deployment Guide</h1><p>This guide explains how to deploy SecureAuth in production environments.</p><p>SecureAuth supports deployment on VPS servers, Docker environments, and cloud platforms.</p><hr><h1>🚀 Recommended Production Stack</h1><p>Recommended setup for production:</p>
Component | Recommended
-- | --
OS | Ubuntu 22.04+
Reverse Proxy | Nginx
Process Manager | PM2
SSL | Let's Encrypt
Runtime | Node.js 18+

<hr><h1>📦 Clone Repository</h1><pre><code class="language-bash">git clone https://github.com/AmitDas4321/SecureAuth.git

cd SecureAuth
</code></pre><hr><h1>📥 Install Dependencies</h1><pre><code class="language-bash">npm install
</code></pre><hr><h1>🔐 Configure Environment Variables</h1><p>Create <code inline="">.env</code></p><p>Example:</p><pre><code class="language-env">APP_NAME="SecureAuth"

APP_URL="https://yourdomain.com"

PORT=3000

TEXTSNAP_INSTANCE_ID="YOUR_INSTANCE_ID"

TEXTSNAP_ACCESS_TOKEN="YOUR_ACCESS_TOKEN"

FIREBASE_DATABASE_URL="YOUR_DATABASE_URL"

FIREBASE_DATABASE_SECRET="YOUR_DATABASE_SECRET"

JWT_SECRET="YOUR_SECRET"

ENCRYPTION_KEY="YOUR_ENCRYPTION_KEY"
</code></pre><hr><h1>🏗 Build Project</h1><p>Build frontend assets.</p><pre><code class="language-bash">npm run build
</code></pre><hr><h1>▶️ Start Production Server</h1><pre><code class="language-bash">npm start
</code></pre><hr><h1>⚡ PM2 Setup</h1><p>PM2 is recommended for production process management.</p><hr><h2>Install PM2</h2><pre><code class="language-bash">npm install -g pm2
</code></pre><hr><h2>Start Application</h2><pre><code class="language-bash">pm2 start npm --name secureauth -- start
</code></pre><hr><h2>Save PM2 Processes</h2><pre><code class="language-bash">pm2 save
</code></pre><hr><h2>Enable Auto Startup</h2><pre><code class="language-bash">pm2 startup
</code></pre><hr><h1>🌐 Nginx Reverse Proxy Setup</h1><p>Install Nginx:</p><pre><code class="language-bash">sudo apt install nginx -y
</code></pre><hr><h2>Example Nginx Configuration</h2><pre><code class="language-nginx">server {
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
</code></pre><hr><h2>Enable Configuration</h2><pre><code class="language-bash">sudo ln -s /etc/nginx/sites-available/secureauth /etc/nginx/sites-enabled/
</code></pre><hr><h2>Restart Nginx</h2><pre><code class="language-bash">sudo systemctl restart nginx
</code></pre><hr><h1>🔒 Enable HTTPS</h1><p>Install Certbot:</p><pre><code class="language-bash">sudo apt install certbot python3-certbot-nginx -y
</code></pre><hr><h2>Generate SSL Certificate</h2><pre><code class="language-bash">sudo certbot --nginx -d yourdomain.com
</code></pre><hr><h1>🐳 Docker Deployment</h1><hr><h2>Build Docker Image</h2><pre><code class="language-bash">docker build -t secureauth .
</code></pre><hr><h2>Run Container</h2><pre><code class="language-bash">docker run -d \
-p 3000:3000 \
--env-file .env \
--name secureauth-app \
secureauth
</code></pre><hr><h1>☁️ Supported Deployment Platforms</h1><p>SecureAuth can be deployed on:</p><ul><li><p>Ubuntu VPS</p></li><li><p>Oracle Cloud</p></li><li><p>Render</p></li><li><p>Docker</p></li><li><p>aaPanel</p></li><li><p>Coolify</p></li><li><p>CapRover</p></li></ul><hr><h1>🔥 Firewall Configuration</h1><p>Allow required ports.</p><p>Example:</p><pre><code class="language-bash">sudo ufw allow 80

sudo ufw allow 443

sudo ufw allow 22
</code></pre><hr><h1>📱 PWA Deployment Notes</h1><p>For proper PWA support:</p><ul><li><p>Use HTTPS</p></li><li><p>Configure correct <code inline="">APP_URL</code></p></li><li><p>Ensure icons are accessible</p></li></ul><hr><h1>🔐 Security Recommendations</h1><p>For production environments:</p><ul><li><p>Use HTTPS only</p></li><li><p>Use strong secrets</p></li><li><p>Restrict server access</p></li><li><p>Rotate credentials regularly</p></li><li><p>Enable firewall protection</p></li></ul><hr><h1>📊 Recommended Production Workflow</h1><pre><code class="language-txt">Client
  ↓
Nginx Reverse Proxy
  ↓
SecureAuth Backend
  ↓
Authentication Validation
  ↓
Firebase Storage
</code></pre><hr><h1>⚠️ Common Deployment Issues</h1><hr><h2>Port Already In Use</h2><p>Check port usage:</p><pre><code class="language-bash">lsof -i :3000
</code></pre><hr><h2>PM2 Not Starting</h2><p>Check logs:</p><pre><code class="language-bash">pm2 logs
</code></pre><hr><h2>Nginx Bad Gateway</h2><p>Ensure backend is running.</p><p>Test:</p><pre><code class="language-bash">curl http://127.0.0.1:3000
</code></pre><hr><h2>Vite Host Blocked</h2><p>Update <code inline="">vite.config.ts</code></p><pre><code class="language-ts">server: {
  allowedHosts: ['yourdomain.com']
}
</code></pre><hr><h1>🔍 Verify Deployment</h1><p>Check application:</p><pre><code class="language-bash">curl http://127.0.0.1:3000
</code></pre><hr><h1>✅ Next Steps</h1><p>Continue with:</p><ul><li><p>[[Docker Setup]]</p></li><li><p>[[Security Architecture]]</p></li><li><p>[[Troubleshooting]]</p></li><li><p>[[API Documentation]]</p></li></ul><hr></body></html><!--EndFragment-->
</body>
</html>
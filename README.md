# Full Stack Node.js App Deployment on AWS (Ubuntu + Nginx + HTTPS)

## 1. Prerequisites

* AWS EC2 instance (Ubuntu 22.04 recommended)
* Domain name (e.g. `yourdomain.com`)
* SSH access to server
* Backend running on some port (e.g. 5000)

---

## 2. Connect to AWS Server

```bash
ssh -i your-key.pem ubuntu@your-server-ip
```

---

## 3. Update Server

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 4. Install Node.js and npm

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

Check versions:

```bash
node -v
npm -v
```

---

## 5. Install Git

```bash
sudo apt install git -y
```

---

## 6. Clone Your Project

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

---

## 7. Install Dependencies

### Backend

```bash
cd backend
npm install
```

Create `.env` file:

```bash
nano .env
```

Example:

```
PORT=5000
DB_URL=your_database_url
JWT_SECRET=your_secret
```

Run backend:

```bash
node server.js
```

---

## 8. Install PM2 (Process Manager)

PM2 keeps your app running forever.

```bash
sudo npm install -g pm2
```

Start backend with PM2:

```bash
pm2 start server.js --name backend
pm2 save
pm2 startup
```

Follow the command PM2 shows.

---

## 9. Install Nginx

```bash
sudo apt install nginx -y
```

Start Nginx:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Check status:

```bash
sudo systemctl status nginx
```

---

## 10. Configure Nginx for Node.js

Create new config file:

```bash
sudo nano /etc/nginx/sites-available/yourapp
```

Paste this:

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable config:

```bash
sudo ln -s /etc/nginx/sites-available/yourapp /etc/nginx/sites-enabled/
```

Test Nginx:

```bash
sudo nginx -t
```

Restart:

```bash
sudo systemctl restart nginx
```

---

## 11. Connect Domain to AWS

Go to your domain provider (GoDaddy, Namecheap, etc.)

Create **A record**:

| Type | Name | Value              |
| ---- | ---- | ------------------ |
| A    | @    | YOUR_EC2_PUBLIC_IP |
| A    | www  | YOUR_EC2_PUBLIC_IP |

Wait 5–10 minutes.

---

## 12. Enable HTTPS (SSL) with Let’s Encrypt

Install Certbot:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Run SSL setup:

```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Choose:

```
2: Redirect HTTP to HTTPS
```

Now your site is **HTTPS only**.

---

## 13. Auto Renew SSL

Test renewal:

```bash
sudo certbot renew --dry-run
```

---

## 14. Firewall Setup (Important)

Allow necessary ports:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

---

## 15. PM2 Useful Commands

Check running apps:

```bash
pm2 list
```

Restart:

```bash
pm2 restart backend
```

Logs:

```bash
pm2 logs
```

---

## 16. Folder Structure Example

```
your-repo/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── .env
│
└── frontend/
    ├── build/
```

If using React frontend:

Build it:

```bash
cd frontend
npm install
npm run build
```

Serve via Nginx:

```nginx
location / {
    root /home/ubuntu/your-repo/frontend/build;
    index index.html;
    try_files $uri /index.html;
}
```

---

## 17. Final Deployment Flow (Quick Summary)

```bash
ssh into server
sudo apt update
install node + git + nginx
clone repo
npm install
pm2 start server.js
configure nginx
connect domain
install certbot
enable https
```


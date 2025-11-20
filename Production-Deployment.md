# Production Deployment

## Deployment Options

### 🐳 Docker Deployment (Recommended)

**Easiest production deployment - pull pre-built images from Docker Hub.**

#### Prerequisites
- VPS or cloud server (DigitalOcean, Linode, AWS, etc.)
- Docker + Docker Compose installed
- Domain name (optional but recommended)

#### Quick Production Setup

```bash
# 1. Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# 2. Install Docker Compose
sudo apt install docker-compose-plugin

# 3. Create application directory
mkdir -p ~/youth-checkin && cd ~/youth-checkin

# 4. Download configuration
curl -O https://raw.githubusercontent.com/mrcrunchybeans/youth-secure-checkin/master/docker-compose.yml
curl -O https://raw.githubusercontent.com/mrcrunchybeans/youth-secure-checkin/master/.env.docker

# 5. Configure environment
mv .env.docker .env
nano .env  # Set strong SECRET_KEY and DEVELOPER_PASSWORD

# 6. Start application
docker-compose up -d

# 7. Verify running
docker-compose ps
docker-compose logs
```

#### SSL/TLS with Caddy (Easiest)

**Automatic HTTPS with zero configuration:**

```bash
# Install Caddy
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy

# Create Caddyfile
sudo nano /etc/caddy/Caddyfile
```

**Caddyfile:**
```
yourdomain.com {
    reverse_proxy localhost:5000
}
```

```bash
# Reload Caddy
sudo systemctl reload caddy

# Access at https://yourdomain.com
```

#### SSL/TLS with Cloudflare Tunnel (Alternative)

**Free SSL + DDoS protection, no firewall config needed:**

1. Sign up at [cloudflare.com](https://www.cloudflare.com/)
2. Add your domain
3. Create Cloudflare Tunnel
4. Connect tunnel to http://localhost:5000
5. Instant HTTPS with global CDN!

See [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)

---

### 🖥️ Manual Deployment

**Traditional Linux deployment with Gunicorn + Nginx.**

#### System Setup

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install dependencies
sudo apt install python3.11 python3.11-venv nginx git

# Create application user
sudo useradd -m -s /bin/bash youthcheckin

# Clone repository
sudo -u youthcheckin git clone https://github.com/mrcrunchybeans/youth-secure-checkin.git /home/youthcheckin/app

# Setup Python
cd /home/youthcheckin/app
sudo -u youthcheckin python3.11 -m venv venv
sudo -u youthcheckin venv/bin/pip install -r requirements.txt

# Configure
sudo -u youthcheckin cp .env.example .env
sudo -u youthcheckin nano .env

# Initialize database
sudo -u youthcheckin venv/bin/python -c "from app import init_db; init_db()"
```

#### Systemd Service

```bash
sudo nano /etc/systemd/system/youth-checkin.service
```

```ini
[Unit]
Description=Youth Secure Check-in
After=network.target

[Service]
User=youthcheckin
WorkingDirectory=/home/youthcheckin/app
Environment="PATH=/home/youthcheckin/app/venv/bin"
ExecStart=/home/youthcheckin/app/venv/bin/gunicorn --bind 127.0.0.1:5000 --workers 3 wsgi:app
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable youth-checkin
sudo systemctl start youth-checkin
```

#### Nginx Configuration

```bash
sudo nano /etc/nginx/sites-available/youth-checkin
```

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/youth-checkin /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### SSL with Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
sudo systemctl enable certbot.timer
```

---

## Platform as a Service

### Railway

1. Fork repository on GitHub
2. Connect Railway to GitHub
3. Deploy from repository
4. Set environment variables
5. Railway provides HTTPS automatically

### Render

1. Connect GitHub repository
2. Choose Docker deployment
3. Set environment variables
4. Deploy - automatic HTTPS

### Fly.io

```bash
flyctl launch
flyctl deploy
```

---

## Security Checklist

Before going live:

- [ ] Strong SECRET_KEY generated (64+ characters)
- [ ] Secure DEVELOPER_PASSWORD set
- [ ] SSL/TLS configured (HTTPS)
- [ ] Firewall configured (only ports 80, 443, 22)
- [ ] Automated backups enabled
- [ ] Domain configured (if using)
- [ ] Setup wizard completed with strong passwords
- [ ] Test backup restore procedure

## Monitoring

```bash
# Docker logs
docker-compose logs -f

# Check container health
docker-compose ps

# Resource usage
docker stats

# Manual deployment logs
sudo journalctl -u youth-checkin -f
```

## Updates

**Docker:**
```bash
docker-compose pull
docker-compose up -d
```

**Manual:**
```bash
cd /home/youthcheckin/app
sudo -u youthcheckin git pull
sudo -u youthcheckin venv/bin/pip install -r requirements.txt
sudo systemctl restart youth-checkin
```

## Troubleshooting

See [Troubleshooting](Troubleshooting) wiki page and [DEPLOYMENT_CHECKLIST.md](https://github.com/mrcrunchybeans/youth-secure-checkin/blob/master/DEPLOYMENT_CHECKLIST.md)

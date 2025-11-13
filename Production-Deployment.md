### Overview

Production deployment requires:
- Linux server (Ubuntu recommended)
- Gunicorn WSGI server
- Nginx reverse proxy
- SSL/TLS certificate
- Systemd service

See [DEPLOYMENT.md](../DEPLOYMENT.md) for complete guide.

### Quick Production Setup

```bash
# 1. Update system
sudo apt update && sudo apt upgrade -y

# 2. Install dependencies
sudo apt install python3.11 python3.11-venv nginx

# 3. Create application user
sudo useradd -m -s /bin/bash youthcheckin

# 4. Clone repository
sudo -u youthcheckin git clone https://github.com/mrcrunchybeans/youth-secure-checkin.git /home/youthcheckin/app

# 5. Setup application
cd /home/youthcheckin/app
sudo -u youthcheckin python3.11 -m venv venv
sudo -u youthcheckin venv/bin/pip install -r requirements.txt

# 6. Configure environment
sudo -u youthcheckin cp .env.example .env
sudo -u youthcheckin nano .env  # Edit settings

# 7. Initialize database
sudo -u youthcheckin venv/bin/python -c "from app import init_db; init_db()"

# 8. Create systemd service
sudo nano /etc/systemd/system/youth-checkin.service

# 9. Configure Nginx
sudo nano /etc/nginx/sites-available/youth-checkin

# 10. Enable and start
sudo systemctl enable youth-checkin
sudo systemctl start youth-checkin
sudo systemctl enable nginx
sudo systemctl restart nginx
```

### SSL/TLS Setup

**Using Let's Encrypt (Free):**

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d yourdomain.com

# Auto-renewal
sudo systemctl enable certbot.timer
```

---
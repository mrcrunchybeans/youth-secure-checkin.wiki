# Installation Guide

## Choose Your Deployment Method

### 🐳 Docker (Recommended)

**Fastest way to get started - deploy in 30 seconds!**

#### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/Mac)
- OR Docker Engine + Docker Compose (Linux)

#### Quick Start

```bash
# Download configuration files
curl -O https://raw.githubusercontent.com/mrcrunchybeans/youth-secure-checkin/master/docker-compose.yml
curl -O https://raw.githubusercontent.com/mrcrunchybeans/youth-secure-checkin/master/.env.docker
mv .env.docker .env

# Edit .env with your secure SECRET_KEY and DEVELOPER_PASSWORD

# Start application
docker-compose up -d

# Access at http://localhost:5000
```

**Try the Demo:**
```bash
curl -O https://raw.githubusercontent.com/mrcrunchybeans/youth-secure-checkin/master/docker-compose.demo.yml
mv docker-compose.demo.yml docker-compose.yml
docker-compose up -d

# Demo credentials: demo123 / demo2025
# Test phone numbers: 555-0101 through 555-0108
```

See [DOCKER.md](https://github.com/mrcrunchybeans/youth-secure-checkin/blob/master/DOCKER.md) for complete Docker guide.

---

### 🐍 Manual Python Installation

**For development or custom deployments.**

#### System Requirements

**Minimum:**
- Python 3.10+
- 512 MB RAM
- 100 MB disk space
- Modern browser

**Recommended for Production:**
- Python 3.11+
- 1 GB RAM
- 1 GB disk space
- Reverse proxy (Nginx/Caddy)
- SSL certificate

#### Step 1: Install Python

**Windows:**
1. Download from [python.org](https://www.python.org/downloads/)
2. Check "Add Python to PATH"
3. Verify: `python --version`

**macOS:**
```bash
brew install python@3.11
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install python3.11 python3.11-venv python3-pip
```

#### Step 2: Clone Repository

```bash
git clone https://github.com/mrcrunchybeans/youth-secure-checkin.git
cd youth-secure-checkin
```

#### Step 3: Setup Virtual Environment

```bash
python -m venv venv

# Activate:
venv\Scripts\Activate.ps1  # Windows PowerShell
# source venv/bin/activate  # macOS/Linux
```

#### Step 4: Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

#### Step 5: Configure Environment

```bash
cp .env.example .env
# Edit .env with SECRET_KEY and DEVELOPER_PASSWORD
```

**Generate SECRET_KEY:**
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

#### Step 6: Initialize & Run

```bash
python -c "from app import init_db; init_db()"
python app.py
```

Access at http://localhost:5000 and complete setup wizard!

---

## Next Steps

After installation:
1. Complete [First-Time Setup](First‐Time-Setup) wizard
2. Follow [Quick Start Tutorial](Quick-Start-Tutorial)
3. Configure [Security Settings](Security-Settings)
4. Set up [Family Management](Family-Management)

## Troubleshooting

- **Port 5000 in use**: Change port in docker-compose.yml or app.py
- **Permission errors**: Run with appropriate user permissions
- **Database errors**: Delete data/checkin.db and reinitialize

See [Troubleshooting](Troubleshooting) for more help.

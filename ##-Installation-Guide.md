
### System Requirements

**Minimum Requirements:**
- Operating System: Windows 10+, macOS 10.15+, or Linux (Ubuntu 20.04+)
- Python: 3.10 or higher
- RAM: 512 MB
- Disk Space: 100 MB
- Browser: Chrome 90+, Firefox 88+, Safari 14+, or Edge 90+

**Recommended for Production:**
- Operating System: Ubuntu 22.04 LTS or Debian 11+
- Python: 3.11+
- RAM: 1 GB
- Disk Space: 1 GB
- Nginx or Apache reverse proxy
- SSL/TLS certificate

### Step 1: Install Python

**Windows:**
1. Download Python from [python.org](https://www.python.org/downloads/)
2. Run installer, check "Add Python to PATH"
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

### Step 2: Clone Repository

```bash
# Using HTTPS
git clone https://github.com/mrcrunchybeans/youth-secure-checkin.git
cd youth-secure-checkin

# Using SSH (if you have SSH keys configured)
git clone git@github.com:mrcrunchybeans/youth-secure-checkin.git
cd youth-secure-checkin
```

### Step 3: Create Virtual Environment

**All Platforms:**
```bash
python -m venv venv
```

**Activate Virtual Environment:**

Windows (PowerShell):
```powershell
venv\Scripts\Activate.ps1
```

Windows (Command Prompt):
```cmd
venv\Scripts\activate.bat
```

macOS/Linux:
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Step 5: Configure Environment

```bash
# Copy example environment file
cp .env.example .env
```

Edit `.env` with your preferred text editor:

```ini
# .env
SECRET_KEY=your_generated_secret_key_here
DEVELOPER_PASSWORD=your_secure_developer_password
```

**Generate SECRET_KEY:**
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### Step 6: Initialize Database

```bash
python -c "from app import init_db; init_db()"
```

You should see: `Database initialized successfully!`

### Step 7: Run Application

**Development Mode:**
```bash
python app.py
```

**Production Mode** (see [Production Deployment](#production-deployment))

### Step 8: Access Application

Open your browser to:
- Local: `http://localhost:5000`
- Network: `http://YOUR_IP:5000`

You'll be redirected to the setup wizard automatically!

---

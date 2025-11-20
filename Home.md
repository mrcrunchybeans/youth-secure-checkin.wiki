Welcome to the Youth Secure Check-in documentation! This wiki provides comprehensive guides for installation, configuration, and usage.

## 🚀 Quick Start

**Deploy in 30 seconds with Docker:**

```bash
curl -O https://raw.githubusercontent.com/mrcrunchybeans/youth-secure-checkin/master/docker-compose.yml
curl -O https://raw.githubusercontent.com/mrcrunchybeans/youth-secure-checkin/master/.env.docker
mv .env.docker .env
docker-compose up -d
```

Access at http://localhost:5000 and complete the setup wizard!

**Try the Demo:**
```bash
curl -O https://raw.githubusercontent.com/mrcrunchybeans/youth-secure-checkin/master/docker-compose.demo.yml
mv docker-compose.demo.yml docker-compose.yml
docker-compose up -d
# Login: demo123 / demo2025
```

## Table of Contents

### Getting Started
• [Installation Guide](Installation-Guide) - Docker & manual installation  
• [First-Time Setup](First‐Time-Setup) - Setup wizard walkthrough  
• [Quick Start Tutorial](Quick-Start-Tutorial) - Your first check-in session  

### Administration
• [Family Management](Family-Management) - Add and manage families  
• [Event Management](Event-Management) - Create and import events  
• [Security Settings](Security-Settings) - Access codes and passwords  
• [Branding Customization](Branding-Customization) - Logos and colors  
• [Backup & Restore](Backup-&-Restore) - Data protection  

### User Guides
• [Check-in Process](Check‐in-Process) - Daily check-in workflow  
• [Check-out Process](Check‐out-Process) - QR codes and labels  
• [History & Reports](History) - View check-in history  

### Advanced Topics
• [Production Deployment](Production-Deployment) - Docker, VPS, cloud hosting  
• [Label Printer Setup](Label-Printer-Setup) - Brother QL series  
• [iCal Integration](iCal-Integration) - Google Calendar sync  
• [CSV Import/Export](CSV-Import-Export) - Bulk family operations  
• [Troubleshooting](Troubleshooting) - Common issues  

### Resources
• [Additional Resources](Additional-Resources) - Links and documentation  
• [GitHub Repository](https://github.com/mrcrunchybeans/youth-secure-checkin)  
• [Docker Hub](https://hub.docker.com/r/mrcrunchybeans/youth-secure-checkin)  
• [Issues](https://github.com/mrcrunchybeans/youth-secure-checkin/issues)  
• [Discussions](https://github.com/mrcrunchybeans/youth-secure-checkin/discussions)  

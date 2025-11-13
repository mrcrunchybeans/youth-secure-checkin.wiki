### Installation Issues

**"Module not found" Error:**
```bash
# Solution: Install dependencies
pip install -r requirements.txt

# If specific module:
pip install flask  # Replace with missing module
```

**Python Version Error:**
```bash
# Check Python version
python --version  # Must be 3.10+

# Use specific version
python3.11 -m venv venv
```

**Permission Denied (Linux):**
```bash
# Fix ownership
sudo chown -R $USER:$USER /path/to/youth-secure-checkin

# Or run with appropriate user
sudo -u appuser python app.py
```

### Runtime Errors

**Database Locked:**
- Cause: Multiple processes accessing SQLite
- Solution:
  ```bash
  # Find and kill old processes
  ps aux | grep python
  kill <PID>
  
  # Restart application
  python app.py
  ```

**Port Already in Use:**
```bash
# Find process on port 5000
# Linux/Mac:
lsof -i :5000
kill <PID>

# Windows:
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

**Secret Key Error:**
```bash
# Generate new key
python -c "import secrets; print(secrets.token_hex(32))"

# Add to .env
echo "SECRET_KEY=your_generated_key" >> .env
```

### Application Issues

**Can't Login:**
1. Check password in Security Settings
2. Try developer password from `.env`
3. If locked out:
   ```bash
   # Reset database
   rm checkin.db
   python -c "from app import init_db; init_db()"
   # Run setup wizard again
   ```

**Events Not Showing:**
1. Check event dates vs date range setting
2. Verify events exist (Admin Panel → Events)
3. Adjust date range (Admin Panel → Branding)

**Check-ins Not Saving:**
1. Check disk space: `df -h`
2. Verify database permissions
3. Check logs for errors
4. Try test check-in

**QR Codes Not Working:**
1. Verify QR displays correctly
2. Test with different QR scanner app
3. Check URL in QR code is valid
4. Ensure good lighting for scanning

### Performance Issues

**Slow Loading:**
1. Check server resources: `top` or `htop`
2. Review database size: `ls -lh checkin.db`
3. Clear old check-in history
4. Increase workers (production):
   ```bash
   # Edit systemd service
   ExecStart=.../gunicorn --workers 4 ...
   ```

**High Memory Usage:**
1. Restart application
2. Check for memory leaks in logs
3. Reduce worker count
4. Upgrade server RAM

### Data Issues

**Families Not Showing:**
1. Verify families exist (Admin Panel → Families)
2. Check phone number is correct
3. Try full phone number, not last 4
4. Check no special characters

**Duplicate Families:**
1. Same phone number last 4 digits
2. This is normal - user selects correct one
3. Or use middle name/initial in family name

**Lost Configuration:**
1. Restore from backup
2. Or reconfigure manually
3. Check `.env` file exists

### Getting More Help

**Enable Debug Mode:**
```python
# In app.py, find:
if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)  # Set debug=True
```

**Check Logs:**
```bash
# Development:
# Errors show in terminal

# Production (systemd):
sudo journalctl -u youth-checkin -n 100 -f

# Nginx logs:
sudo tail -f /var/log/nginx/error.log
```

**Report Issues:**
- GitHub Issues: Include error messages, steps to reproduce
- Discussions: For questions and general help

---

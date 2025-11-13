### Supported Printers

**Brother QL Series:**
- QL-500
- QL-570
- QL-700
- QL-800
- QL-820NWB
- Others in QL series

### Hardware Setup

#### Windows:
1. Connect printer via USB
2. Install Brother QL drivers from [brother-usa.com](https://www.brother-usa.com)
3. Test with Brother's P-touch Editor software
4. Note COM port in Device Manager

#### macOS:
1. Connect printer via USB
2. Download Brother QL drivers for Mac
3. Add printer in System Preferences
4. Test print

#### Linux:
1. Connect printer via USB
2. Install CUPS and Brother drivers:
   ```bash
   sudo apt install cups printer-driver-ptouch
   ```
3. Add user to lp group:
   ```bash
   sudo usermod -aG lp $USER
   ```
4. Verify printer:
   ```bash
   lsusb | grep Brother
   ```

### Software Configuration

1. **Admin Panel → Security**
2. **Checkout Code Settings**:
   - Enable "Require Checkout Codes"
   - Select "Label" or "Both Methods"

3. **Label Settings**:
   - Printer Model: Select your QL model
   - Label Size: Usually 62mm x 29mm
   - Line 1: "Check-out Code"
   - Line 2: "{family}"
   - Line 3: "{code}"

4. **Test Print**:
   - Check in a test family
   - Label should print automatically
   - Verify text is readable and centered

### Troubleshooting Labels

**Printer Not Found:**
- Check USB connection
- Verify drivers installed
- Linux: Check USB permissions
- Try different USB port

**Print Quality Issues:**
- Clean print head
- Check label alignment
- Replace label roll if old
- Adjust DPI settings

**Labels Not Printing:**
- Check "Label" is selected in settings
- Verify printer model matches
- Check printer is powered on
- Test with Brother software first

**Text Cut Off:**
- Adjust label size setting
- Use shorter text in Line 1-3
- Check label roll width

---

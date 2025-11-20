# Label Printer Setup

## Overview

Youth Secure Check-in supports thermal label printing for physical checkout codes. Print labels automatically when checking in families for secure, one-time-use pickup tokens.

## Supported Printers

### Brother QL Series (Recommended)
- **QL-500, QL-570** - Entry-level USB models
- **QL-700** - Fast thermal printer
- **QL-800** - Red/black two-color printing
- **QL-820NWB** - Network + Bluetooth connectivity
- Other Brother QL series models

**Label Sizes:** 29mm x 90mm, 62mm x 29mm, and various die-cut sizes

### DYMO LabelWriter Series
- **LabelWriter 450** - Standard USB model
- **LabelWriter 450 Turbo** - Faster printing
- **LabelWriter 4XL** - Large format labels
- **LabelWriter Wireless** - WiFi connectivity

**Label Sizes:** 30252 Address (1-1/8" x 3-1/2"), 30256 Shipping, custom sizes

---

## Hardware Setup

### Brother QL Printers

#### Windows:
1. Connect printer via USB
2. Download drivers from [brother-usa.com](https://support.brother.com)
3. Install drivers and test with P-touch Editor
4. Note printer name in Devices and Printers

#### macOS:
1. Connect printer via USB
2. Download Brother QL drivers for Mac
3. System Preferences → Printers & Scanners → Add Printer
4. Test print with Brother software

#### Linux:
```bash
# Install CUPS and Brother drivers
sudo apt install cups printer-driver-ptouch

# Add user to printer group
sudo usermod -aG lp $USER

# Verify printer detected
lsusb | grep Brother
```

### DYMO LabelWriter Printers

#### Windows:
1. Connect printer via USB or WiFi
2. Download DYMO software from [dymo.com](https://www.dymo.com/support)
3. Install DYMO Label Software
4. Test with DYMO's software first
5. Install DYMO Web Service for browser printing

#### macOS:
1. Connect printer via USB or WiFi
2. Download DYMO Label Software for Mac
3. Install and configure in System Preferences
4. Install DYMO Web Service

#### Linux:
```bash
# Install CUPS
sudo apt install cups

# Download DYMO drivers from dymo.com
# Or use CUPS-DYMO driver
sudo apt install printer-driver-dymo
```

---

## Software Configuration

### Enable Label Printing

1. **Navigate to Admin Panel**
   - Click profile icon → Admin Panel
   - Or go to /admin

2. **Configure Checkout Settings**
   - Admin Panel → Security
   - Scroll to "Checkout Code Settings"

3. **Select Checkout Method**
   - **QR Code Only**: Display on screen
   - **Label Only**: Print physical label
   - **Both Methods**: QR + Label (recommended)

4. **Label Settings** (Brother QL)
   - Printer Model: Select your QL-xxx model
   - Label Size: Choose from dropdown (typically 62mm x 29mm)
   - Line 1: "Check-out Code"
   - Line 2: {family} (family name)
   - Line 3: {code} (6-digit code)

5. **Label Settings** (DYMO)
   - Printer: Select DYMO LabelWriter model
   - Label Type: 30252 Address or custom
   - Text Lines: Configure 3-line format
   - Font Size: Auto-adjust based on label

6. **Save Settings**

### Label Template Variables

Use these placeholders in label text:

- {family} - Family last name
- {code} - 6-digit checkout code
- {event} - Event name
- {date} - Current date
- {time} - Check-in time
- {kids} - Number of kids checked in

**Example Labels:**

**Simple:**
```
Checkout Code
Smith Family
123456
```

**Detailed:**
```
{family} - {event}
{kids} kids - {time}
Code: {code}
```

---

## Testing Label Printing

### Brother QL Test

1. **Test with Brother Software First**
   - Open P-touch Editor
   - Create simple label
   - Print to verify hardware works

2. **Test in Application**
   - Check in a test family
   - Label should auto-print
   - Verify text is readable
   - Check code scans correctly

### DYMO Test

1. **Test with DYMO Software**
   - Open DYMO Label Software
   - Print test label
   - Verify print quality

2. **Test Web Service**
   - Ensure DYMO Web Service is running
   - Check Windows Services or macOS System Preferences
   - Test in application

3. **Test in Application**
   - Check in test family
   - Verify label prints automatically
   - Confirm barcode/text quality

---

## Troubleshooting

### Brother QL Issues

**Printer Not Detected:**
- Check USB connection (try different port)
- Verify drivers installed correctly
- Restart printer and computer
- Linux: Check USB permissions (sudo chmod 666 /dev/usb/lp0)

**Print Quality Problems:**
- Clean print head with Brother cleaning cassette
- Check label roll alignment in printer
- Replace old/faded label rolls
- Adjust print density in settings

**Labels Not Printing:**
- Verify "Label" selected in Admin → Security
- Check printer model matches in settings
- Confirm printer powered on
- Test with P-touch Editor first

**Text Cut Off:**
- Use smaller font size in label settings
- Choose correct label size (62mm width recommended)
- Shorten custom text in Line 1-3
- Check label roll installed correctly

### DYMO Issues

**DYMO Web Service Not Running:**
- Windows: Check Services → DYMO DLS Web Service
- macOS: System Preferences → DYMO Web Service
- Restart the service if stopped
- Reinstall DYMO software if needed

**Printer Not Found:**
- Check USB/WiFi connection
- Verify DYMO software installed
- Test with DYMO Label Software
- Browser: Check printer permissions

**Print Quality:**
- Clean print head (use cleaning card)
- Check label roll properly loaded
- Replace label roll if old
- Verify correct label type selected

**Labels Jam:**
- Remove jammed labels carefully
- Check label path is clear
- Ensure labels not stuck together
- Use genuine DYMO labels

### General Issues

**No Auto-Print:**
- Check "Require Checkout Codes" enabled
- Verify checkout method includes "Label"
- Check printer online in system
- Review browser console for errors (F12)

**Wrong Label Size:**
- Verify label dimensions in settings
- Check label roll matches printer specs
- Brother: Use 62mm x 29mm for best results
- DYMO: Use 30252 Address labels

**Multiple Printers:**
- Set correct default printer in OS
- Specify printer in label settings
- Test each printer individually

---

## Best Practices

### Label Management

- **Keep spare label rolls** - Don't run out during events
- **Test before events** - Print test labels before busy times
- **Clean regularly** - Monthly print head cleaning
- **Use quality labels** - Genuine Brother/DYMO labels recommended

### Label Design

- **Keep text short** - Easier to read
- **High contrast** - Black text on white labels
- **Large fonts** - Readable from distance
- **Include essentials** - Family name + code minimum

### Printer Maintenance

**Weekly (High Use):**
- Check label supply
- Clean print head surface
- Verify print quality

**Monthly:**
- Deep clean print head
- Check for dust/debris
- Test alignment

**As Needed:**
- Replace worn rollers
- Update printer firmware
- Clean label sensor

---

## Recommended Hardware

### Brother QL Printers

**Budget:** QL-700 (~$80)
- Fast thermal printing
- USB connectivity
- Reliable performance

**Best Value:** QL-800 (~$150)
- Two-color printing (red/black)
- Auto-cutter
- Fast print speed

**Premium:** QL-820NWB (~$350)
- Network + Bluetooth + USB
- Large label capacity
- Professional features

### DYMO LabelWriter Printers

**Budget:** LabelWriter 450 (~$80)
- Reliable USB printing
- Compact design
- Good for basic labels

**Best Value:** LabelWriter 450 Turbo (~$120)
- 71 labels per minute
- Wide label compatibility
- Proven reliability

**Premium:** LabelWriter Wireless (~$200)
- WiFi connectivity
- Print from any device
- Network sharing

### Labels

**Brother:**
- DK-1202 (62mm x 100mm) - Shipping labels
- DK-1208 (38mm x 90mm) - Address labels
- DK-1209 (29mm x 62mm) - Small address

**DYMO:**
- 30252 Address (1-1/8" x 3-1/2") - Standard
- 30256 Shipping (2-5/16" x 4") - Large
- 30330 Return Address (3/4" x 2") - Small

---

## Alternative: QR Code Only

Not ready for label printing? Use QR codes instead:

1. **Admin Panel → Security**
2. **Select "QR Code" checkout method**
3. **Display on check-in screen**
4. **Scan with any smartphone**
5. **No printer needed!**

QR codes work great for:
- Testing the system
- Small organizations
- Mobile-first workflows
- Zero hardware costs

---

## Support

- **Brother Support**: [support.brother.com](https://support.brother.com)
- **DYMO Support**: [dymo.com/support](https://www.dymo.com/support)
- **GitHub Issues**: [Report problems](https://github.com/mrcrunchybeans/youth-secure-checkin/issues)
- **Wiki**: [More documentation](https://github.com/mrcrunchybeans/youth-secure-checkin/wiki)

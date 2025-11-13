### Access Passwords

#### App Password
**Purpose**: Main login for check-in and admin access

**Changing App Password:**
1. Admin Panel → Security
2. "Access Codes" section
3. Enter new password (4+ characters)
4. Click "Update Login Code"

#### Admin Override Password
**Purpose**: Override checkout requirements, admin functions

**Changing Override Password:**
1. Admin Panel → Security
2. "Admin Override Code" section
3. Click "Unlock Override Settings"
4. Enter developer password
5. Enter new override password
6. Click "Update Override Code"

**Locking Override Settings:**
- Click "Lock Override Settings" to require developer password again

#### Developer Password
**Purpose**: Backup access, unlock override settings

**Location**: Stored in `.env` file only, never in database

**Changing Developer Password:**
1. Edit `.env` file on server
2. Update `DEVELOPER_PASSWORD=your_new_password`
3. Restart application

### Checkout Code Settings

#### Configuration Options

**Require Checkout Codes:**
- Toggle on/off
- When on: Families must use code to checkout
- When off: Open checkout for anyone

**Checkout Code Method:**
1. **QR Code Only**: Display on screen, scan with phone
2. **Label Only**: Print with Brother QL printer
3. **Both Methods**: Support both options

#### Label Printing Setup

See [Label Printer Setup](#label-printer-setup) section.

**Label Settings:**
- **Line 1**: First line of text
  - Default: "Check-out Code"
- **Line 2**: Second line (supports placeholders)
  - `{family}` = Family name
  - `{code}` = Checkout code
  - Example: "{family}"
- **Line 3**: Third line
  - Example: "{code}"

#### Security Best Practices

1. **Use Strong Passwords**: 8+ characters, mix of types
2. **Change Regularly**: Update passwords quarterly
3. **Limit Access**: Only give passwords to trusted leaders
4. **Enable Checkout Codes**: Prevents unauthorized pickups
5. **Monitor History**: Review check-in/out logs regularly
6. **Backup Often**: Export configuration and family data
7. **Update Software**: Pull latest updates from GitHub

---
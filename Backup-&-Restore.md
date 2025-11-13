### Why Backup?

**Protect Against:**
- Accidental data deletion
- Server failures
- Software bugs
- Configuration mistakes
- Hardware issues

**Backup Frequency Recommendations:**
- Configuration: Before any changes
- Family Data: Weekly minimum
- Complete Backup: Monthly

### Configuration Backup

**What's Included:**
- Organization branding
- Colors and styling
- Access codes (app, override, checkout)
- Label printer settings
- Event date range
- All system settings

**What's Excluded:**
- Developer password (stored in `.env`)
- Family data (use separate family export)
- Event data
- Check-in history

#### Exporting Configuration

1. **Admin Panel → Backup & Restore**
2. **Click "Export" (green button)**
3. **File Downloads**: `configuration_backup_YYYYMMDD_HHMMSS.json`
4. **Store Securely**: 
   - Password manager
   - Encrypted USB drive
   - Secure cloud storage
   - Off-site backup

#### Restoring Configuration

1. **Admin Panel → Backup & Restore**
2. **Click "Restore" (orange button)**
3. **Modal Opens with Warnings**:
   - Will overwrite current settings
   - Lists what will be changed
4. **Choose Backup File**
5. **Click "Restore Backup"**
6. **Verify Settings**: Review all settings pages
7. **Restart if Needed**: For certain settings to take effect

### Family Data Backup

**What's Included:**
- All families
- Adults and children
- Phone numbers
- Group assignments
- Authorized adults
- Notes and special information

#### Exporting Families

1. **Admin Panel → Families**
2. **Click "Export to CSV" (green button)**
3. **File Downloads**: `families_export_YYYYMMDD_HHMMSS.csv`
4. **Open in**:
   - Excel
   - Google Sheets
   - LibreOffice Calc
   - Any CSV editor

#### Restoring Families

1. **Admin Panel → Families → Import Families**
2. **Upload CSV File**
3. **Review Import Summary**
4. **Verify in Family List**

### Complete Backup Strategy

**Recommended Process:**

1. **Weekly Routine**:
   ```bash
   # Export both configuration and families
   # Download from Admin Panel or via curl:
   curl -O http://localhost:5000/admin/backup/export
   curl -O http://localhost:5000/admin/families/export
   ```

2. **Store Multiple Versions**:
   - Keep last 4 weeks of backups
   - Label clearly: `backup_2025-01-15.json`

3. **Test Restores**:
   - Quarterly: Restore backup on test instance
   - Verify all data restored correctly

4. **Off-site Storage**:
   - Cloud storage (encrypted)
   - External drive (separate location)
   - USB drive (secure cabinet)

5. **Document Procedure**:
   - Write down backup process
   - Include file locations
   - List recovery steps

---
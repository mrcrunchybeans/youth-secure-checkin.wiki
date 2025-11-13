### CSV Format Specification

**Required Columns:**
- Last Name
- First Name
- Mobile Phone

**Optional Columns:**
- Youth (Y/blank)
- Address Line 1
- Authorized Adults
- Notes
- Group ID (your group term)

**Column Name Variations** (system auto-detects):
- Phone: "Mobile Phone", "Phone", "Cell", "Telephone"
- Group: Your configured term (Troop, Den, Class, etc.)
- Youth: "Youth", "Y", "Child", "Kid"
- Authorized: "Authorized Adults", "Authorized", "Pickup Adults"
- Notes: "Notes", "Note", "Comments", "Special Notes"

### Export Process

#### Export Families:

1. **Admin Panel → Families**
2. **Click "Export to CSV"**
3. **File Downloads**: `families_export_YYYYMMDD_HHMMSS.csv`
4. **Open in Spreadsheet**:
   - Microsoft Excel
   - Google Sheets
   - LibreOffice Calc
   - Apple Numbers

**CSV Structure:**
```csv
Last Name,First Name,Youth,Mobile Phone,Address Line 1,Authorized Adults,Notes,Group ID
Smith,John,,555-1234,123 Main St,"John Smith, Jane Smith",,WI-4603
Smith,Tommy,Y,555-1234,123 Main St,"John Smith, Jane Smith",Allergic to peanuts,WI-4603
Smith,Sarah,Y,555-1234,123 Main St,"John Smith, Jane Smith",,WI-4603
```

**Notes:**
- One row per person (adults and kids)
- Families grouped by Last Name + Address
- Youth column: Y = kid, blank = adult

### Import Process

#### Prepare CSV:

1. **Download Template**:
   - Admin Panel → Families → Import Families
   - Click "Download CSV Template"

2. **Fill in Data**:
   - One row per person
   - Group family members:
     - Same last name
     - Same phone number
     - Same address
   - Mark youth with "Y"
   - Adults leave Youth column blank

3. **Example Data**:
   ```csv
   Last Name,First Name,Youth,Mobile Phone,Authorized Adults,Notes,Troop
   Johnson,Bob,,555-5678,"Bob Johnson, Mary Johnson",,4603
   Johnson,Billy,Y,555-5678,"Bob Johnson, Mary Johnson",Allergic to bees,4603
   ```

#### Import CSV:

1. **Admin Panel → Families → Import Families**
2. **Choose File**: Select your CSV
3. **Click "Import Families"**
4. **Review Summary**:
   - Count of families imported
   - Count of individuals
   - Any errors or warnings
5. **Verify**: Check Families list

### Common Import Issues

**Phone Numbers:**
- Use full 10-digit number
- System stores last 4 digits only
- Format doesn't matter: "555-1234" or "5551234"

**Family Grouping:**
- Must have identical:
  - Last name
  - Phone number
  - Address
- Different spelling = separate families

**Youth Column:**
- "Y" or "y" = youth/child
- Blank = adult
- Anything else = adult

**Authorized Adults:**
- Comma-separated: "John Smith, Jane Smith"
- Optional field
- Can be same as adults in family

**Notes:**
- Any text
- Useful for: allergies, medical, special needs
- Shows in check-in interface

### Bulk Updates via CSV

**Process:**
1. Export current families
2. Edit in spreadsheet
3. Make changes (add notes, update phones, etc.)
4. Save as CSV
5. Clear all families (backup first!)
6. Import updated CSV

**Warning**: Clear All Families is permanent!

---
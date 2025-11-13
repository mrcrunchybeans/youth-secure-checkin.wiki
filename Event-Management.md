### Manual Event Creation

1. **Access Event Manager**
   - Admin Panel → Events → Add Event

2. **Event Fields**
   - **Name**: Descriptive event name
     - Examples: "Weekly Meeting", "Campout", "Service Project"
   - **Date**: Event date (YYYY-MM-DD)
   - **Time**: Start time (HH:MM in 24-hour format)
     - 19:00 = 7:00 PM
     - 09:30 = 9:30 AM

3. **Click "Add Event"**

### iCal Import

#### Setting Up iCal Feed

**Google Calendar:**
1. Open Google Calendar
2. Click gear icon → Settings
3. Select calendar from left sidebar
4. Scroll to "Integrate calendar"
5. Copy "Secret address in iCal format"

**Outlook/Office 365:**
1. Open Outlook Calendar
2. Settings → View all Outlook settings
3. Calendar → Shared calendars
4. Publish calendar
5. Copy ICS link

**Other Calendar Apps:**
- Look for "Subscribe", "iCal URL", or "Calendar URL" settings
- URL usually ends in `.ics` or `.ical`

#### Importing Events

1. **Admin Panel → Events → Import Events**
2. **Paste iCal URL** into text field
3. **Click "Import Events"**
4. **Review Results**:
   - Shows count of imported events
   - Lists event names and dates
   - Skips duplicates automatically

#### Troubleshooting iCal Import
- **No events imported**: Check URL is publicly accessible
- **Wrong events**: Verify calendar permissions
- **Old events**: Adjust date range in Branding Settings
- **Formatting errors**: Ensure valid iCalendar format

### Editing Events

1. Admin Panel → Events
2. Find event in table
3. Click "Edit"
4. Modify name, date, or time
5. Click "Update Event"

### Deleting Events

**Single Event:**
1. Find event in table
2. Click "Delete" button
3. Confirm deletion

**All Events:**
1. Admin Panel → Events
2. Click "Clear All Events" (use with caution!)
3. Confirm deletion

---

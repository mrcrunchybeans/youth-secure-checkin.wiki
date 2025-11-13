### Calendar Platforms

**Supported:**
- Google Calendar
- Microsoft Outlook
- Apple Calendar (iCloud)
- Any platform with iCal/.ics export

### Getting Your iCal URL

#### Google Calendar:
1. Open [calendar.google.com](https://calendar.google.com)
2. Click gear → Settings
3. Select calendar from sidebar
4. Scroll to "Integrate calendar"
5. Copy "Secret address in iCal format"
   - ⚠️ Never share this public - contains secret key!

#### Microsoft Outlook/Office 365:
1. Open Outlook Calendar
2. Settings → View all Outlook settings
3. Calendar → Shared calendars
4. Select calendar
5. Click "Publish"
6. Copy ICS link

#### Apple iCloud Calendar:
1. Open [icloud.com/calendar](https://icloud.com/calendar)
2. Click share icon next to calendar
3. Check "Public Calendar"
4. Copy webcal:// URL
5. Change `webcal://` to `https://`

### Importing Events

1. **Get iCal URL** (see above)
2. **Admin Panel → Events → Import Events**
3. **Paste URL** in text field
4. **Click "Import Events"**
5. **Review Results**:
   - Count of imported events
   - Event names and dates
   - Any errors or skipped events

### Automatic vs Manual Import

**Current**: Manual import each time

**Future Feature**: Automatic sync

**Workaround**: 
- Schedule weekly imports
- Use cron job to hit import endpoint
- Or import before each meeting

### iCal Best Practices

**For Google Calendar:**
- Create dedicated calendar for meetings/events
- Don't use personal calendar (security)
- Keep calendar public but hard to guess

**Event Details:**
- Use clear, consistent event names
- Include start times
- Recurring events import each instance
- All-day events show with 00:00 time

**Security:**
- iCal URLs contain secret keys
- Don't share URLs publicly
- Regenerate if accidentally exposed
- Use separate calendar for check-in system

---
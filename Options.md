# Options

This dialogue contains options that affect the whole application.

![Tools Options](<lib/Tools Options.png>)

The current options available are categories below:

## Application Look and Feel

| Option | Description |
| --- | --- |
| VCL Theme (requires a restart to take affect) | This options allows you to change the visual theme for the application (only takes affect after the application has restarted). There are a selection of light and dark themes to choose from. |
| Use Alpha Blending | This option enables or disable the ability for the application to be transparent when focused or when unfocused (alpha blending). |
| Active Alpha Blending | This value defines the alpha blending (transparency) of the application when it is focused with 255 being opaque and 0 being completely transparent (probably not recommended as you will not be able to see the application at all). |
| Inactive Alpha Blending | This value defines the alpha blending (transparency) of the application when it is not focused with 255 being opaque and 0 being completely transparent (probably not recommended as you will not be able to see the application at all). |
| Minimise to System Tray | This options will minimise the application to the system tray and hide it from the taskbar. |
| Application Font Name | This options allows you to change the style of font used for the interface of the application. |
| Application Font Size | This options allows you to adjust the size of the font used in the interface of the application. |


## Message Log

| Option | Description |
| --- | --- |
| Log Font Name | This option allows you the change the font style that is used for the message log. |
| Log Font Size | This option allows you the change the font size that is used for the message log. |
| Message Log Retention Period (Days) | This option determines the length of time in day that a message is retained in the message log between sessions. |
| Log Update interval (in milliseconds) | This option determines how often in milliseconds the message log is updated then a lot of messages are being written to the log. |


## Data Formats

| Option | Description |
| --- | --- |
| Duration Units | This option determines the units of the duration that are used to display information. The valid options are: Hours; Days; Weeks; Months and Years |
| Show Duration Units | This option determines whether the duration unit is displayed as a suffix to the duration. |
| Duration Format Decimal Places | This option determines the number of decimal places to display the duration to. |
| Numeric Format Decimal Places | This option determines the number of decimal places to display numeric values to. |
| Date Format | This option determines the date format to be used. The valid characters that can be used are as follows: c: Displays the date using the format given by the OS Short Date Format, followed by the time using the format given by the OS Long Time Format. The time is not displayed if the date-time value indicates midnight precisely. d: Displays the day as a number without a leading zero (1-31). dd: Displays the day as a number with a leading zero (01-31). ddd: Displays the day as an abbreviation (Sun-Sat) using. dddd: Displays the day as a full name (Sunday-Saturday). ddddd: Displays the date using the format given by the OS Short Date Format. dddddd: Displays the date using the format given by the OS Long Date Format. e: Displays the year in the current period/era as a number without a leading zero (Japanese, Korean, and Taiwanese locales only). ee: Displays the year in the current period/era as a number with a leading zero (Japanese, Korean, and Taiwanese locales only). g: (Windows only) Displays the period/era as an abbreviation (Japanese and Taiwanese locales only). gg: (Windows only) Displays the period/era as a full name (Japanese and Taiwanese locales only). m: Displays the month as a number without a leading zero (1-12). If the m specifier immediately follows an h or hh specifier, the minute rather than the month is displayed. mm: Displays the month as a number with a leading zero (01-12). If the mm specifier immediately follows an h or hh specifier, the minute rather than the month is displayed. mmm: Displays the month as an abbreviation (Jan-Dec). mmmm: Displays the month as a full name (January-December). yy: Displays the year as a two-digit number (00-99). yyyy: Displays the year as a four-digit number (0000-9999). h: Displays the hour without a leading zero (0-23). hh: Displays the hour with a leading zero (00-23). n: Displays the minute without a leading zero (0-59). nn: Displays the minute with a leading zero (00-59). s: Displays the second without a leading zero (0-59). ss: Displays the second with a leading zero (00-59). z: Displays the millisecond without a leading zero (0-999). zzz: Displays the millisecond with a leading zero (000-999). t: Displays the time using the format given by the OS Short Time Format. tt: Displays the time using the format given by the OS Long Time Format. am/pm: Uses the 12-hour clock for the preceding h or hh specifier, and displays 'am' for any hour before noon, and 'pm' for any hour after noon. The am/pm specifier can use lower, upper, or mixed case, and the result is displayed accordingly. a/p: Uses the 12-hour clock for the preceding h or hh specifier, and displays 'a' for any hour before noon, and 'p' for any hour after noon. The a/p specifier can use lower, upper, or mixed case, and the result is displayed accordingly. ampm: Uses the 12-hour clock for the preceding h or hh specifier, and displays the contents of the TimeAMString global variable for any hour before noon, and the contents of the TimePMString global variable for any hour after noon. /: Displays the date separator character given by the OS Date Separator. :: Displays the time separator character given by the OS Time Separator. 'xx'/"xx": Characters enclosed in single or double quotation marks are displayed as such, and do not affect formatting |


## Retention Periods

| Option | Description |
| --- | --- |
| Recent Files Retention (Max Number) | This option determines the number of recent files to the retained in the list between sessions. |
| Find / Filter Retention (Max Number) | This option determines the number of find / filter items (for a particular field) are retained between sessions. |


## Export to Excel

| Option | Description |
| --- | --- |
| Excel String Format | This is the Excel format used for text information when formatting the worksheet. |
| Excel Integer Format | This is the Excel format used for whole number information like IDs when formatting the worksheet. |
| Excel Float Format | This is the Excel format used for decimal information like quantities when formatting the worksheet. |
| Excel Duration Format | This is the Excel format used for decimal duration information when formatting the worksheet. |
| Excel Date Format | This is the Excel format used for date and time information when formatting the worksheet. |
| Excel Data Header Colour | This is the colour of the data header when exported. |


## Export to Clipboard

| Option | Description |
| --- | --- |
| Number of spaces to indent hierarchies | This is the number of spaces per level to indent hierarchical data when copying information to the clipboard. |
| Format Data | This options control whether the clipboard data is formatted before being output. |
| Integer Separator | This option will insert a thousands comma separator in the output for whole numbers. |
| Float Separator | This option will insert a thousands comma separator in the output for decimal numbers. |
| Float Decimal Places | This option controls the number of decimal places that are output for decimal numbers. |
| Duration Separator | This option will insert a thousands comma separator in the output for durations. |
| Duration Decimal Places | This option controls the number of decimal places that are output for durations. |
| Clipboard Date Format | This option defines the date format that is output. |


## Backup Settings

| Option | Description |
| --- | --- |
| Report Backup Folder | This option allows you to set a backup directory/folder in which all the report profiles are stored when XER Tools closes. This allows you to backup you configured information and recover you settings. XERTools' settings are stored under the current user's profile in the following location: C:\\Users\\UserName\\AppData\\Season's Fall\\XER Tools\\ |
| Maximum number of Report backups to retain | This option determines how many historic backup copies to retain. |


## Gantt Chart

| Option | Description |
| --- | --- |
| Complete Colour | This is the colour to be used for completed bars or the portion of the bar that is complete. |
| Super Critical Float Colour | This is the colour for super-critical activities and float (generally considered as activities with less than zero float). |
| Float Limit for Super Critical Activities | This is the limit used to determine the super-critical float (usually zero). |
| Critical Float Colour | This is the colour for critical activities and float (generally considered as activities with 20 days or less float). |
| Float Limit for Critical Activities | This is the limit used to determine the critical float (usually 20 days). |
| Near Critical Float Colour | This is the colour for near-critical float, i.e. those activities that should they be delayed could start to affect the critical paths. |
| Float Limit for Near Critical Activities | This is the float limit to determined the above near-critical activities. |
| Normal Float Colour | This is the colour of normal activities found in the network. |
| Float Limit for Normal Activities | This is the float limit for the above to delineate between normal and excessive float. |
| Excessive Float Colour | This is the colour for activities with excessive float (which might suggest missing logic). |
| Unlinked Colour | This is the colour for unlinked activities (links to WBS and LoE activities do not count as in Primavera these cannot drive or be driven). |
| Unknown Colour | This colour is used for activities which do not have sufficient scheduling information (usually from 3rd party software exports). |
| Show Floating Activities | Floating activities are activities that are not driven directly by the preceding logic but are instead held out to the right by calendars or constraints, i.e. there is float on the relationship. |
| Floating Colour | This is the colour used to render these activities on the Gantt chart so they stand out. |
| Show New Activities | This option highlights the background line of the Gantt chart to signify that the activities is a new activity in the programme and does not exists in the first baseline. |
| New Activity Colour | This is the colour to highlight the above new activities. |
| Show Unprogressed Activities | This option highlights activities that have not progressed on time based on the first selected baseline. |
| Unprogressed Activity Colour | This is the colour to highlight the above unprogressed activities. |
| WBS Level Summary Colour | This is the colour to be used for WBS summaries. |
| Summary Activity (WBS and LoE) Colour | This is the colour to be used for WBS and Level of Effort summaries. |
| Data Date Colour | This is the colour of the Data Date. |
| Data Date Width | This is the width of the data date line. |
| Background Colour | This is the background colour of the Gantt chart. |
| Text Colour | This is the colour for the text. |
| Header Colour | This is the colour of the header. |
| Header Line Colour | This is the colour of the lines in the header. |
| Highlight Colour | This is the colour of the highlight (blended with the background). |
| Activity Bar Outline Colour | This is the colour of the outline for activities. |
| Non-Critical Relationship Colour | This is the colour of non-critical relationships (i.e. those that do not drive). |
| Critical Relationship Colour | This is the colour of critical relationships (i.e. those that do drive). |
| Object Shadow Colour | This is the colour of the shadows of the activities. |
| WBS Divider Colour | This is the colour of the line that divides WBS sections. |
| Show WBS Colour on Gantt Chart | This is a boolean options to show the WBS level colouring in Gantt chart. |
| Year Divider Colour | This is the colour of the year line. |
| Year Divider Width | This is the width of the year dividing line. |
| Quarter Divider Colour | This is the colour of the quarter line. |
| Quarter Divider Width | This is the width of the quarter dividing line. |
| Month Divider Colour | This is the colour of the month line. |
| Month Divider Width | This is the width of the month dividing line. |
| Week Divider Colour | This is the colour of the week line. |
| Week Divider Width | This is the width of the week dividing line. |
| Relationship Limit for Activities | This is the maximum number of relationships to render for an activity. |
| Gantt Chart Bar Round in Pixels | This options controls the radius of the rounding of the activity bars in the Gantt chart. |
| Gantt Chart Bar Margin | This options controls the margin above and below the activity bars for a single line in the Gantt chart. |
| Gantt Chart Bar Overlap | This options controls the overlap between the activity bars and their baseline bars. |
| Gantt Chart Primary Baseline Colour | This is the colour of the primary baseline when shown in the Gantt chart. |
| Gantt Chart Secondary Baseline Colour | This is the colour of the secondary baseline when shown in the Gantt chart. |
| Gantt Chart Tertiary Baseline Colour | This is the colour of the tertiary baseline when shown in the Gantt chart. |


## Calendar

| Option | Description |
| --- | --- |
| Hour in a Day | This is the number of hour in a day - used for old Primavera projects (\<V7) which do not export scheduling information. |
| Hours in a Week | This is the number of hour in a week - used for old Primavera projects (\<V7) which do not export scheduling information. |
| Hours in a Month | This is the number of hour in a month - used for old Primavera projects (\<V7) which do not export scheduling information. |
| Hour in a Year | This is the number of hour in a year - used for old Primavera projects (\<V7) which do not export scheduling information. |
| Strikeout Colour for Dates in the Past | This is the colour of the diagonal line shown across dates that are in the past. |
| Show diagonal strikeout in the calendar for days in the past | This is a boolean option to enable the above diagonal line. |
| Colour for Marking Global Exceptions | This is the colour of the global (G) exception mark in a cell. |
| Colour for Marking Exceptions | This is the colour of the exception (E) mark in a cell. |
| Show duration for each Working Day | This options will show the number of hours in a given day in the bottom right of the cell. |
| Colour for Hours shown for each Work Day | This is the colour for the above number of hours in a day. |
| Colour for standard Non-Working Day Background | This is the background colour for standard non-working days (defined by the working week in the calendar). |
| Colour for exception Non-Working Day Background | This is the background colour for the non-working days defined by exceptions in the calendar. |
| Display Calendar Exceptions in the Shifts panel | This is a boolean options to show the exception list in the shift right hand panel of the calendar (this is disabled by default as large calendars can take time to render). |
| Year Header Colour | This option determines the colour of the year header within the calendar (as we now show multiple years in the calendar view). |
| Export to Excel Frame Colour | This options controls the colour of the frame around the calendar when exported to Excel. |
| Export to Excel Standard Non-Working Colour | This options controls the colour of the Standard Non-Working days when exported to Excel. |
| Export to Excel Non-Working Exception Colour | This options controls the colour of the Non-Working days when exported to Excel. |
| Export to Excel Working Exception Colour | This options controls the colour of the Exceptions when exported to Excel. |
| RAW Calendar Date Format | This options control the date format of the dates shown in the [RAW calendar](<RAWXERCalendars.md>) view. |


## Scheduling Options

| Option | Description |
| --- | --- |
| Relationship Calendar Type | This option only applies to old Primavera projects (\<V7) that do not export scheduling information. |


## Relationships

These options apply to the relationship sub-views of the [Activities by WBS](<ActivitiesByWBS.md>) view.

| Option | Description |
| --- | --- |
| Driving Relationship Font Colour | This is the colour of the font of a driving relationship. |
| Driving Relationship Background Colour | This is the colour of the background of a driving relationship. |
| Show Driving Relationships as Bold | This determines if the driving relationship font is shown bold. |
| Show Driving Relationships as Italic | This determines if the driving relationship font is shown italicised. |
| Show Driving Relationships as Underlined | This determines if the driving relationship font is shown underlined. |
| Show Driving Relationships as Struck Out | This determines if the driving relationship font is shown struck out. |


## Schedule Integrity Report Options

These options apply to the [Schedule Integrity Report](<ScheduleIntegrityReport.md>) view.

| Option | Description |
| --- | --- |
| Lower Percent Threshold (as a percentage) | This options controls the lower overall threshold (as a percentage) of the overall percentage outcome of the [Schedule Integrity Report](<ScheduleIntegrityReport.md>). |
| Upper Percent Threshold (as a percentage) | This options controls the upper overall threshold (as a percentage) of the overall percentage outcome of the [Schedule Integrity Report](<ScheduleIntegrityReport.md>). |
| Resource Date Type | This can be one of the following 2 options: Date and Time - the default and will check both the date and time when matching resources to activities; Date ONLY - this will only check the dates of the resources and activities. |
| Resource Date Mode | This can be one of the following 2 options: Match Activity Dates - this will check that resource dates match the activity dates; Within Activity Dates - this will check that the resource dates are within the activity dates. |


## Referential Integrity Check Options

These options apply to the [Referential Integrity Check](<XERReferentialIntegrityCheck.md>) view.

| Option | Description |
| --- | --- |
| Extended Characters to Flag as Errors during Import | This options allows you to provide a list of extended or Unicode characters that can cause issues with the import of XERws into Primavera. These characters, if found, will flag as errors in the [Referential Integrity Report](<XERReferentialIntegrityCheck.md>). |


## Layouts

These options apply to all views that support [Layouts](<LayoutCommands.md>).

| Option | Description |
| --- | --- |
| Prompt to Save Changed Layouts | This options allows you to enabled or disable the prompting to save layouts when closing views in the application. |


## Miscellaneous

These options apply to various views.

| Option | Description |
| --- | --- |
| Hide Empty WBS Elements (requires some views to be re-opened) | This option controls the visibility of empty WBS elements in the Activities by WBS view. |
| Show Activity Code Values as | This options allows you to control the output of Activity Codes in the various views. Be default you will see just the Code Value, however you can show the Name or the Value and the Name. |



***
_Created with the Personal Edition of HelpNDoc: [Maximize Your Documentation Capabilities with HelpNDoc's User-Friendly UI](<https://www.helpndoc.com/feature-tour/stunning-user-interface/>)_

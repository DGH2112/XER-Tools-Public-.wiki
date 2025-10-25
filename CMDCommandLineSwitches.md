# CMD Command Line Switches

The command-line interface for XER Tools supports a number command line argument as follows (Note: these arguments can be in any order):

| Switch | Behaviour |
| --- | --- |
| /OUTPUTDIR:Drive:\\Path\\ | This which requires the following colon and than a valid path to a direction. The tells XERTools to output all files to the given folder and not overwrite / rename the existing files (used mainly during debugging). |
| /RESCAL:ResourceCalendarName | All the text after the colon is consider part of the calendar name. If there are spaces in the calendar name, you must enclose the whole parameter in double quotes. Note: This switch along will not change the calendars, you must also specify the SetResourceCalendar option in the options table.&nbsp; |
| /XERVERNUM:P6VersionNumber | This option will update the XER version number to any valid Primavera version number of the format #.# where # is a valid whole number. |
| /TABLENAME\[ValueList\] | TABLENAME must be one of the following table names: ACCOUNT; ACTVTYPE; CALENDAR; COSTTYPE; DOCCATG; DOCSTAT; FUNDSRC; MEMOTYPE; OPTIONS - The values within the square brackets must be one of the following: SetResourceCalendar - you must also provide a RESCAL when using this switch; RemoveExpenses; RemoveWPSAndDocs; RemoveThresholds; RemoveIssues; RemoveRisks; RemoveActivitySteps; RemoveWBSMilestones; PCATTYPE; PHASE; RAWXERTABLES - The values within the square brackets must be a valid XER data table; RCATTYPE; RISKTYPE; ROLES; RSRC; RSRCCURVDATA; UDFTYPE. The values within the square brackets should be a comma separated list of names associated with the given table. If there are spaces within the values the whole parameter must be enclosed in double quotes. If the list is empty, i.e. /TableName\[\], then all values will be assumed, i.e. a complete clean of that table (this does not apply to the RAWXERTABLES table name). |
| /TABLENAME:FileName | The filename after the colon should contain a simple list of values=, one per line, to be processed. If the filename has spaces in its name or path, then the parameter needs to be enclosed in double quotes. |
| /STRICTMODE:FileName | The filename after the colon should be an INI file with section named after tables and Key=Value pairs for each item to be retained where the Key is the hierarchical name path and Value if the simple non-hierarchical name. An alternate name can be defined as the Value to rename the item. See the main help topic for the [Cleaning Wizard](<CleaningWizard.md>) for more details |
| Drive:\\Path\\Filename.Ext | Filename should be enclosed in double quote if they contain spaces and should not be preceded by any switch operators (/ or -). |



***
_Created with the Personal Edition of HelpNDoc: [Effortlessly upgrade your WinHelp HLP help files to CHM with HelpNDoc](<https://www.helpndoc.com/step-by-step-guides/how-to-convert-a-hlp-winhelp-help-file-to-a-chm-html-help-help-file/>)_

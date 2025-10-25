# GUI Command-Line Switches

The main Graphic User Interface (GUI) for XER Tools supports a number command line argument as follows (Note: these arguments can be in any order):

| Switch | Behaviour |
| --- | --- |
| /OUTPUTDIR:Drive:\\Path\\ | This which requires the following colon and than a valid path to a direction. The tells XERTools to output all files to the given folder and not overwrite / rename the existing files (used mainly during debugging). |
| /OPEN | This is the default action for files opened from the command line and simply tells XER Tools top open the file and do nothing else. This will affect all files specified on the command line after this point until another action is specified. |
| /DATA | This action opens the following XER File and simply tells XER Tools to display the [Activities by WBS](<ActivitiesByWBS.md>) view. This will affect all files specified on the command line after this point until another action is specified. |
| /ACTIVITIES | This action opens the following XER File and simply tells XER Tools to display the [Activities](<Activities.md>) view. This will affect all files specified on the command line after this point until another action is specified. |
| /RELATIONSHIPS | This action opens the following XER File and simply tells XER Tools to display the [Relationships](<Relationships.md>) view. This will affect all files specified on the command line after this point until another action is specified. |
| /INTEGRITYRPT | This action opens the following XER File and simply tells XER Tools to display the [Integrity Report](<ScheduleIntegrityReport.md>) view. This will affect all files specified on the command line after this point until another action is specified. |
| /TEXT | This action opens the following XER File and simply tells XER Tools to display the [RAW Text](<RAWXERText.md>) tool. This will affect all files specified on the command line after this point until another action is specified. |
| /TABLES | This action opens the following XER File and simply tells XER Tools to display the [RAW Tables](<RAWXERTables.md>) tool. This will affect all files specified on the command line after this point until another action is specified. |
| /INTEGRITY | This action opens the following XER File and simply tells XER Tools to display the [Integrity Check](<XERReferentialIntegrityCheck.md>) tool. This will affect all files specified on the command line after this point until another action is specified. |
| /CLEAN | This action opens the following XER File and simply tells XER Tools to display the [Clean Wizard](<CleaningWizard.md>) tool. This will affect all files specified on the command line after this point until another action is specified. |
| Drive:\\Path\\Filename.Ext | Filename should be enclosed in double quote if they contain spaces and should not be preceded by any switch operators (/ or-). |



***
_Created with the Personal Edition of HelpNDoc: [Easily create iPhone documentation](<https://www.helpndoc.com/feature-tour/iphone-website-generation>)_

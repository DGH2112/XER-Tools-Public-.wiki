# Version 2.2b

Version 2.2b has the following bug fixes and enhancements:

## Bugs

* Fixed an issue with the WBS not being created correctly in some circumstances;
* Fixed issues with outputting errors instead of warning during the referential integrity checks;
* Fixed an issue with writing an XER as UTF8 instead of ANSI encoding when saving directly to a ZIP file;
* Reviewed and identified a potential bug/fix for a corner case of incorrect float calculations when dealing with changing calendars;
* Fixed a bug in the checking of a calendar definition when inserting a resource calendar during cleaning;
* Fixed issues with duplicate calendar Exceptions causing a catastrophic failure the loading of an XER;
* Fixed an issue with calculating relationship float between activities with different calendars;
* Fixed an issue with the Gantt chart views not re-calculating the row height when opening a new layout;
* Overhauled the calculation of the Driving Status to fix issues with activities on the data date and slow performance;
* Fixed incorrect XLS export fields;
* Fixed an issue with Collapse To not working in the Path To view;
* Fixed a long standing issue with Activity Codes which have a hierarchy being flattened when being demoted to Project Specific codes;
* Fixed a crash in Data Mining when a selected field no longer exists in a searched XER;
* Fixed issues with opening long filenames (greater than 260 characters, MAX\_PATH);
* Fixed issue with changing the Main Column and the header check boxes not following;
* Fixed issue with the dynamic column list jumping to the top on first selection;
* Fixed issues with old P6 calendars with no CalendarData section;
* Fixed issues with rendering long lines in Excel if the number of activities being output is very large.

## Enhancements

* Ensured the Project Filters in views are sorted;
* Added a simple extension to the [Regular Expressions](<RegularExpressions>) which allows you to use the "\&" sign to mimic AND to compliment the "\|" which implements an OR;
* Implemented some additional [Options](<Options#\_Schedule\_Integrity\_Report\_Options>) for the Checking of Resource Dates with with respect to Activity Dates (check dates only or dates and time and within the activities date or match activity dates);
* Added an enhancement to only show fully visible columns when exports activity data to Excel with a Gantt Chart;
* Added a NOT operator (\!) to the [Regular Expressions](<RegularExpressions>);
* Updated this HelpNDoc output to include markdown which now appears in the [On-Line Wiki](<https://github.com/DGH2112/XER-Tools-Public-/wiki> "target=\"\_blank\"").

***
_Created with the Personal Edition of HelpNDoc: [Elevate Your CHM Help Files with HelpNDoc's Advanced Customization Options](<https://www.helpndoc.com/feature-tour/create-chm-help-files/>)_

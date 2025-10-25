# Version 2.1

Version 2.1 has the following bug fixes and improvements:

## Improvements

* There are now 32-bit and 64-bit versions of XER Tools. The 32-bit version has been made large memory address aware so that is can address 3GB of memory (but due to fragmentation you will not necessarily be able to use all of that).
* There is a new table view for Calendars which shows a year at a time;
* There is a new Layout system for most of the views which allows you to create, save and reload layouts of the columns along with filter, sorting, etc;
* XER Tools now contains a CPM analysis engine which provide additional schedule related information:

  * Driving Status - this provides information on what is driving the activity to its current position in the programme;
  * Relationship Float - This calculates the float on the relationship between the activities;
  * Relationship Driving - This states whether the relationship is driving successor activities;
  * Relationship Driving Date - This date is the predecessor relationship date plus any lag on the activity;
  * At Completion Dates - a calculated field for the overall durations during progress.

* Added options for customising the Gantt Chart
* Add a start-up splash screen;
* Improved exporting to Excel performance;
* Separated Annotation actions;
* Added options for separate output formats for export to Excel and the Clipboard;
* Added late dates to the WBS level;
* Added an Annotations Manager;
* Added a Report Manager for reports and layouts;
* Added the ability to clean external and internal project relationships;
* Added the ability to remove redundant WBS elements during cleaning;
* Added the ability to select a contiguous range of cells in a view and copy this to the clipboard;
* Updated the columns editor to split selected columns from a full columns list;
* Added new schedule integrity checks for:

  * Long durations;
  * Constraints that override actuals;
  * Expected Finishes that override actuals;
  * Split internal and external relationships;

* Added a Quick Path action to the Activities by WBS view to show what drives an activity.

## Bugs

* Fixed recent files not handling actions;
* Fixed XLS output names when Exporting to Excel;
* Added a conversion for Day Light Saving / Time Zone when checking files for backup;
* Fixed text filtering in the RAW Table view;
* Added the missing Project ID to the Activity Codes page.

## 
***
_Created with the Personal Edition of HelpNDoc: [Effortlessly Support Your Windows Applications with HelpNDoc's CHM Generation](<https://www.helpndoc.com/feature-tour/create-chm-help-files/>)_

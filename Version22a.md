# Version 2.2a

Version 2.2a has the following bug fixes and enhancements:

## Bugs

* Fixed issue with changing Data Mining Options filters which caused Access Violations;
* Fixed the Data Mining Configuration form text alignment;
* Fixed potential indexing issue with applying the command line parameters;
* Fixed issue with Filename output in the Data Mining output;
* Fixed issues with finding the most critical Target path;
* Changed the behaviour of rendering Path To so that changing a visual parameter doesn't force a recalculation of the paths, just a re-rendering;
* Fixed secondary dependency issues with TASKRSRC and TRSRCFIN during cleaning;
* Fixed issue with relationships being drawn to and from collapsed nodes;
* Fixed updating Gantt chart limits when baselines change in Path To;
* Fixed updating Gantt chart limits when baselines change in Activities by WBS;
* Fixed AV when undocking an XER file from LMDDock with the Path To view visible.

## Enhancements

* Output the Target float while calculating;
* Improved the information shown in the Activity ID Hint (Path To) to make it easier to understand the driving activities;
* Improved the Driving Status field with Constraint Types and Dates;
* Added a new option to lengthen the hint hide pause time;
* Ensured negative float is also marked in red (Path To);
* Improved the Driven By output;
* Updated the Excel Gantt Comments to include Driving Status;
* Ensured all baselines in the Configuration dialogue are sorted alphanumerically.

***
_Created with the Personal Edition of HelpNDoc: [Elevate Your Documentation with HelpNDoc's Project Analyzer Features](<https://www.helpndoc.com/feature-tour/advanced-project-analyzer/>)_

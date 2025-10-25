# Baselines Commands

![Image](<lib/Baseline Commands.png>)Baselines in XER Tools work a little differently from perhaps other system in that you need to add to XER Tools a list of baseline XER files from which you can choose a baseline (data from an XER file) and then configure one or more of three baselines, Primary, Secondary and/or Tertiary.

&nbsp;

Although XER Tools has a list of baseline XER files, it does not load the baseline data, and therefore consume memory for that data, until the baseline is required by another loaded XER file, thus you can have many baselines in the list, XER Tools will not load any of them until required. Further, XER Tools will only load the minimum amount of activity data required for baselines purposes and baselines can be separate between multiple XER files.

![Image](<lib/NewItem 19.png>)

Please see one of the following topics for more details on how to view, add, delete and configure baselines.

* [Show Baseline XER Files](<ShowBaselineXERFiles.md>);
* [Add Baseline XER File](<AddBaselineXERFile.md>);
* [Delete Baseline XER File](<DeleteBaselineXERFile.md>);
* [Configure Project Baselines](<ConfigureProjectBaselines.md>).

## Additional Data Fields

With the introduction of baselines, there are the following additional fields for each set of baselines:

| Field Name | Description |
| --- | --- |
| Start Date | This is the Start Date (hybrid of early start and actual start) of the baseline activity. |
| Finish Date | This is the Finish Date (hybrid of early start and actual start) of the baseline activity. |
| Duration | This is the Duration (on the activity calendar) between the above Start and Finish dates. |
| Start Date Variance | This is the variance between the current XER activity Start Date and the above baseline Start Date measure on the current activity's calendar. |
| Finish Date Variance | This is the variance between the current XER activity Finish Date and the above baseline Finish Date measure on the current activity's calendar. |
| Duration Variance | This is the variance between the current XER activity Duration and the above baseline Duration measure on the current activity's calendar. |
| Variance Status | This is a textual representation of the variance between the current XER activity and the baseline activity. |



***
_Created with the Personal Edition of HelpNDoc: [Effortlessly create a professional-quality documentation website with HelpNDoc](<https://www.helpndoc.com/feature-tour/produce-html-websites/>)_

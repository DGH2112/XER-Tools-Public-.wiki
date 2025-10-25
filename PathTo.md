# Path To

The purpose of Path To is to provide a focused view for examining the driving paths to a selection of activities in you programme in a WBS based layout. Please see the sections below to understand the various options and the layout of the resulting paths.

## Options

When you invoke the Path To option, you will be presented with a dialogue that contains 3 pages of configuration information. At its simplest, Path To only needs you to select one or more activities from a list of Activities on the first page in order to produce an output.

Note: The Path To options dialogue supports Profiles so that you can setup different profiles for ether different projects or different purposes.

### Activity IDs

This page of the options dialogue is required for all Path To outputs. The page allows you to display a list of activity in your XER based on [Regular Expression](<RegularExpressions.md>) pattern matching. Only the checked items in the list will be displayed in the resulting Path To output.

![Image](<lib/Analysis Path To Options 1.png>)

Note: the [Regular Expression](<RegularExpressions.md>) will match against both Activity ID and Activity Name.

## Target IDs

If this page of the options dialogue is enabled via the check box in the image below, then the behaviour of the Path To view will change. The purpose of the Target IDs is to allow you to test whether there is a path between the Activity IDs above and a preceding Activity selected in the Target ID list. Path To will search all the available paths between the various activities and return the most critical (path with the least amount of relationship float).

![Image](<lib/Analysis Path To Options 2.png>)

Similar to the Activity IDs page, the list of Activity IDs displayed are based on the [Regular Expression](<RegularExpressions.md>) filter provided.

### Path Widths

Path Widths only apply to driving critical paths and will not have an effect if you are searching for paths between activities and Target IDs.

This page of the options dialogue allows you to widen the search criteria for the driving paths so that you can see sub or near-critical paths. A Path Width item can be either a full or partial Activity ID including a [Regular Expression](<RegularExpressions.md>) to allow you to match multiple activities. The width of the path can be specified in any time of the standard units.

![Image](<lib/Analysis Path To Options 3.png>)

Use the Add, Edit and Delete buttons to manage the list of activity IDs and their widths. Note: Only the check items will be consider when examining the driving paths.

The time scale for the path widths is control but the "Hour In #####" [Options](<Options.md#\_Calendar>) and is measures on a 7 day calendar without any holidays. This is because these durations are not associated with a specific activity so need to use alternative calendar data.

## Results

Once you confirm the above options dialogue the below Path To view will appear. The path is output in a WBS style (see Top Controls below) so that you see a driving path in the bottom right to top left style output broken optionally down by WBS. Note: I say WBS style output as the same WBS element can occur multiple times if activities in the path jump between the same WBS elements.

### Top Controls

The control at the top of the view allow you to select which paths you want to view a long with a few control that affect the output as follows:

* Filter - This drop down control allows you to filter the list of paths based on Project. This can make large complex projects easier to navigate;
* Path - This drop down allows you to change the path you want to examine in the view;
* WBS Depth - This option allows you to limit the depth of the WBS rendered when displaying the output path. This can make the output clearer when you have projects with very deep Work Breakdown Structures;
* Gantt Start Date- This option allows you to define the start date of the Gantt Chart when displaying the paths. It can be either a date or an expression based on one of the below macros followed by a plus or minus sign a numeric value and a time unit:

  * DD - Data Date of the project;
  * PS - Path Start, the earliest date for all the activities in the path being displayed;
  * PF - Path Finish, the latest date for all the activities in the path being displayed;

* Gantt Finish Date - This option allows you to define the finish date of the Gantt Chart when displaying the paths. It can be either a date or an expression based on one of the above macros followed by a plus or minus sign a numeric value and a time unit;

### Driving Paths

The results are output to a view similar to the [Activities by WBS](<ActivitiesByWBS.md>) view where you can filter the output and change the layout of columns being shown.

![Image](<lib/Analysis Path To Results.png>)

### Custom Hints for Activity ID

There is also an updated custom hints when you hover over the Activity ID of an item in the path which shows you the Activity ID, Predecessors, Successors and the Driving Status. The relationships are coloured as follows:

* Red - Critical Driving Relationship;
* Black - Non-Critical Relationship in the Path To output;
* Gray - Non-Critical Relationship from the larger programme not shown in the Path To output.

***
_Created with the Personal Edition of HelpNDoc: [Easy CHM and documentation editor](<https://www.helpndoc.com>)_

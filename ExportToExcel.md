# Export To Excel

This command (when available) allows you to export the view's data to Excel.

![Image](<lib/Tools Export to Excel.png>)

There are a number of options that can control the behaviour as follows (note: not all of these options may be visible depending upon the information being exported):

## Data Scope

| Option | Description |
| --- | --- |
| Export All Records | This option will output all rows of data regardless of whether they are filtered or not. |
| Export Selected Data | This option will output only those records that are selected in the table view. |
| Export Collapsed Data | This option will output all collapsed but visible data in the table view. |


## Data Formatting

| Option | Description |
| --- | --- |
| Add an Auto-Filter to the results | This option adds auto-filter drop downs to the field headings. |
| Auto-Fit the contents | This option expands the width of the columns of data to show all the information. |
| Format the Field Headings in Bold | This option formats the column headers in Bold text. |
| Freeze Panes | This option adds a freeze pane to the Excel worksheet. |
| Indent for Work Breakdown Structure / Data Hierarchy | This option ensures that hierarchical data is indented. |
| Outline the Work Breakdown Structure / Data Hierarchy | This option adds the Excel outline tree structure to the left of the spreadsheet. |
| Format Work Breakdown Structure / Data Hierarchy | This option colours the hierarchical data in a similar manner to the WBS structure. |
| Format the Header of the Data Output | This options will format the header of the data to provide a more presentable look. Note: this is mutually exclusive to the below Excel Table option. |
| Apply a border to the exterior of the data | This options will format the exterior border around the data to provide a more presentable look. Note: this is mutually exclusive to the below Excel Table option. |
| Apply a border to the interior of the data | This options will format the interior border within the data to provide a more presentable look. Note: this is mutually exclusive to the below Excel Table option. |
| Place the Exported Data into an Excel Table | This option will place the outputted data into a Excel Table. Note: this is mutually exclusive with the above 3 formatting options. |


## Page Setup

| Option | Description |
| --- | --- |
| Add Header for Printing | This option adds a header to the Excel output sheet which contains the path and filename on the left and the tab name on the right. |
| Add Footer for Printing | This option adds a footer to the Excel output sheet which contains the print date and time on the left, the XER Tools version in the middle and the page number on the right. |
| Set the Paper Size for Printing | This option allows you to set the page size of the output sheet. Note: this can fail if you select an Excel paper size that is not supported by your default printer. |
| Set the Paper Orientation for Printing | This option allows you to set the page orientation of the printed page. |
| Worksheet Zoom Factor | This options allows you to set the zoom factor of the output worksheet. |


## Gantt Chart

These options are only available on some views.

| Option | Description |
| --- | --- |
| Render the Gantt Chart | For those views that support outputting a Gantt Chart ([Activities by WBS](<ActivitiesByWBS.md>) and [Path To](<PathTo.md>)), this option allows you to control whether the Gantt Chart is output with the data. |
| Specify the Gantt Chart Start Date | This specifies the Start Date of the Gantt Chart. This can be an absolute date or an expression based on one of the following macros followed optionally by a plus or minus sign followed by a time value as a whole number and a time unit (h, d, m, w or y): PS - Project Finish; DD - Data Date; PF - Project Finish. |
| Specify the Gantt Chart Finish Date | Similar to above, this specifies the Finish Date of the Gantt Chart. |
| Specify the width of the Gantt Chart | This options specifies the width of the Chart Chart in Excel units. |


## Miscellaneous

| Option | Description |
| --- | --- |
| Export Primavera XLS Field Names | This option allows you to export the additional Primavera XLS field name header to the worksheet data so it can be imported into Primavera. |


## Worksheet Name

This allows you to edit the name of the worksheet when the sheet is created.

## Worksheet Insert Position

These radio buttons allow you to controls where the exported data is inserted into the existing workbook.

***
_Created with the Personal Edition of HelpNDoc: [Effortlessly Spot and Fix Problems in Your Documentation with HelpNDoc's Project Analyzer](<https://www.helpndoc.com/feature-tour/advanced-project-analyzer/>)_

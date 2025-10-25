# Activities By WBS

This view is very similar to the activity view in Primavera with the top half of the screen containing activity information in a Work Breakdown Structure with a Gantt Chart on the right and details of the selected activity at the bottom in a tabbed area.

![Image](<lib/Table Activities by WBS.png>)

The tabulated activity information can be configured using the [Columns](<Columns.md>) command which allows you to show general activities fields, activity codes and user-defined fields.

You can filter the list by clicking on the funnel icon in the column header and defining a [Filter](<Filters.md>). You can also sort the data by clicking on the column header, first in ascending order and secondary in descending order.

The activity details are broken down into a number of tab similar to Primavera as follows:

## General

This tab of the details area contains the basic information about the selected activity.

![Table Activities by WBS General](<lib/Table Activities By WBS General.png>)

### Configuration Values

The configuration values contain activity information that governs the behaviour of the activity along with information that describes the activity.

### Dates

The dates area contains all the dates associated with the selected activity.

### Duration and Float

The durations and float area contains all the durations and floats associated with the selected activity.

### Quantities

The quantities area contains all the quantities associated with the selected activity.

## Relationships

This tab displays both the predecessor and the successor relationships for the selected activity. You can navigate to the predecessor or successor by double clicking on the activity. You can use the [Columns](<Columns.md>) command with the grid view selected to change the fields that are visible in the grids.

![Table Activities by WBS Relationships](<lib/Table Activities By WBS Relationships.png>)

## Predecessors

This tab displays the predecessor relationships for the selected activity. You can navigate to the predecessor by double clicking on the activity. You can use the [Columns](<Columns.md>) command with the grid view selected to change the fields that are visible in the grid.

All relationship related sub-view now support extra fields of data that can tell you whether the relationship is driving (default highlighted in light-yellow) and the amount of relationship float. The highlighting can be configured in the [Options](<Options.md>) dialogue.

![Table Activities by WBS Preds](<lib/Table Activities By WBS Preds.png>)

## Successors

This tab displays the successor relationships for the selected activity. You can navigate to the successor by double clicking on the activity. You can use the [Columns](<Columns.md>) command with the grid view selected to change the fields that are visible in the grid.

![Table Activities by WBS Succs](<lib/Table Activities By WBS Succs.png>)

## Activity Codes

This tab displays all the Project, EPS and Global activity codes associated with the selected activity.

![Table Activities by WBS ActV Codes](<lib/Table Activities By WBS ActV Codes.png>)

## User-Defined Fields

This tab display all the user-defined field assignments associated with the selected activity.

![Table Activities by WBS UDFs](<lib/Table Activities By WBS UDFs.png>)

## Notes

This tab display any notebook items that are associated with the selected activity.

![Table Activities by WBS Notes](<lib/Table Activities By WBS Notes.png>)

## Roles and Resources

This tab displays the roles and / or resources associated with the selected activity.

This view now supports an extended list of data which can be configured with the [Column](<Columns.md>) editor.

![Table Activities by WBS Resources](<lib/Table Activities By WBS Resources.png>)

## Gantt Chart

The Gantt chart shows a bar chart of the visible activities in the table on the left hand side of the view. Baselines are now available and you can configure and show up to 3 separate baselines in the Gantt Chart area. You can select activities in the Gantt Chart and they will be selected in the table view. You can also move and zoom the time scale with the mouse in a similar manner to Primavera: clicking and dragging the top of the time scale moves it and clicking and dragging the bottom of the time scale zooms it (drag to the right zooms in and drag to the left zooms out).

The colours of the activities reflect there status and float as follows (this is now configurable using the [Options](<Options.md>) dialogue):

| Colour | Status |
| --- | --- |
| Blue | This represents the actualised portion of either an activity, a summary or the summary of a WBS level. |
| Fuchsia | This represents a forecast WBS Summary or Level of Effort activity. |
| Dark Red | This represents an activity which is super-critical (has negative float). |
| Red | This represents an activity which has less than 10 days total float. |
| Amber | This represents an activity which has less than 20 days total float. |
| Dark Green | This represents an activity which has less than 50 days total float. |
| Green | This represents an activity which has greater than 50 days total float. |
| Yellow | This represents an activity which has missing predecessor or successor links. |
| Olive | This represents an activity which has an unknown status. This can happen when a programme is exported for another planning package and it has not output all the relevant scheduling information. |
| Light Blue | Floating Activities - These are activities that are not driven by the preceding logic but instead by things like calendars or constraints). |



***
_Created with the Personal Edition of HelpNDoc: [Effortlessly bring your documentation online with HelpNDoc](<https://www.helpndoc.com/feature-tour/produce-html-websites/>)_

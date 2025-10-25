# Columns

# Columns

This command is available for most of the tabulated views in the application.

![View Columns](<lib/View Columns.png>)

This dialogue allows you to configure the columns of data that are visible in the selected view.

This dialogue contains a list of all available fields that can be added to the view and that are not already in the view in the list on the left hand side. On the right hand side the dialogue shows which columns are visible in the view by the check mark next to them and the order in which they appear. You can rearrange the position of the columns by selecting one or more columns and use the arrow buttons at the bottom of the dialogue to move them up and down.

This dialogue has the following columns for configuring the selected view:

| **Field Name** | **Description** |
| --- | --- |
| Idx | This is a read-only index for the fields in the view. |
| Name | This is the name of the field of data in the view. |
| Width | This is the width of the field in the view. You can click on the number and edit the number or change the width of the field in the underlying view by clicking between the columns and moving the mouse. |
| Fixed | This is a binary toggle which signifies whether the field of data should remain fixed on the screen. This automatically moves the field to the top of the list as fixed fields can only be shown on the left. You can use the Ctrl+X keyboard shortcut to changes the selected fields. |
| Position | This is a read-only value the denotes the position of the field in the underlying view. By using the buttons at the bottom of the dialogue, you can change the field positions. |
| Main | This is a binary toggle which determines in which field the hierarchical tree show be shown. You can use the Ctrl+M keyboard shortcut to changes the selected fields. |
| Sort | This column determines if the view is sorted but the selected field. Sorting can be either ascending or descending. |
| Autosize | This is a binary toggle and determines which column in the underlying view will size itself to take up the remaining width of the underlying view. You can use the Ctrl+S keyboard shortcut to changes the selected fields. |
| Alignment | This is a toggle field which determines the alignment of the field data in the column. You can use the Ctrl+A keyboard shortcut to changes the selected fields. |


There are buttons at the bottom of the dialogue that allow you to changes the fields as follows:

| **Button** | **Action** |
| --- | --- |
| Top | This moves the selected items to the top of the list. Note: if the selected items are not fixed and there are fixed columns at the top of the list, then this action will only move the items to just below the fixed items. |
| Up | This moves the selected items up the list. Note: if the selected items are not fixed and there are fixed columns at the top of the list, then this action will not move the selected items above the fixed items. |
| Down | This moves the selected items down the list. Note: if the selected items are fixed, then this action will not move the selected items below the non-fixed items. |
| Bottom | This moves the selected items to the bottom of the list. Note: if the selected items are fixed, then this action will only move the items to just above the non-fixed items. |
| Filter | This button allows you to define a filter on the selected field. Using the option in this dialogue provides you with a mechanism to filter the view without having to necessarily display the column of data. |



***
_Created with the Personal Edition of HelpNDoc: [Simplify Your Help Documentation Process with a Help Authoring Tool](<https://www.helpauthoringsoftware.com/articles/what-is-a-help-authoring-tool/>)_

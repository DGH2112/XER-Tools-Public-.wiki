# Calendars

This table provides you with a yearly view of all the calendars defined within the XER.

![Image](<lib/Table Calendar.png>)

The view is split up into a number of areas as follows:

## Top

At the top of the view are controls for the following:

* Start Year - This edit control allow you to configure the starting point (in years) of the multi-year view;
* End Year - This edit control allows you to configure the end point (in years) of the multi-year view;
* Filter - This drop down allows you to filter the calendars available by Global, Resource and Project;
* Calendar - This drop down allow you to select the calendar you want to view based on the above filter.

## Centre

The centre area shows the calendar information for the selected year with days of the month going across the top and months of the years down the view. The date of the day within the month is shown in the cell along with the following information (some of this is optional):

| Attribute | Description |
| --- | --- |
| G | This denotes that there is a calendar exception in the base calendar. |
| E | This denotes that there is a calendar exception in the current calendar. |
| Hours | The small number in the bottom right corner of the calendar cells is the length in hours of the shift. This options is off by default but can be enabled in the [Options](<Options.md>) dialogue. |
| Diagonal Strike | This denotes that the date is in the past from the current day of viewing. |


Note: Exception in Primavera calendars can be both non-working time and working time depending upon the underlying base calendar and the current calendar's weekly shift pattern, i.e. if the shift pattern is a 5 day Monday to Friday working pattern, an exception during the week could be either a changing in working hours or a non-working day where as an exception at the weekend would be a working shift pattern.

## Bottom

At the bottom of the view are two edit boxes that contain the start and finish date of any range selected in the calendar view along with the number of hours, days, weeks, months and years between the dates. The selection can be made with the mouse by clicking and dragging or with the keyboard arrow keys and the shift key. You can also edit the dates and time manually and press Enter to evaluate the time span.

## Right Panel

This panel contains details about both the calendar as a whole and the currently selected dates as follows:

| Attribute | Description |
| --- | --- |
| Base Calendar | If the calendar selected to view is a project specific calendar then this shows the global calendar that the project calendar is based upon (i.e. inherits its working week and exceptions). |
| Shifts | This will show the shift pattern for the selected date in the calendar. |
| Work Week | This shows the shift patterns for the working week. |
| Hours per Time Period | This shows the number of hours that have been defined for the day, week, month and year time periods for the specific calendar. These are used to calculate the time periods when you select days, weeks, months or years as your duration value. |
| Exceptions | This is a list of all the exceptions in the calendar. Those without shift patterns are non-working time periods. This is not enabled as a default as this can slow down the rendering of the calendars when you are viewing calendars that have a lot of exceptions or many years. You can enable this in the [Options](<Options.md>) dialogue. |



***
_Created with the Personal Edition of HelpNDoc: [Converting Word Docs to eBooks Made Easy with HelpNDoc](<https://www.helpndoc.com/step-by-step-guides/how-to-convert-a-word-docx-file-to-an-epub-or-kindle-ebook/>)_

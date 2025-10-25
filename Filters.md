# Filters

Filters are available from most column heading by pressing the grey funnel image and one of the below dialogues will appear (similar to Excel filters). The filters work on a single field at a time however you can apply multiple filters in a view by adding filters to multiple columns.

## Text

The below dialogue will appear for all text fields and allows you to filter the text using either plain text or [Regular Expressions](<RegularExpressions.md>).

![Filter Text](<lib/Filter Text.png>)

The filtering by default is on plain text however you can use [Regular Expressions](<RegularExpressions.md>) which is a powerful text pattern matching language based on Perl 5. You select between the 2 modes using the radio button in the filter dialogue. You can also optional negate the filter if you want to exclude information from the view.

## Numbers and Dates

The below dialogue will appear for all numeric and date fields and allows you to filter the information using a number or different criteria as listed below.

* Equals - This will filter to records that exactly meet you value;
* Not Equals - This will filter to records that do not exactly meet you value;
* Greater Than - This will filter to records that are greater than BUT NOT equal to your value;
* Greater Than or Equals - This will filter to records that are greater than or equal to your value;
* Less Than - This will filter to records that are less than BUT NOT equal to your value;
* Less Than or Equals - This will filter to records that are less than or equal to your value;
* Between - This will filter for records that are between your lower and upper values inclusive of the limits;
* NULL Values - This will filter for record that have an empty value.

![Filter Value](<lib/Filter Value.png>)

## Formatting

Filtering now also supports filtering by the highlighted colour and / or the items Font Styles. So for instance, if you have reviewed some data and marked items as Okay, Check and Fix, you can then filter out the Okay items or just filter for the Check and Fix items in the list.

You can click these buttons with the mouse or press one of the following keyboard shortcuts:

| Shortcut | Format |
| --- | --- |
| CTRL+L | Clear |
| CTRL+O | Okay |
| CTRL+C | Check |
| CTRL+F | Fix |
| CTRL+B | Bold |
| CTRL+I | Italic |
| CTRL+U | Underline |
| CTRL+S | Strikeout |


## Clearing Filters

If you want to remove a filter from a column either open the filter dialogue and press Clear or use the [Clear Filter](<ClearFilter.md>) command from the Edit menu / toolbar.

***
_Created with the Personal Edition of HelpNDoc: [Bring your WinHelp HLP help files into the present with HelpNDoc's easy CHM conversion](<https://www.helpndoc.com/step-by-step-guides/how-to-convert-a-hlp-winhelp-help-file-to-a-chm-html-help-help-file/>)_

# Find

## Tables

### Text

Below is an image of the text find dialogue that is supported by most of the table views for text field. Searches are conducted on the selected column of data only and not across all information, so first select the column of data you wish to search before invoking this command. Searches will match partial results by default. If you want to match the whole information in a record's column then you will need to use [Regular Expressions](<RegularExpressions.md>).

![Edit Find Table Text](<lib/Edit Find.png>)

This dialogue has a number of options that control how searches are performed on tables as follows:

| Option | Description |
| --- | --- |
| Search Type | This option controls whether the search uses Plain Text or [Regular Expressions](<RegularExpressions.md>). When plain text is selected the literal non-case-sensitive text you type is searched for in the selected column. If [Regular Expressions](<RegularExpressions.md>) are selected, then you have control over defining a matching pattern during the search. Please refer to the [Regular Expressions](<RegularExpressions.md>) topic for more information. |
| Visibility | This option controls how information is searched for when you have applied [Filters](<Filters.md>) to a table of data. Visible Record will only search those records that are visible in the current [Filter](<Filters.md>) whereas All Records will search though all the data regardless of whether is it in the current [Filter](<Filters.md>) or not. |
| Scope | This option defines from which point the search is performed: Entire Scope will search from the first record onwards where as From Cursor will only search from the currently selected record. |
| Direction | This option controls the direction in which the search is conducted. |


### Values

The below image shows a slightly different dialogue that will appear then search for non-text values. This dialogue has similar options to that described above.

![Edit Find Table Value](<lib/Edit Find Value.png>)

This dialogue allows you to search for Whole numbers, Decimal numbers and Dates. There are a number of operators that work with these values and in some instances you need to provide a lower and upper value. The criteria operators are as follows:

| Criteria | Description |
| --- | --- |
| Equals | The criteria will match exactly the value against the data in the selected table column. Bare in mind that Dates from Primavera contain time therefore you will need to specify the time to match a date exactly. |
| Not Equals | This is the opposite to the above criteria. |
| Greater Than | This criteria will match any data value in the selected column that is greater than the value provided. |
| Greater Than or Equals | This criteria will match any data value in the selected column that is greater than or equals to the value provided. |
| Less Than | This criteria will match any data value in the selected column that is less than the value provided. |
| Less Than or Equals | This criteria will match any data value in the selected column that is less than or equal to the value provided. |
| Between | This criteria will match any data value in the selected column that is greater than or equal to the lower value and less than or equals to the upper value. |
| NULL | This criteria will match any absence of a data value (usually denoted with an empty cell in the table). |


## Text Editor

Below is an image of the find dialogue that is supported by the text view.

![Image](<lib/Edit Find RAW Text.png>)

This dialogue has a number of options that control how searches are performed on text as follows:

| Option | Description |
| --- | --- |
| Options | These options control how the search is undertaken as follows: Case sensitive: This matches your search criteria on a case-sensitive basis; Whole words only: This matches text at word boundaries like whitespace or punctuation marks; Regular Expressions: This option allows you to use pattern matching to search for text. Please refer to the [Regular Expressions](<RegularExpressions.md>) topic for more details. |
| Direction | This option controls whether the search goes forward from the start of the text or the current cursor position or backwards from the end of the text of the current cursor position. |
| Scope | This option determines whether the text searched for is in the whole file (Global) or in the selected text. |
| Origin | Finally, this option determines from where the search should start. |


This command can be invoked with the keyboard shortcuts *CTRL + F*.

***
_Created with the Personal Edition of HelpNDoc: [Effortlessly Create High-Quality Documentation with a Help Authoring Tool](<https://www.helpndoc.com/news-and-articles/2022-09-27-why-use-a-help-authoring-tool-instead-of-microsoft-word-to-produce-high-quality-documentation/>)_

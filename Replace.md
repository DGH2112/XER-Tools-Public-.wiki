# Replace

This command can be invoked by pressing the keyboard shortcut *CTRL + H*.

## Tables

Below is an image of the Replace dialogue. This is only available currently in the [RAW XER Tables](<RAWXERTables.md>) view.

![Edit Replace](<lib/Edit Replace Tables.png>)

This dialogue has all the same options as the [Find](<Find.md>) dialogue. Additionally, when using regular expressions, the replace text also supports regular expression group references like \\1 for the first group.

## Text

Below is an image of the Replace dialogue. This is only available currently in the [RAW XER Text](<RAWXERText.md>) view.

![Edit Replace](<lib/Edit Replace.png>)

This dialogue has a number of options that control how searches are performed on text as follows:

| Item | Description |
| --- | --- |
| Options | These options control how the search is undertaken as follows Case sensitive: This matches your search criteria on a case-sensitive basis; Whole words only: This matches text at word boundaries like whitespace or punctuation marks; Regular Expressions: This option allows you to use pattern matching to search for text. Please refer to the [Regular Expressions](<RegularExpressions.md>) topic for more details. Prompt for Replace: This options ensure you are prompted to replaced each instance of the text; |
| Direction | This option controls whether the search goes forward from the start of the text or the current cursor position or backwards from the end of the text of the current cursor position. |
| Scope | This option determines whether the text searched for is in the whole file (Global) or in the selected text. |
| Origin | Finally, this option determines from where the search should start. |



***
_Created with the Personal Edition of HelpNDoc: [Experience a User-Friendly Interface with HelpNDoc's Documentation Tool](<https://www.helpndoc.com/feature-tour/stunning-user-interface/>)_

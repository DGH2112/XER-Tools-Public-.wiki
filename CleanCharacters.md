# Clean Characters

This command allows you to replace or remove certain characters from the XER File. We have found that copy and pasting rich text (Word, HTML Emails, etc) into Primavera produces extended characters (like left and right handed single and double quotes) which have cause XERs to fail to be imported into Primavera because the underlying Oracle database would not accept them (usually because the language code pages of the source and destination databases were different).

So I created this additional cleaning command for allow you to see what characters are in the XER and optionally delete or replaced them with another character. To set this up, click o the Replace Option and select either an option or character from the drop down list.

![Image](<lib/Tools Clean Characters.png>)

Note: Be careful replacing some of the odd looking Extended Characters as these are used in BOMs (Byte Order Markers) for some of the rich text for notebook items and the like.

***
_Created with the Personal Edition of HelpNDoc: [Upgrade your help files and your workflow with HelpNDoc's WinHelp HLP to CHM conversion](<https://www.helpndoc.com/step-by-step-guides/how-to-convert-a-hlp-winhelp-help-file-to-a-chm-html-help-help-file/>)_

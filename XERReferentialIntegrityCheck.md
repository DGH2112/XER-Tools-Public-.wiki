# XER Referential Integrity Check

This command perform an relational data integrity check on the information in the XER file.

![Tools Integrity Check](<lib/Tools Integrity Check.png>)

The following referential integrity checks are now performed:

* Cross referencing of all primary/foreign key indexes in the file;
* Check on the length of text within a field against the maximum number of characters a field should be able to take. Note: this will warn for lengths over the maximum where double quotes are doubled in the text encoding;
* Checks for embedded control characters which can cause more modern version of Primavera to fail to import the XER.
* Check for embedded extended characters (also see [Clean Characters](<CleanCharacters.md>)) which have been know to cause import failures in Primavera when source and destination Oracle database do not have the same language settings.
* Checks for duplicate task codes (Activity IDs) within the XER as a whole (warnings) and within the same project (errors). These should not appear in Primavera however there are instances (read bug) where multiple-users can create a new takes at the same time and the auto-numbering of the task generates the same ID;
* Checks for null relationship lags and relationship types. Again, these should not appear however they sometimes do and it might be a glitch in the graphical linking of activities in Primavera;
* Comprehensive changed of all TASKACTV indexes to ensure that *act\_code\_id* belongs to the *actv\_code\_type\_id* specified (we've seem Primavera mess this up causing Primavera just stop importing an XER with no error messages. We have not found out why though).

***
_Created with the Personal Edition of HelpNDoc: [Free Web Help generator](<https://www.helpndoc.com>)_

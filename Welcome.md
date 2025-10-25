# Welcome

Welcome to XER Tools 2.2b, a replacement for the XER Cleaner with more functionality.

The first thing to note is that the application works a little differently than the cleaner.

When you first run XER Tools you will be presented with a window layout similar to the below.

![XER Tools](<lib/XERTools.png>)

The main window has 5 docking areas: top, left, bottom, right and in the centre. You can move the [Recent Files](<RecentFiles.md>) list and [Message Log](<MessageLog.md>) windows between the Top, Left, Right and Bottom areas only, with opened XER Files existing in the middle are which can be subdivided either horizontally or vertically so you can see more than one XER file at a time. The top, left, bottom and right areas allow you to pin or hide the contents of those windows (the position of the [Recent Files](<RecentFiles.md>) list and [Message Log](<MessageLog.md>) will be remembered for next time when the application closes).

XER files are opened in the central tabbed area with their names across the top of the central area and views into that XER are displayed across the bottom of the central area. Changes that you may make to the XER (cleaning, manual editing, etc) are not written back to the XER until you press [Save](<Save.md>) or [Close](<Close.md>) the file where you will be prompted to save those changes.

When XER Tools saves, it does not overwrite your existing file, instead it renames that existing file .X01 and saves your file to .XER so that you always have the original. If there is already an .X01 then this is renamed .X02, etc before saving so all files are preserved and not overwritten.

***
_Created with the Personal Edition of HelpNDoc: [Transform Your Help Documentation Process with a Help Authoring Tool](<https://www.helpndoc.com>)_

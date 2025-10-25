# Data Mining

The idea behind Data Mining is to provide the ability to search through activities in multiple XER files to allow you to see changes that might have happened or a period of time. The data mining is processed in a background thread so you can continue using XER Tools while it searches through the files.

## Options

The options for Data Mining are relatively simple. To start Data Mining you need to open an XER file. The reason for this is so the Data Mining can based the search on a template, i.e. an XER what has the fields (Activity Codes and User Defined Fields) which you may want to search for.

![Image](<lib/Tools Data Mining Options.png>)

The options for above first asks you to select the fields you want to search for within the XER files. You must also define at least 1 filter for the selected fields you have selected and this is to limit the number of activities searched through. You are then asked for the starting folder in which the search you start. Data Mining will recurse sub-folders in the selected folder. Then you can provide a file pattern ([Regular Expression](<RegularExpressions.md>)) to match files (you can leave this blank for all files. Finally, there is a drop down to set the limit of activities searched for. Note: you are not limited to the value of the drop down, so you can type your own value.

## Results

The result are output only where matches are found and are grouped by the XER file they were found in as below.

![Image](<lib/Tools Data Mining Results.png>)

***
_Created with the Personal Edition of HelpNDoc: [Revolutionize Your Documentation Output with HelpNDoc's Stunning User Interface](<https://www.helpndoc.com/feature-tour/stunning-user-interface/>)_

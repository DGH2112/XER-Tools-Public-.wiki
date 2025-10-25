# Cleaning Wizard

An updated interface that has been provided to easy the way for users to be lead through the process of cleaning an XER file. Currently there are 23 pages to the wizard as detailed below but be aware that if there is no information to process, say Project Codes, then that page will not appear while you progress through the wizard.

## Projects

This page of the wizard displays the projects that have been found in the XER file.

![Tools Cleaning Wizard Projects](<lib/Tools Cleaning Wizard Projects.png>)

You do not need to do anything with this page as it is there for information purposes only.

## Options

This page of the wizard provides the ability to set a number of global options for removing information from the XER file.

![Tools Cleaning Wizard General Options](<lib/Tools Cleaning Wizard General Options.png>)

Here you can select some of the general options as detailed below (Note: the numbers of options available have reduced and been replaced with pages in this wizard):

| Option | Description |
| --- | --- |
| Change all resource Calendars to the standard 24 calendar | This option adds a 24 hours resource calendar to the XER file and maps ALL resource to use this calendar. |
| Remove all expenses from the XER file | This option removes all WBS and Activities expenses from the XE file for all projects. |
| Remove all WPS and Documents from the XER | This option removes all WPS and Documents from the XER file for all projects. |
| Remove all Thresholds from the XER | This option removes all Thresholds from the XER file for all projects. |
| Remove all Issues from the XER | This option removes all Issues from the XER file for all projects. |
| Remove all Risks from the XER | This option removes all Risk from the XER file for all projects. |
| Remove all Activity Steps from the XER | This option removes all Activity Steps from the XER file for all projects. |
| Remove all WBS Milestone steps from the XER | This option removes all WBS Milestones from the XER file for all projects. |


At the bottom of this wizard page there is an edit box for specifying the name of the *Resource Calendar* that you want to assign to any resources in you XER. If you specify the name of an existing resource calendar in your system then that calendar will be used when the data is imported (but only of the calendar definition is exactly the same).

## Expense Categories

This page of the wizard will display a list of the Expenses Categories in the XER file that are used to categories any expenses in the projects (these are optional tags for expenses and will not always be present in the XER if the project has expenses).

![Tools Cleaning Wizard Expenses](<lib/Tools Cleaning Wizard Expenses.png>)

To remove the Expenses Categories from the XER file check the items in the list. This will remove the expenses category from the XER file and remove its association from the expenses entry but will not remove the expense themselves.

## WBS Categories

This page of the wizard will display a list of the WBS Categories in the XER file that are used to categories WBS elements in the projects (these are optional tags for WBS elements and will not always be present in the XER).

![Tools Cleaning Wizard WBS Categories](<lib/Tools Cleaning Wizard WBS Categories.png>)

To remove the WBS Categories from the XER file check the items in the list. This will remove the WBS category from the XER file and remove its association from any WBS element where is assigned but will not remove the WBS elements themselves.

## Document Categories

This page of the wizard will display a list of the Document Categories in the XER file that are used to categories documents associated with the projects (these are optional tags for documents and will not always be present in the XER).

![Tools Cleaning Wizard Document Categories](<lib/Tools Cleaning Wizard Document Categories.png>)

To remove the Document Categories from the XER file check the items in the list. This will remove the document category from the XER file and remove its association from any documents where is assigned but will not remove the documents themselves.

## Document Status

This page of the wizard will display a list of the Document Status in the XER file that are used to mark the status of documents associated with the projects (these are optional tags for documents and will not always be present in the XER).

![Tools Cleaning Wizard Document Status](<lib/Tools Cleaning Wizard Document Status.png>)

To remove the Document Status from the XER file check the items in the list. This will remove the document status from the XER file and remove its association from any documents where is assigned but will not remove the documents themselves.

## Risk Categories

This page of the wizard will display a hierarchical list of the Risk Categories in the XER file that are used to categories risks associated with the projects (these are optional tags for the project and will not always be present in the XER).

![Tools Cleaning Wizard Risk Categories](<lib/Tools Cleaning Wizard Risk Categories.png>)

To remove the Risk Category from the XER file check the items in the list (due to the hierarchical nature of the list all sub items of a checked categories will also be checked). This will remove the risk category from the XER file and remove its association from any documents where is assigned but will not remove the risks themselves.

## Notebook Topic

This page of the wizard will display a list of the Risk Categories in the XER file that are used to categories notebook entries with the activities, WBS elements, Projects and EPS nodes.

![Tools Cleaning Wizard Notebook Topics](<lib/Tools Cleaning Wizard Notebook Topics.png>)

The additional columns of information \[EPS\], \[Project\], \[WBS\] and \[Activity\] contain either "Y" for yes or "N" for no and define whether the notebook topic can be used for EPS, Project, WBS or Activity notes.

To remove the Notebook Topic from the XER file check the items in the list. This will remove the notebook topic from the XER file and remove ALL its associated notes from any activities, WBS elements, projects and EPS nodes where it is assigned.

## Units of Measure

This page of the wizard will display a list of the Units of Measure in the XER file that are used to denote the units of measure for resources associated with the projects (these are optional tags for the project and will not always be present in the XER).

![Tools Cleaning Wizard Units of Measure](<lib/Tools Cleaning Wizard Units Of Measure.png>)

To remove the Unit of Measure from the XER file check the items in the list. This will remove the unit of measure from the XER file and remove its associated from any resources where it is assigned.

## Resources

This page of the wizard will display a hierarchical list of the Resources in the XER file that are used assigned to activities and roles within the projects.

![Tools Cleaning Wizard Resources](<lib/Tools Cleaning Wizard Resources.png>)

To remove the Resource from the XER file check the items in the list (due to the hierarchical nature of the list all sub items of a checked categories will also be checked). This will remove the resource from the XER file and consequently the resource assignment will be removed. It will also remove its association from any roles where is assigned or its association as a primary resource for activities.

## Roles

This page of the wizard will display a hierarchical list of the Roles in the XER file that are used assigned to activities within the projects.

![Tools Cleaning Wizard Roles](<lib/Tools Cleaning Wizard Roles.png>)

To remove the Roles from the XER file check the items in the list (due to the hierarchical nature of the list all sub items of a checked categories will also be checked). This will remove the role from the XER file and consequently the role assignment will be removed. It will also remove its association from any resources where it is assigned.

## Resource Codes

This page of the wizard will display a list of the Resource Codes in the XER file that are used to categories resources associated with the projects (these are optional tags for the project and will not always be present in the XER).

![Tools Cleaning Wizard Resource Codes](<lib/Tools Cleaning Wizard Resource Codes.png>)

To remove the Resource Codes from the XER file check the items in the list. This will remove the resource code from the XER file and remove its association from any resources where it is assigned but will not remove the resources themselves.

## Project Codes

This page of the wizard will display a list of the Project Codes in the XER file that are used to categories projects (these are optional tags for the project and will not always be present in the XER).

![Tools Cleaning Wizard Project Codes](<lib/Tools Cleaning Wizard Project Codes.png>)

To remove the Project Codes from the XER file check the items in the list. This will remove the project code from the XER file and remove its association from any projects where it is assigned but will not remove the resources themselves.

## Activity Codes

This page of the wizard will display a list of the Activity Codes in the XER file that are used to categories activities associated with the projects (these are optional tags for the project and will not always be present in the XER).

![Image](<lib/Tools Cleaning Wizard Activity Codes.png>)

There are now two options available for Global, EPS and Project codes as follows:

* Convert the Activity Codes to Project specific codes in the XER file by checking the items in the list (this only applies to Global and EPS codes). This will convert the activity code in the XER file and where there are more than one projects associated with the activity code the activity codes will be duplicated for each project;
* Delete the Activity Codes from the XER file (applicable to all code types). This is the only option for Project codes but is optional for Global and EPS code. To change the default demotion, click on the second icon to change it from a green click to a red cross. This option are added to help us clean up/remove codes we do not want or need from sub-contractor programmes.

NOTE: When converting activity codes from global to project specific, the hierarchical nature of any of those codes is lost, this at the moment is a limitation of the cleaner to simplify the cleaning process.

## User Defined Fields

This page of the wizard will display a list of the User-Defined Fields in the XER file that are used to store additional information against activities, WBS, projects and EPS nodes (these are optional tags and will not always be present in the XER).

![Tools Cleaning Wizard User Defined Fields](<lib/Tools Cleaning Wizard User Defined Fields.png>)

To remove the User Defined Fields from the XER file check the items in the list. This will remove the user defined field from the XER file and remove ALL its associations from any projects where it is assigned.

## Global Calendars

This page of the wizard will display a list of the Global Calendars in the XER file that are used by the projects (resource and project specific calendars are not shown).

![Tools Cleaning Wizard Global Calendars](<lib/Tools Cleaning Wizard Global Calendars.png>)

To convert the Global Calendars to Project specific calendars in the XER file check the items in the list. This will convert the calendar in the XER file and where there are more than one project associated with the calendar the calendar will be duplicated for each project.

XER Tools will also now remove redundant unused calendars from the XER. Also when converting calendars, instead of being warning that there could be scheduling issues due to removing a base calendar, XER Tools now merges the differences of the base calendar into the demoted calendar.

## Resource Shifts

This page of the wizard will display a list of the Resource Shifts in the XER file that are used to define the shift patters for resources (these are optional tags for the project and will not always be present in the XER).

![Tools Cleaning Wizard Resource Shift](<lib/Tools Cleaning Wizard Resource Shifts.png>)

To remove the Resource Shifts from the XER file check the items in the list. This will remove the resource shift from the XER file and remove its association from any resources where it is assigned but will not remove the resources themselves.

## Cost Accounts

This page of the wizard will display a list of the Cost Accounts in the XER file that are used to categories costs associated with activities in a projects (these are optional tags for the project and will not always be present in the XER).

![Tools Cleaning Wizard Cost Accounts](<lib/Tools Cleaning Wizard Cost Accounts.png>)

To remove the Cost Account from the XER file check the items in the list (due to the hierarchical nature of the list all sub items of a checked cost accounts will also be checked). This will remove the cost account from the XER file and their associations with the project expenses, resource assignments and projects but will not remove the resources or expenses.

## Funding Sources

This page of the wizard will display a list of the Funding Sources in the XER file that are used to denote funding sources for projects (these are optional tags for the project and will not always be present in the XER).

![Tools Cleaning Wizard Funding Sources](<lib/Tools Cleaning Wizard Funding Sources.png>)

To remove the Funding Source from the XER file check the items in the list (due to the hierarchical nature of the list all sub items of a checked cost accounts will also be checked). This will remove the funding source from the XER file and their associated project funding references.

## Resource Curves

This page of the wizard will display a list of the Resource Curves in the XER file that are used to profile resources on activities associated with the projects (these are optional tags for the project and will not always be present in the XER).

![Tools Cleaning Wizard Resource Curves](<lib/Tools Cleaning Wizard Resource Curves.png>)

To remove the Resource Curves from the XER file check the items in the list. This will remove the resource curve from the XER file and their association with the resource assignments but will not remove the resource assignments.

## RAW XER Tables

This page of the wizard displays a list of ALL the tables of data that are found in the XER file. This page will only appear if the Show All Pages check box at the bottom of the wizard is checked.

![Tools Cleaning Wizard RAW XER Tables](<lib/Tools Cleaning Wizard RAW XERT ables.png>)

This is a page of the wizard provides the ability to remove whole tables of information from the XER.

This functionality should be used with great care as it can make the XER file invalid if some information is removed and its associated information is not. A lot of the information in the XER file is related to other tables so removing one table may mean you have to remove others as well. Below is a quick guide to what tables of data need to be removed to perform certain data cleansing activities that cannot be achieved with the other pages of the wizard.

| Operations | Tables to Remove |
| --- | --- |
| Remove all Activity Codes | ACTVTYPE, ACTVCODE and TASKACTV |
| Remove all Relationships | TASKPRED |
| Remove all Activities | TASK, TASKACTV, TASKMEMO, TASKPRED, TASKPROC, TASKRISK and TASKRSRC |


There are a number of tables of data you should NEVER remove from the XER as follows:

* PROJECT;
* CALENDAR;
* PROJWBS;
* OBS.

If you select a table for removal, any related dependent tables are also selected.

Note: If you are using this option it would be wise to perform a [Referential Integrity Check](<XERReferentialIntegrityCheck.md>) before saving the file to ensure there data is still valid.

## Relationships

This page of the cleaning wizard will only appear if you have more than one project in the XER file.

![Image](<lib/Tools Cleaning Wizard Relationships.png>)

It shows a count of all relationships between project, whether they are internal projects or externally referenced projects. You can press the header check box to initially select all external project links. This will also remove all external activity, UDF and coding information from the XER leaving you with just internal information. Pressing the header check box will select all relationships and this will make each project standalone with no inter-project relationships.

## Summary

This page of the wizard summarises the actions you have selected so that you can review your selections before committing.

![Tools Cleaning Wizard Summary](<lib/Tools Cleaning Wizard Summary.png>)

You can expand the branches of the summary to see the individual selections to be removed or converted from global to project specific.

To complete the cleaning process press the Finish button and the original source XER will be renamed to X01 and the new file will be created with the XER extension.

## Strict Mode

Strict Mode changes the behaviour of the cleaning wizard, disabling the ability to check and un-check items in the various pages of the wizard. The idea is that once you have configured strict mode (more on that below) you cannot import into Primavera and thing that has not been specifically allowed.

![Image](<lib/Tools Cleaning Wizard Strict Mode.png>)

To enter strict mode you need to specify a master INI file in the area above the profile drop down. This INI contains sections which are named after the tables in the XER file and the Key=Value pairs are the hierarchical name (Key)and value (Value) of the items to remain in the XER file. Alternate names for the value can be specified and the cleaner will rename those items.

Below is an example of the INI file (text file):

\[MEMOTYPE\]

Programme Notes=Programme Notes

Planners Notes=Planners Notes

Notes=More Notes

&nbsp;

\[ROLES\]

C512.CS=CS

C512.CS.1=1

C512.CS.2=2

C512.MT=MT

C512.MT.2=DGH Mgr Tm

&nbsp;

\[RSRC\]

DSGNRSRC.TTLCVLST.CDCVLSTT=CDCVLSTT

DSGNRSRC.TTLCVLST.CVLSTRCE=CVLSTRCE

DSGNRSRC.TTLMCHNT.MCHNCLEN.DAVDSNIN=DGH DAVDSNIN

&nbsp;

\[UDFTYPE\]

MSP Activity ID=HS2-BBV - MSP Activity ID

&nbsp;

\[RSRCCURVDATA\]

Back Loaded=Back Loaded

Bell Shaped=Bell Shaped

Front Loaded=Front Loaded

Linear=Linear

&nbsp;

\[UMEASURE\]

Formwork m2=Formwork (m²)

&nbsp;

\[ACTVTYPE\]

EPPR=EPPR (EPS)

WF Location=WF Location \[P\]

EPS STAGE=EPS Stage

SDR/IDR/GATE 3=SDR/IDR/GATE 3 \[P\]

&nbsp;

\[ACCOUNT\]

Project Costs.Labour=Labour (DGH)

You can create the INI file manually with a text editor or you can select Add Selected Items to the Master INI file... from the context menu after selecting items in the lists to display a dialogue which will add items to the INI file as shown below.

![Image](<lib/Tools Cleaning Wizard Strict Mode Dlg.png>)

In this dialogue you can change the values of the items before adding them to the INI file and this will rename those items when the XER file is cleaned.

There is also an option on the context menu to reset a page of the cleaning wizard should you need to.

***
_Created with the Personal Edition of HelpNDoc: [Easily create CHM Help documents](<https://www.helpndoc.com/feature-tour>)_

# Schedule Integrity Report

This command allows you to run an schedule integrity report on the projects within the XER file. When you run this command you will be presented with a configuration dialogue and once confirmed the results.

## Integrity Report Configuration

This integrity report dialogue contains a list of checks that you can apply to the projects in the XER which can be enabled or disabled by checking or unchecking the box on the left of the dialogue. Each check can be configured by clicking on the intersection between the check and the configuration column as follows:

| Column | Description |
| --- | --- |
| Expand | Determines whether the check results are expanded in the resulting report or collapsed |
| Not Started | Determines if the check is undertaken on activities that have not started (default is Include) |
| In Progress | Determines if the check is undertaken on activities that are in progress (default is Include) |
| Complete | Determines if the check is undertaken on activities that are complete (default is Exclude) |
| Task Types | This determines the activity types that are checked. In most cases this is all the task types but there are situations where this does not make sense. If you click the column a pop-up dialogue will appear allowing you to select the activities types to include ![Image](<lib/Table Integrity Options Task Type.png>) |
| Type | Determines in which category the check is grouped in the results. The groups are: Must Fix, Nice to Have and Note |
| LLimit | Determines the lower limits of the check where a limit applies |
| ULimit | Determines the upper limits of the check where a limit applies |
| LThreshold | Determines the lower threshold for calculation of the impact of the Integrity Test on the overall schedule integrity impact percentage. |
| Threshold Type | Determines whether the lower and upper thresholds are measured by Percentage or Number. |
| UThreshold | Determines the upper threshold for calculation of the impact of the Integrity Test on the overall schedule integrity impact percentage. |
| Weighting | Determines how much the schedule integrity test impacts the overall schedule integrity impact percentage. |
| Filter | The filter allows you to remove activities from the calculations rather than just filtering the data afterwards so they do not appear in the metrics results. |


![Image](<lib/Table Integrity Options.png>)

Additionally, the Integrity checks can filter out activities from all thing test. For instance, if you have activities in your schedules which are considered under development and you've agreed with your client to exclude these from the checks, create an Activity Code for this and apply a filter to exclude these activities.

This dialogue also supports the concept of Profiles so that you can configure different information to be checked in different Profiles. There is a default profile however you can add a new profiles by pressing the plus button and like wise delete a profile by pressing the minus button (you cannot delete the default profile).

The checks that are currently available are as follows:

| Name | Description |
| --- | --- |
| Missing Predecessors | This checks for activities with missing predecessors. You should only have one activity in the list which is the projects start date and that should have a mandatory start constraint on it. |
| Missing Successors | This checks for activities with missing successors. You should only have one activity in the list which is the projects completion date and that should have a mandatory finish constraint on it. |
| Negative Lags | This checks for activities that have negative links as these are generally frowned upon and should be replaced with a pair of Start to Start and Finish to Finish links with a positive lag. You have the ability to use the Lower and Upper limits to narrow the selection criteria. |
| Positive Lags | This checks for activities that have positive links as these are generally frowned upon and should be replaced with an activity describing what the period of time is. You have the ability to use the Lower and Upper limits to narrow the selection criteria. |
| Start To Finish Relationships | This checks for activities with Start to Finish links as this type of logic link is illogical (the logic is backwards). |
| WBS Summaries with Relationships | This checks for links to and from WBS Summaries as this do not work and will not drive successor activities nor be driven by predecessor activities. |
| Internal Relationships | This checks shows relationships between projects within the XER that have been exported to the XER. Primavera provide no functionality to show these and they can cause issues in determining driving logic. |
| External Relationships | This checks shows relationships from projects that have been exported to the XER and projects that have not been exported to the XER. Primavera provide no functionality to show these and they can cause issues in determining driving logic. |
| Constraints Mandatory Start | This check list all activities with a mandatory start constraint. There should be a minimum number of these and generally should only be on contractual start and access dates. |
| Constraints Start On | This check lists all activities with a start on constraint. There should be a minimum number of these and generally should only be on contractual start and access dates within the programme and will cause negative lag within the programme if the predecessors forecasts a finish date beyond the constraint. If possible, replace constraints with driving logic. |
| Constraints Start On Or After | This check lists all activities with a start on or after constraint. There should be a minimum number of these and generally should only be on contractual start and access dates within the programme. If possible, replace constraints with driving logic. |
| Constraints Start On Or Before | This check lists all activities with a start on or before constraint. There should be a minimum number of these and generally should only be on contractual finish dates within the programme and will cause negative lag within the programme if the predecessors forecasts a finish date beyond the constraint. If possible, replace constraints with driving logic. |
| Constraints Mandatory Finish | This check lists all activities with a mandatory finish constraint. There should be a minimum number of these and generally should only be on contractual finish dates. |
| Constraints Finish On | This check lists all activities with a finish on constraint. There should be a minimum number of these and generally should only be on contractual finish dates within the programme and will cause negative lag within the programme if the predecessors forecasts a finish date beyond the constraint. If possible, replace constraints with driving logic. |
| Constraints Finish On Or After | This check lists all activities with a finish on or after constraint. There should be a minimum number of these and generally should only be on contractual finish dates within the programme. If possible, replace constraints with driving logic. |
| Constraints Finish On Or Before | This check lists all activities with a finish on or before constraint. There should be a minimum number of these and generally should only be on contractual finish dates within the programme and will cause negative lag within the programme if the predecessors forecasts a finish date beyond the constraint. If possible, replace constraints with driving logic. |
| Constraints As Late As Possible | This check lists all activities with a As Late As Possible constraint. You should minimise the number of these within the programme as they make tracing driven logic difficult. |
| Zero Durations | This check lists all activities with a zero duration which are not milestones. |
| Excessive Float | This check lists the activities with a float value between the lower and upper limits specified in the configuration dialogue. |
| Long Durations | This check lists the activities with durations between the lower and upper limits specified in the configuration dialogue. |
| Duplicate Relationships | This check lists the activities with duplicate relationships between the same activities, for instance a Start to Start and a Finish to Start. |
| Missing Start Relationship | This check lists activities where the start of the activity is not constrained by relationship logic - this will cause issues with delay analysis and QSRA. |
| Missing Finish Relationship | This check lists activities where the finish of the activity is not constrained by relationship logic - this will cause issues with delay analysis and QSRA. |
| Remaining Duration Zero But NOT Complete | This check lists activities that have a zero remaining duration but have not been marked as complete. |
| Physical Percent Complete EQ Zero But Started | This check lists activities that are in progress but have a zero physical percent complete. |
| Actual Start and Finish Dates beyond the Data Date | Your projects should not have actuals to the right of the data date. These will be ignored by Primavera. |
| LoE To LoE Relationships | This check lists activities with relationships that are linking Level of Effort activities as these relationship will not driven the other activity. |
| Constraints Causing Neg Float | This check lists activities with constraints that could cause negative lag. At the moment this has based on a simple date comparison but will be replaced in a future release with a property critical path analysis check. |
| Activities with Constraints that are overridden by Actuals | This check will list activities that have constraints that are in the past and which Primavera will ignore. Constraints should be removed as activities are progressed. |
| Activities with Expected Finishes that are overridden by Actuals | This check will list activities with Expected Finishes which are in the past. Expected Finishes are forecasts and should be removed once the activities is in progress. Not removing these can cause conflicts with setting remaining durations. For activities that are in progress and that have a resource assigned then the remaining duration is used else else the Expected Finish is used a forces the remaining duration to zero. |
| Duplicate Activity IDs | This check lists all activities with duplicate Activity IDs within a single project. This can happen due to a bug within Primavera where 2 or ore users copy and paste activities in the same area of the programme. |
| Duplicate External Activity IDs | This check lists all activities with duplicate Activity IDs across all projects in the XER. |
| NULL Data | This checks the relationships for NULL relationship types and lags. There are instances where relationships for some unknown reason are created without a relationship type or lag and this check will show them to you. |
| Converging Hot Spots | This checks for the convergence of relationships that have a count between the Lower and Upper limits. There will probably be a few instances of these at the end of a programme when the work streams converge into planned completion milestones. If these occur elsewhere in the programme then you need to examine them to see of you have excess redundant logic accumulated overtime that is no longer required. |
| Diverging Hot Spots | This checks for the divergence of relationships that have a count between the Lower and Upper limits. There will probably be a few instances of these at the start of a programme when the work streams diverge from start and access date milestones. If these occur elsewhere in the programme then you need to examine them to see of you have excess redundant logic accumulated overtime that is no longer required. |
| External Dates | This checks for the External Dates that are hidden. These are created when you import a project with external links but the external project does not exist on the target system. These will act as constraints within the programme and prevent the natural flow of logic. |
| Out of Sequence Progress | This checks for the activities that are progressing out of sequence, i.e., where their remaining period of time is driven out by preceding logic or the As Late As Possible constraint. |
| Misaligned Resources | This checks for the activities that have roles or resources that have dates that are not aligned with the dates of the activity. Note: There are to [Options](<Options.md#\_Schedule\_Integrity\_Report\_Options>) which affect the behaviour this check. |


## Integrity Report Results

The resulting report lists all activities and relationships that match one or more of the selected checks. These are grouped into the categories described above.

![Image](<lib/Table Integrity Report.png>)

Categories:

* Data Issues: These are issues with the data integrity in the XER and consequent within Primavera. These should be correct in Primavera as soon as possible;
* Must Fix: These are issues which must be fixed in the programme for it to pass this assurance;
* Nice to Fix: These are issues which it would be good to fix for the assurance of the programme but could be left for the next cycle/gateway;
* Notes: These are checks to note.

You can filter the list by clicking on the funnel icon in the column header and defining a [Filter](<Filters.md>). You can also sort the data by clicking on the column header, first in ascending order and secondary in descending order.

***
_Created with the Personal Edition of HelpNDoc: [Revolutionize Your CHM Help File Output with HelpNDoc](<https://www.helpndoc.com/feature-tour/create-chm-help-files/>)_

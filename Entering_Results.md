---
layout: home
nav_order: 1
title: Entering Results
---
* TOC
{:toc}



## Overview

Entering results (finish times or finish places) is dependent on the Results Type for the Class. If the Results Type is "Place" the system only allows the entry of a place (1, 2, 3, etc). If the Results Type is Time, the system allows the entry of finish times only.

In both cases the system has multiple ways in which the results can be entered. The most commonly used method is the One Click Finish. Using this method the minimum number of keystrokes is required. For a Class with a Results Type of Place, only a single click is required. For a Class with a Results Type of Time you are required to enter the actual finish time and then a single click. In the case of Time, the Corrected Time is automatically calculated and the correct finishing order is determined by the system. Points are automatically applied.

For all Results Types (Time or Place), special finish results can be applied with a single click. These include DNF, DNS, RAF etc.

The steps are the same for both Time and Place classes:

Open the Class Dashboard
In the Class Control panel click the Tick.png or Cog.png icon in the column corresponding to the required race number.
The system will open the Race page for the required race
Enter Finish Times or Places as described below
When all results are entered, change the Race Status to Published
Click Save & Exit
For all Results Types, the Race page is divided into 4 sections

Race Properties - For more details see Create Race
Finish Time and Place Functions - these functions are described below.
Finish Times and Places - This section shows a table of the boats which have finished, the place and points awarded, and, if the Result Type is Time, the Elapsed Time, TCF and Corrected Time.
Boats Not Yet Finished - This is a table of the boats which have not yet finished.

## Entering Finish Places and Times by Race
### Entering Finish Positions using One Click (Boat by boat) Entry

**This applies to a Class with a Results Type of PLACE.**

Using the steps above, access the Race page for the required Class and Race. The picture below shows a sample Finn Class for race 9.

![](images/finish-by-place.png)

The picture shows that 3 boats have finished. AUS26 is in 3rd place. AUS2, AUS5 and AUS22 have not yet finished. If the next boat to finish is AUS22, click the Tick.png in the Fin column.

![Click-to-finish-place.png](images/click-to-finish-place.png)

The system will finish AUS22 in 4th place and move him to the Finish Times and Places table.

![Click-to-finish-place-2.png](images/click-to-finish-place-2.png)

You could use this method to finish the remainder of the class.

**Correcting Mistakes and Re-Ordering Finishers**

Quite often the Race Committee will correct their results or you may have made an error in entering them. There are 3 methods to correct errors.

Use Move Up/Down Arrows ![Arrow_up.png](images/Arrow_up.png) ![Arrow_down.png](images/Arrow_down.png)
Reset Race results ![Reset-race-button.png](images/reset-race-button.png)
Use Finish Sheet Edit ![Finish-sheet-edit-button.png](images/finish-sheet-edit-button.png)

**Move Up/Down Arrows** ![Arrow_up.png](images/Arrow_up.png) ![Arrow_down.png](images/Arrow_down.png)

These icons allow you to move a boat one place up or down. When you click one of the arrows the boat is moved in the required direction and the adjacent boats are re-ordered and rescored.

### Entering Finish Times using One Click (Boat by boat) Entry

**This applies to a Class with a Results Type of TIME.**

Using the steps above, access the Race page for the required Class and Race. The picture below shows a sample IRC Class for race 11.

![Finish-by-time.png](images/Finish-by-time.png)

The picture shows that no boats have finished. For each finisher, select the Finish Code (FIN = normal finish), enter the finish time by overwriting the hhmmss then click the Tick.png in the Fin column.

![Click-to-finish-time.png](images/click-to-finish-time.png)

The system will finish Kata Rocks using the entered time and his TCF, then move him to the Finish Times and Places table. Entering finish times for multiple boats is also easy. For each boat, select the Finish Code, enter the finish time by overwriting the hhmmss then click the SAVE button below.

![Click-to-finish-time-2.png](images/click-to-finish-time-2.png)

You could use this method to finish the remainder of the class.

### Finishing a boat at the current time

If a boat has just finished and you want to record the time of the click, leave the box showing hhmmss and click the Tick.png in the Fin column. The system uses the current time at the event as the finish time. This only works with the Tick.png: the SAVE button ignores any box still showing hhmmss.

If you enter a time it is used as usual. If what you enter is not a valid time (for example 0630, which is too short) the boat is not finished and a warning is shown, so correct it and try again.

**Important: set the event's Time Zone.** The current time is worked out from the **Timezone** chosen on the Event (Edit Event page). Make sure it is set to the place where the event is sailed, for example Australia/Sydney. If the Timezone is not set, the system cannot know the local time and the finish times will be wrong. Check the Timezone when you create each event. Daylight saving is applied automatically for the chosen Timezone.

**Races that cross a daylight saving change.** Do not use the click-to-finish-now method for a race that starts before and finishes after the clocks change (for example an overnight race on the night daylight saving starts or ends). The system does not adjust the elapsed time for the change of clocks, so elapsed and corrected times for boats that finish after the change will be an hour out. For these races, take care to enter the finish times by hand, allowing for the clock change, and check the results with the Race Committee.

### Correcting Mistakes and Re-Ordering Finishers

Quite often the Race Committee will correct their results or you may have made an error in entering them. To correct the entry there are three methods:

Use ![Pencil.png](images/Pencil.png) to open the RaceResult screen. Edit the finish time and click Save.
Use ![Cross.png](images/Cross.png) to delete the finish result and re-enter it using the methods above.
Use Finish Sheet Edit ![Finish-sheet-edit-button.png](images/finish-sheet-edit-button.png)
After changing a finish time, always recalculate the race results using the Reset-race-button.png

### DNF, DNS, DNC and OCS

The Race Committee will often score a boat DNF (Did Not Finish), DNS (Did Not Start), DNC (Did Not Compete) or OCS (On Course Side at Start) where the boat has not started or completed the course. To enter these scores quickly, click the required Score to the right of the Tick.png icon.

![Click-to-finish-place-3.png](images/click-to-finish-place-3.png)

The system will score AUS5 DNF and move him to the Finish Times and Places table.

Note that there are many other special scores that could be used. These are available in the Select List to the left of the ![Tick.png](images/Tick.png)

![](images/click-to-finish-place-4.png)



**Reset Race Results**![images/Reset Race results Reset-race-button.png](images/reset-race-button.png)

This function will delete all race results to date and move all boats back to the Not Yet Finished table.

**Finish Sheet Edit**![images/Finish Sheet Edit Finish-sheet-edit-button.png](images/finish-sheet-edit-button.png)

This function will open a worksheet which allows you to manually adjust any or all of the results.

### Entering Protest Scores

Following a protest a boat which may have been scored as finished may need to be

- be scored as DSQ (disqualified)

- be scored in a specific place or with specific points
- be awarded redress in some form

It is vital to read the Jury decision carefully and consult with the Jury Secretary if there is any doubt.

**Scoring a Boat DSQ**

Click the pencil beside the boat on the Race page, change **Fin Code** to DSQ (or OCS, BFD and so on) and click Save. The boat scores the points for that code and every boat that finished behind it moves up one place.

**Scoring a Boat with a specific place or points, or awarding redress**

The steps are the same for a penalty (PEN), redress (RDG) or points awarded by the race committee:

Click the pencil beside the boat, change **Fin Code** to PEN (penalty) or RDG (redress), type the points the jury awarded in **Pen Points**, and click Save. Leave **Other boats unchanged** ticked: it is ticked for you whenever you start a new adjustment. The boat is then listed as PEN or RDG, in points order, beside the boats with the same points, and no other boat's place or points change. To undo it, set Fin Code back to FIN and clear Pen Points.

Untick the box only to score an adjustment the old way, where the other boats are re-ranked around it. Results entered before this option was added are shown unticked and keep scoring the old way.

### Finish Times and Places Bulk Entry Using Finish Sheet

**Key Concepts**
This function allows you to enter the finish times or places for multiple boats in multiple classes using a single form. To access this function, click the Finish Sheet button on the Class Dashboard.

This function will gather all UNFINISHED boats for the LAST RACE of each class. The unfinished boats are displayed on a single screen.

You can FILTER this sheet for particular classes using the Filter Classes button.

For classes with result type of TIME you must enter the Finish Time.

For classes with result type of PLACE you only need to click the FIN button. The order in which you click the FIN button determines the finish order. You can re-order the finishers using DRAG & DROP.

**The Finish Sheet**
To access the Finish Sheet, click the Finish Sheet button on the Class Dashboard. 

![Finish-sheet-1.png](images/finish-sheet-1.png)

The system will determine the unfinished boats from the last race of each class and display them in a single screen. You can change the sort order by clicking on the table column headers. You can change which classes are displayed by clicking the Filter Classes button. 

![Finish-sheet-2.png.](images/finish-sheet-2.png)
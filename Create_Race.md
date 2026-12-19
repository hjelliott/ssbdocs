---
title: Create Race
parent: For Scorers
nav_order: 3
---

## Overview

To add a new race for a class, click the ![Add.png](images/add.png) icon. If the ![Add.png](images/add.png) icon is in the Race 10 column, this will create a new Race 10 and the ![Add.png](images/add.png) icon will move to the Race 11 column.

![Add-new-race.png](images/add-new-race.png)

The system will then take you to the Edit Race page. A new race 10 will be created.

![Edit-new-race.png](images/edit-new-race.png)
*The Edit Race page. The last five fields, Course, Wind, Tide/Current, Race Officer and Notes, are optional and are shown under the race results when you fill them in (see [Race information on the results](#race-information-on-the-results)).*

## Race Properties

The system will add default values for most fields. Enter the correct values for the race properties and then click Save. The properties are:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Field</th>
<th>Type</th>
<th>Description</th>
<th>Default Value</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Status</td>
<td>Select List</td>
<td>Publish status of race.
<p>To display results on internet select Published. To enter results without being published to internet select Planning.</p></td>
<td>Planning</td>
</tr>
<tr class="even">
<td>Race No</td>
<td>Numeric</td>
<td>Race number</td>
<td>Increments by one from previous race</td>
</tr>
<tr class="odd">
<td>Display Name</td>
<td>Text</td>
<td>This is the title of the race in the results display. This could be "Race 10"
<p>or "Cape Panwa Trophy Race" etc.</p></td>
<td>Race n</td>
</tr>
<tr class="even">
<td>Race Date</td>
<td>Date</td>
<td>Actual date of race.</td>
<td>Today</td>
</tr>
<tr class="odd">
<td>Scheduled Start</td>
<td>Time hh:mm</td>
<td>Scheduled start time</td>
<td>09:00</td>
</tr>
<tr class="even">
<td>Actual Start</td>
<td>Time</td>
<td>Time that race was actually started</td>
<td>Scheduled Start</td>
</tr>
<tr class="odd">
<td>Results Status</td>
<td>Select List</td>
<td>Displays the results status as either Provisional or Final</td>
<td>Provisional
<p><br />
</p></td>
</tr>
<tr class="even">
<td>Course</td>
<td>Text</td>
<td>The course sailed, for example "1" or "Windward-leeward x3". Optional.</td>
<td>Blank</td>
</tr>
<tr class="odd">
<td>Wind</td>
<td>Text</td>
<td>Wind direction and strength together, for example "12kt NE". Optional.</td>
<td>Blank</td>
</tr>
<tr class="even">
<td>Tide/Current</td>
<td>Text</td>
<td>Tide or current, for example "1kt flood". Optional.</td>
<td>Blank</td>
</tr>
<tr class="odd">
<td>Race Officer</td>
<td>Text</td>
<td>Name of the race officer. Optional.</td>
<td>Blank</td>
</tr>
<tr class="even">
<td>Notes</td>
<td>Text</td>
<td>Anything else about the race. Optional.</td>
<td>Blank</td>
</tr>
</tbody>
</table>

## Race information on the results

Course, Wind, Tide/Current, Race Officer and Notes are all optional. The ones you fill in are shown under the race results, on one line separated by bars, for example:

`Course: 1 | Wind: 12kt NE | RO: John Smith`

Fields left blank are not shown, and if all are blank nothing is shown. They belong to this race only (each class has its own race, so a second class racing on the same course needs its own entry). What you type is shown exactly as typed, whatever language the results page is in. A [subclass](Sub_Classes.html) copies them from its parent race when you use **Load Parent Results**.

-----

Quick Links: [Recorders Home](For_Recorders.html "For Recorders") [Scorers Home](For_Scorers.html "For Scorers")

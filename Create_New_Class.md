---
title: Create New Class
parent: For Scorers
nav_order: 2.5
---

## Overview

A **class** is one fleet within an event, scored as its own series with its own entries, races and results. A regatta might have a class for each type of boat, or several classes of the same boat (Open, Masters, Juniors). Every race, entry and result belongs to a class, so a class must exist before you can add entries or races.

To add a class, click **Create Class** in the Event Functions area of the [Class Dashboard](Class_Dashboard.html "Class Dashboard"). The system opens the Create Class page, which has the same fields as the Edit Class page described below. To change an existing class, click the ![Pencil.png](images/Pencil.png) icon beside the class name on the Class Dashboard.

![Edit-class.png](images/edit-class.png)

Enter the properties, then click **Save**. You return to the Class Dashboard, where the new class now appears.

You can come back and change any of these properties at any time, including after racing has started. The results are recalculated the next time they are displayed. The exception is a change that alters how results are entered (see [Results Type](#results-type)).

New classes are created with these starting values:

| Field | Starting value |
|---|---|
| Status | Planning |
| Results Type | Place |
| Scoring System | AppendixA4Low |
| Handicapping System | Fastest Time no handicap |
| Order | 1 |
| Max Races | 8 |
| Min Races | 1 |
| Can Drop Races | 0 |
| Discards | 4:1 |
| Protest Time Limit | 90 |

Whoever creates the class, the event's Chief Scorer and the Administrator are all given access to it automatically. Other users can be given access from the Edit Class page (see [Access Control](#access-control)).

## Class Properties

| Field | Description |
|---|---|
| **Status** | Whether the class is visible on the internet. See [Status](#status). |
| **Class Name** | The name of the class as shown in the workbench and on the results. |
| **Logo File Name** | The picture shown beside the class name. See [Logo File Name](#logo-file-name). |
| **Course Area** | Optional text, such as "Area A" or "Inner Harbour". |
| **Results Type** | **Place** or **Time**. How results are entered. |
| **Scoring System** | How finishing places are turned into points. |
| **Handicapping System** | How elapsed times are corrected, for Time classes. |
| **Order** | Where the class appears in the list of classes on the results. |
| **Max Races** | The most races planned for the class. |
| **Min Races** | The fewest races needed for a valid series. |
| **Can Drop Races** | A fixed number of discards. Usually left at 0. |
| **Discards** | The discard profile, such as `4:1 7:2`. |
| **Protest Time Limit (mins)** | Minutes after the last boat finishes until the protest time limit. |
| **Subclass of** | Makes this class a subclass of another class. |
| **Subclass Where clause** | Limits a filter subclass to some of its parent's boats. |

### Status

Status is either **Planning** or **Published**.

  - **Planning.** The class is not shown on the internet results. Use this while you set the class up, enter the boats and try out the scoring.
  - **Published.** The class and its published races are shown on the internet results.

You can change the status here or by clicking the status icon beside the class on the Class Dashboard (see [Class Action Icons](Class_Dashboard.html#class-action-icons)). A published class still shows only its *published* races. Each race has its own status, so you can enter results for a race and publish them when you are ready.

### Class Name

The name of the class. It is required. The name is the heading of the class's results, and each class name on the Class Dashboard is a link to its internet results, so keep it short and clear: "Laser Radial", "National Squib - Open".

### Logo File Name

The file name of the picture to show beside the class name on the results, for example `squib.jpg`. When you type a name that exists, the picture appears next to the field. The file names are not case sensitive.

The picture must already be on the server. The system comes with logos for many common classes. If the class you need is not there, ask your Administrator to add one. You can leave the field blank for a class without a logo.

### Course Area

An optional description of where the class is racing, such as "Area A". Some results templates show it under the class name. It does not affect scoring.

### Results Type

Results Type decides how you will enter results, and whether handicapping is used:

| Results Type | How results are entered | Handicap used? |
|---|---|---|
| **Place** | You type each boat's finishing place. This is the usual choice for one design classes. | No |
| **Time** | You enter each boat's finish time. The system works out the elapsed time and corrected time and ranks the boats by corrected time. | Yes, as set in Handicapping System |

Choose the type before you enter any results. Place results and Time results are entered in different ways (see [Entering Results](Entering_Results.html "Entering Results")), so changing the type after racing has started is rarely a good idea.

### Scoring System

The scoring system sets how a finishing place becomes race points, and what points a boat that did not finish gets. The choices include:

  - **AppendixA4Low** is the standard low point system from the Racing Rules of Sailing, and is the usual choice.
  - **AppendixA5.2** and **AppendixA5.3** are the Racing Rules of Sailing 2025–28 versions.
  - **ACYC A9**, **KiteBoardPKC11** and **AppendixB8** are for specific events and boat types.

For the rules of each system, and for how the series total, discards and ties are worked out, see [Handicapping and Scoring Systems](handicaps-and-scoring.html#scoring-systems "Scoring systems").

Do not choose **SCL** here. Sailing Champions League classes are created on their own screens, so the system will refuse to save a class with this scoring system. See [SCL for Admins](SCL_for_Admins.html "SCL for Admins").

### Handicapping System

The handicapping system is used only when the Results Type is **Time**. It sets how each boat's elapsed time is converted to a corrected time. For a Place class, or for a Time class where the fastest boat on the water wins, leave it at **Fastest Time no handicap**.

The other choices are TCF multipliers such as IRC, HKPN, Portsmouth Yardstick, YTC, Texel, time subtraction, and the dynamic systems (IRC National Handicapping, 2015 National Handicapping and World Sailing Empirical) which adjust each boat's handicap as the series goes on. Each is described in [Handicapping and Scoring Systems](handicaps-and-scoring.html#handicap-systems "Handicap systems"). Each boat's own rating is entered on its entry.

### Order

A number that sets the order the classes are listed on the internet results and in the Class Dashboard. Classes with lower numbers come first.

It is easiest to number them 10, 20, 30 and so on, so you can later slot another class in between without renumbering.

### Max Races and Min Races

  - **Max Races** is the number of races planned for the class. Some results templates use it as the number of race columns in the series table, so set it to at least the number of races you expect to sail. It is also shown in the class lists.
  - **Min Races** is the minimum number of races for a valid series. It is shown in the class lists for information.

Neither number stops you creating more races or fewer races: they do not change the scoring. If you sail more races than Max Races, update it.

## Discards

Most series allow each boat to discard its worst score or scores. Two fields control this: **Discards** and **Can Drop Races**. In most classes you use only **Discards**.

### Discards

Discards is a list of pairs `M:N`, separated by spaces. Each pair means *once M races have been completed, N discards are allowed*. For example:

| Discards | Meaning |
|---|---|
| `4:1` | One discard once 4 races have been completed. This is the usual setting, and the starting value for a new class. |
| `4:1 7:2` | One discard from 4 races, then two from 7 races. This is the example in the picture above. |
| `3:1 6:2 9:3` | One discard from 3 races, two from 6, three from 9. |
| blank, or `0` | No discards. |

The system counts the races in the class that are **Published**, and uses the pair with the largest M that is not more than that count. With `4:1 7:2`:

| Races published | Discards |
|---|---|
| 1 to 3 | 0 |
| 4 to 6 | 1 |
| 7 or more | 2 |

So the number of discards grows as the series goes on, with no need to edit the class each day. Races that are in Planning, or have been abandoned, are not counted.

The discards are each boat's worst scores. Some penalties can never be discarded: a DNE (disqualification not excludable) or DGM score always stays in the total.

### Can Drop Races

Can Drop Races is a fixed number of discards that applies however many races have been sailed. **Leave it at 0**, and use Discards, to have discards that grow as races are completed.

How the two fields work together:

  - If Can Drop Races is **greater than 0**, that number of discards is always used, and **Discards is ignored**.
  - If Can Drop Races is **0**, the Discards pairs are used.
  - If Can Drop Races is **left blank**, **no discards are allowed at all**, even if Discards has a value. Make sure it holds 0, not nothing.

**Warning.** A fixed Can Drop Races applies from the first race. A boat that has sailed no more races than the number of discards will have all of its scores discarded, and a total of zero, until it has sailed more races than there are discards. This is why the Discards pairs, which only allow a discard once enough races are completed, are the better choice.

## Protest Time Limit

The protest time limit is how long, in minutes, after the last boat finishes that protests can be lodged. The usual value is 90 and it is the starting value for a new class. This field is required.

The Protest Times function on the Class Dashboard uses it to calculate the protest time for each day: the finish time of the last boat to finish in the day's last race, plus this number of minutes, rounded up to the next whole minute. Protest times are only calculated for classes with a Results Type of **Time**. See [Protest Time Limits](protest-time-limits.html "Protest Time Limits").

## Subclasses

**Subclass of** and **Subclass Where clause** turn the class into a subclass: a second set of results for boats that have already raced in another class, such as a Club Championship or a Masters division from the same races.

For a normal class, leave **Subclass of** as **None** and the Where clause blank. See [Sub Classes](Sub_Classes.html "Sub Classes") for how to set one up, and for the difference between the two kinds of subclass.

## Buttons

  - **Save** saves the class and returns you to the Class Dashboard. Status, Class Name, Results Type, Scoring System, Handicapping System, Order, Max Races, Min Races and Protest Time Limit must all have a value, or the page shows an error and nothing is saved.
  - **Cancel** returns to the Class Dashboard without saving.
  - **Delete All Races** deletes every race in the class, with all their finish times and results. You are asked to confirm. The entries are kept.
  - **Delete All Entries** deletes every entry in the class, **and all its races and results**. You are asked to confirm.

**Warning.** Delete All Races and Delete All Entries cannot be undone. They are available when you edit an existing class, and are useful for clearing out a class that was used for practice or a test. Do not use them on a real series.

To delete the class itself, use the ![Cross.png](images/Cross.png) icon on the Class Dashboard. See [Class Action Icons](Class_Dashboard.html#class-action-icons).

## Access Control

If you have the Access right, an **Access Control** list appears under the buttons when you edit an existing class. It lists the users who can work on this class. To give someone access, choose the user from the drop-down list, click the ![Tick.png](images/Tick.png) icon, and they are added to the list. To remove a user, click the ![Cross.png](images/Cross.png) icon beside their name.

-----

Quick Links:
[Recorders Home Page](For_Recorders.html "For Recorders") [Scorers Home Page](For_Scorers.html "For Scorers")

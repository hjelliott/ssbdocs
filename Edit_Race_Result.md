---
title: Editing a Race Result
parent: For Scorers
nav_order: 3.5
---
* TOC
{:toc}

# Editing a race result

Use the **Edit** screen to change one boat's result in one race: to correct a finish, to score a penalty or redress awarded by the jury, to give a boat the average of its other races, or to change the boat or owner name for that race.

This page is about ordinary events. In a [Sailing Champions League](SCL_for_Admins.html) event the Scorer app and the SCL dashboard are used instead (see the end of this page).

## Opening the screen

Go to the Race page for the class and race, and click the **pencil** beside the boat. Make your changes and click **Save**. **Cancel** leaves the result as it was.

![The Edit screen for a race result](images/Edit-race-result.png)

## The fields

| Field | What it is |
|---|---|
| **Boat**, **Name** | The boat name and the owner or helm name **for this race only**. They start as the entry's names. Change them if a boat sailed under another name or helm; the entry itself is not changed. |
| **Status** | *Published* results are shown on the results website; *Planning* results are not. |
| **Fin Code** | `FIN` for a boat that finished, or a code such as `DNF`, `DNS`, `DSQ`, `OCS`, `RET`, or `PEN` and `RDG` for a penalty or redress. See [Result codes](handicaps-and-scoring.html#result-codes-and-adjustments). |
| **Fin Place** | The place the boat finished in. In a class scored by place this is what you enter. |
| **Start Time**, **Fin Time**, **Elapsed**, **TCF**, **Corrected**, **Corrected Place** | Shown for classes scored by time. The corrected figures are worked out for you when you save. If you type a **TCF** that is different from the one the boat is using, your figure is kept for this race (it is not replaced when the results are recalculated). Clear it to go back to the entry's TCF. |
| **Pen Points** | The points a penalty or redress scores. When you give a number here the boat scores it instead of the calculated points. |
| **Pen Place** | The place to score in the old way of adjusting (see [Older adjustments](#older-adjustments)). Leave it at 0 when **Other boats unchanged** is ticked. |
| **Average points (for redress)** | Three buttons that work out an average for you. See [Giving a boat an average](#giving-a-boat-an-average). |
| **Other boats unchanged** | Ticked by default for a penalty or redress. See [Other boats unchanged](#other-boats-unchanged). |

## A simple penalty or redress

When the jury decides a boat is to be given a penalty or redress:

1. Click the pencil beside the boat.
2. Set **Fin Code** to `PEN` (penalty) or `RDG` (redress).
3. Type the points in **Pen Points**.
4. Leave **Other boats unchanged** ticked.
5. Click **Save**.

The boat is listed as `PEN` or `RDG` and scores the points you typed. To undo it, set **Fin Code** back to `FIN` and clear **Pen Points**.

To score a disqualification, set **Fin Code** to `DSQ` (or `OCS`, `BFD` and so on) instead. The boat scores the points for that code and every boat that finished behind it moves up one place. For all codes and what they score, see [Handicapping and Scoring Systems](handicaps-and-scoring.html).

## Other boats unchanged

When this box is ticked, the boat scores the **Pen Points** and **no other boat's place or points change**. The boat keeps its on-water place in the finishing order, but is listed by its code (`PEN`, `RDG`...) among the boats with the same points.

*Example.* A boat finished 10th and the jury gives it 3 points. With the box ticked it scores 3 and is listed as `RDG`. The boat that finished 11th is still 11th, and so is everyone else. Without it, the other boats would be re-ranked around the adjustment.

The box is ticked for you whenever you start a new adjustment. It only applies to `RDG`, `PEN`, `SCP`, `DPI` and `FPA`.

### Older adjustments

A result that was adjusted before this option existed is shown unticked and keeps scoring the old way, where a penalty place pushes the other boats down so that no two boats share it. Untick the box only if you want to score a new adjustment that way.

## Giving a boat an average

The jury sometimes decides to give redress equal to an average of the boat's points. The Racing Rules of Sailing, Appendix A9 (Guidance on Redress), suggest averaging the boat's points in all the other races of the series, or in the races before the one in question, each to the nearest tenth of a point with 0.05 rounded upward. The screen adds a third variant, the whole series without the last day.

The **Average points (for redress)** box works them out for you, from the boat's **other races in the same class**:

- **Average to date** is the average of the races *before* this one. This is the usual choice.
- **Series average** is the average of *all* the boat's other races in the series, including races sailed after this one.
- **Series average without the last day** is the same, but leaves out the races on the **last scheduled day of the event** (the event's end date). It uses the race dates and the event's end date, so check both are right. If the event has no end date, or no race is left once the last day is left out (for example a one-day event), it is the same as the plain Series average, and the screen says so.

Next to each button the screen lists the races and points it is made from. In the picture above the boat scored 3, 4, 2, 3, 1 and 2 in its other races (R1, R3, R4, R5, R6 and R7), and the edit is for race 2. Average to date uses only R1, so it is 3. The Series average uses all six races: 15 ÷ 6 = 2.5.

Both averages count the other races at the points the boat actually scored, including codes such as DNS or DNF and penalties. They **leave out any race in which the boat was itself given an average** (a result marked as an average, see below) and any race with no points yet. Redress (`RDG`) and penalty scores in other races **do count**, at the points they gave. (A redress you typed in yourself, rather than with these buttons, is not marked as an average, so it counts like any other redress.)

To use one:

1. Click **Average to date**, **Series average** or **Series average without the last day**. The screen sets **Fin Code** to `RDG` and fills in **Pen Points**.
2. Check the figure. You can still type a different number.
3. Click **Save**.

### Keeping a Series average up to date

The figure is fixed when you save it, but a result saved from one of these buttons is **marked as an average**. The two series averages go out of date when more races are sailed, so run **Update Series Averages** on the [End of Day](end-of-day-processing.html) screen after the day's races are scored. It recalculates the marked averages in the class and day you choose, and lists each figure that changed. An Average to date only changes if an earlier race is corrected.

If you change the code or type different points yourself, the result is no longer marked as an average and End of Day leaves it alone. The edit screen says when a result is marked.

If you would rather decide the points another way (for example from the boat's position at the time of the incident, the third option in Appendix A9), just type them in **Pen Points** yourself.

## Sailing Champions League events

AVG and ATD are result codes in the SCL Scorer app: see [The SCL Scorer app](SCL_Scorer.html). Redress and penalties in an SCL event are given from the SCL dashboard, not from this screen: see [SCL for Administrators](SCL_for_Admins.html).

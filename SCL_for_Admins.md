---
layout: home
nav_order: 7
title: SCL for Administrators
---

# Sailing Champions League: running an event

This page is for the people who set up and run a Sailing Champions League (SCL) event: the event administrator and the chief scorer. Race officials who enter results use the [SCL Scorer app](SCL_Scorer.html). The scoring rules are explained under [Handicapping and Scoring Systems](handicaps-and-scoring.html).

***Contents***

* TOC
{:toc}

## How an SCL event works

Teams of sailors race in short races in identical boats. A **pairing list** says which team sails which boat in each race. The race officials record only the **order** in which the boats finish, plus a code (DNF, DNS, DSQ, OCS, RET or DNC) for any boat that did not finish. The system works out places, points and standings.

An event has a **qualifying series** and, if the class uses them, a **final series**. A class can also use the **semi-final format**, with a semi-final between the two (see [The semi-final format](#the-semi-final-format)). Everything is managed from the SCL screens of the workbench.

## Who can do what

| Role | What they can do |
|---|---|
| **Scorer** | Everything on this page: boats, classes, teams, pairings, adjustments, finals, access. Can also score. |
| **Recorder** | Enter results in the Scorer app for the classes they have been given. Cannot open the admin screens. |
| Administrator | Everything, once given access to the event and its classes. Only an Administrator can create an event or give people access to it. |

These are the usual workbench groups; SCL has none of its own. A person needs two things: to be in the right **group**, and to be **given access to the event and to each class** (Access screen). The person who creates an event or class, the event's chief scorer and the site administrator are given access automatically.

## Set up an event

1. **Create the event** (an Administrator does this). In the workbench choose *Create Event*, set the event type to **SCL**, and save. Open the event: you land on the SCL **Dashboard**.
2. **Boats.** Enter the boats supplied for the event: number (1 to 8, also the sail number), a colour name, the colour itself and an optional sponsor. These colours appear on the Scorer, the Display and the Board. A class that races six boats needs boats 1 to 6; a class that races eight needs 1 to 8.
3. **Classes.** Create a class (for example *Open*). Choose six or eight boats per race, whether the class has finals, the **series format** (standard, or semi-final), how many wins are needed (2) and whether the class appears on the public Board. In the standard format you also choose how many finalists (4 is usual) and the leader's head start (1). In the semi-final format you choose how many teams go straight to the final (2), how many sail the semi-final (6) and how many of those go through (2); there is no head start. The format and these numbers are fixed once the qualifying series is completed. You can add a **view** for a division (Women, Youth, Masters or Mixed): it ranks only the teams marked with that division in the team register.
4. **Teams.** The **Team register** holds every team and is reused from event to event: a short code (such as RSYS), name, club, divisions, contact details and a logo. You can import and export teams as CSV. Add teams to a class from the class's **Teams** page. Each team can have a **roster** (first name, family name and role) for the event: the Board shows these names to the public; contact details are never shown.
5. **Pairings.** On the class's **Pairings** page upload the pairing list (below).

How the register and a class's teams fit together is explained in [Teams: the register and the class](#teams-the-register-and-the-class).

## Teams: the register and the class

Teams live in two places, and it helps to keep them apart.

| | **Team register** | **A class's Teams page** |
|---|---|---|
| Where | The *Team register* tab at the top of the SCL screens | *Classes*, then the class, then *Teams* |
| What it lists | **Every team ever registered, for all events**. It is one shared list. | **Only the teams entered in that class**, that is, the teams in your event |
| What it is for | Looking after the teams themselves: new team, edit, logo, CSV import and export, deactivate | Choosing which teams race in this class, and their rosters |

The register is a pool you draw from. It does not change from event to event, so when you open the *Team register* you will see teams from earlier events as well as new ones. A team is only in your event once you add it to a class.

### Getting the teams into an event

1. **Put the teams in the register.** Either **import a CSV** on the *Team register* tab or press **New team** to add one. Teams that are already in the register from an earlier event do not need doing again.
2. **Add them to the class.** Open the class's **Teams** page. Under *Add teams from the register*, choose the teams (hold Ctrl, or Cmd on a Mac, to choose several) and press **Add to class**. Only teams that are not yet in the class are offered.
3. **Roster.** For each team press **Roster** to enter its sailors for this event.

A CSV import only adds or updates teams **in the register**. It does not enter them in the class: do step 2 afterwards. The CSV columns are `ShortCode,Name,Club,Divisions,ContactName,ContactEmail,ContactMobile`, with several divisions separated by a semicolon (`Women;Youth`). A short code that already exists is updated, a new one is created, and logos are never touched. If any row is wrong nothing is imported, and the page lists the problems.

To take a team out of a class use **Remove** on the class's Teams page. A team that is paired in a race cannot be removed.

### Changing a team

A team is one record shared by every event it has been in. If you edit its **name, short code or club** in the register, the change shows in **all** the events and classes the team is entered in, past ones included, and on their Boards and Displays. Edit the register for a real correction (a mistyped name, a club that has renamed itself). Do not reuse one team's record for a different team: add a new team instead.

### Deactivate and Reactivate

**Deactivate** (on the *Team register* tab) retires a team from the register, for example a club that has left the league.

- The team turns grey and its status reads *inactive*.
- It no longer appears in the list of teams you can add to a class, and cannot be added.
- Teams **already in a class are not affected**: their pairings, results and rosters stay exactly as they are.
- Nothing is deleted. **Reactivate** brings the team back at any time.

Deactivate does **not** take a team out of your event. For that, use **Remove** on the class's Teams page.

### Views such as Women

A **view** has no teams of its own. It shows the teams of its main class that are marked with the view's division (the *Divisions* column in the register), so enter the teams in the main class and give them the division.

## The pairing list

A CSV file with a header and one row per race, a team code in each boat column and a blank for an unused boat:

```
Race,Boat1,Boat2,Boat3,Boat4,Boat5,Boat6
1,RSYS,CYCA,RPYC,RQYS,RYCV,RPAYC
2,SYC,NCYC,GLYC,LMYC,MHYC,RMYS
3,RFBYC,RSAYS,RYCT,CYCSA,,CYCA
```

Qualifying races are numbered 1, 2, 3 ...; final races F1, F2 ... The upload is in two steps: the system **checks** the file and shows every problem with its line number (nothing is saved if there is any), then shows the **balance report** (races per team, how often each team sails each boat, who meets whom, back-to-back races) so you can judge the draw. Only then do you apply it. Races that already have results are left alone unless you tick both confirmation boxes.

**Typing the list in by hand.** If you do not have a file, use **Enter a pairing list by hand** on the Pairings page. It is a table with a row for each race and a column for each boat (the boat colours are in the headings). Choose whether the list is for qualifying, the semi-final or the finals, type the team code on each boat (a drop-down of the class's codes helps; capitals or lower case both work), and leave a boat empty if it is not used. Rows with no team are ignored, and **Add 10 more rows** gives you more. The race number is filled in for you and you can change it (the S or F of a semi-final or final race is added for you). **Check the list** then takes you to the same check, balance report and **Apply** step as an upload, so nothing is saved until you apply it. If the check finds problems, they are listed by race; use your browser's Back button to correct them, because it keeps what you typed.

The races on the Pairings page are in fold-away sections for **Qualifying**, **Semi-final** and **Finals**. They start closed, so the page is short: click a heading to open the list. The page remembers which ones you opened until you close the browser tab.

You can also swap two boats in a race, replace a team on a boat, and export the list again. Changing the pairing of a race that already has results clears those results, and the system asks you to confirm first.

## During racing

Race officials score in the Scorer app. From the workbench you can:

- **Open Scorer** (Dashboard or Races page) to sign in to the Scorer app without typing a password.
- Look at any race: who was entered, in what order, and the history of changes.
- **Abandon** a race, **restore** it, **clear** its results, or create a **re-sail** of an abandoned race (the re-sail of race 12 is 12R, with the same pairing, counted in its place).
- Give a team a **redress** (RDG: you set the points) or **penalty** (PEN: points added) with a comment. This is done here, in the workbench (Dashboard, *Races*, then the **Adjustments** button beside the race, or open the race and use the *Adjustments* box), by a person in the Scorer group or an Administrator, and not by a Recorder or in the Scorer app. Enter whatever points the protest committee awarded. (For a boat that is simply to be given its average points, the Scorer app has the code **AVG**, which shows as RDG.) An adjustment stays applied if the scorer saves the race again, and the standings update straight away.
- Watch the **Scoreboard** on the Classes screen, or open the full **Standings** (with a PDF).

The Dashboard shows, for each class, how many races are complete, the last race saved and by whom, and warnings (a race partly scored, a tie that blocks the finals, too few teams for the boats).

## Qualifying Series Completed

While the qualifying series is running, **every race a team has sailed counts** and nothing is dropped. Teams may be on different numbers of races, so the table is provisional.

When the qualifying races are finished, use **Qualifying Series Completed** (Classes screen or the class's Finals page). This:

1. **Normalises** the table: each team counts only as many races as the team that sailed the fewest, and later races are shown in brackets.
2. Fixes the **ranking**: the top teams become the finalists and the leader starts the finals with the head start.

The page shows the normalised table next to each team's total for all races, so you can check before you confirm. It will not complete while a race is only partly scored. If two teams are level across the last finalist place, or for the lead, you must put them in order yourself before it will complete (in the semi-final format, see below). You can **reopen** the series as long as no final race (or, in the semi-final format, no semi-final race) has been scored.

**Completing locks the qualifying races.** Once the series is completed, no qualifying race can be changed (results, redress or penalties, abandoning, clearing, re-pairing) until you reopen it. To correct a mistake, reopen the series, make the correction and complete it again.

## Completing the qualifying series

On the class's **Finals** page press **Qualifying Series Completed** when qualifying is over: it need not be after every scheduled race (for example, a series cut short at 17 of 24 races). The page shows the standings first.

If all teams have sailed the same number of races you simply confirm. If they have not, the page shows how many teams sailed how many races, and for every team its result under two options, with its rank, its total and which teams would be finalists under each:

- **A. First races:** every team counts only its first *N* races, *N* being the fewest any team has sailed.
- **B. Average points:** every race counts; a team with fewer races than the most-raced team is scored at its average points per race times that number of races.

The page says if the options give different finalists. Choose one, tick the confirmation box and press the button. If two teams are tied for a finalist place or for the lead, you give each a different position (the page shows this for each option). Completing fixes the finalists: the top teams (4 by default, set on the class) go through and the leader starts with the head start. Qualifying races that were not sailed are hidden from the Scorer, the Display and the Board. You can reopen the series until a final race has been scored; then the hidden races come back.

## Finals

After the series is completed, upload the finals pairing list (final races F1, F2 ...): every finalist must be in every final race. The finals end as soon as one team has won the required number of final races (the leader's head start counts as a win). Finalists are ranked by the **sum of their points in the final races**, with no drops and no tie-breaks; the winner is first. No further final races can be scored once there is a winner.

## The semi-final format

In a class that uses the semi-final format the series has three stages: qualifying, a semi-final and the final. With 12 teams on 6 boats the usual settings are: the top 2 teams go straight to the final, the next 6 sail the semi-final, and 2 of them go through. Everything below happens on the class's **Finals** page and **Pairings** page.

1. **Complete the qualifying series** as above. Because the qualifying position decides the boats and breaks ties later, **every tie in places 1 to 8 must be put in order by you** (the page shows each tie and lets you give each team a different position). Ties from 9th place down do not matter. The page shows where each team goes: *Final*, *Semi-final* or neither.
2. **Upload the semi-final pairing list** (races S1, S2 ...; every semi-finalist in every race). On the Pairings page, **Suggest a pairing list** gives you a CSV to start from: semi-finalists who were afloat in the last qualifying race keep their boat, and the others take the remaining boats. Whether there are boat changes is your decision; edit the list as you need. Twelve rows are enough unless races are abandoned.
3. **During the semi-final** the Scorer scores S1, S2 ... as usual. The first team to win the required number of races (two) **qualifies and leaves**: its boat is empty in the later races, and the Scorer, Display and Board show five boats, then four. The semi-final is decided when two teams have qualified. Further semi-final races cannot be scored.
4. **Semi-final Completed.** When the semi-final is decided (or when you want to stop it early, for example because of the weather), press **Semi-final Completed** on the Finals page. The page first shows what completing it now would give: who goes to the final and the order of the others. If the semi-final is not decided, completing it closes it early: the places still open go to the semi-finalists with the most wins, then the fewest points, then the better qualifying position. Completing locks the semi-final.
5. **Upload the final pairing list** (F1, F2 ...; the four finalists in every race). **Suggest a pairing list** keeps the teams that came through on their boats and puts the direct finalists on boats left by the teams that did not go through. Five rows are enough unless races are abandoned.
6. **The final.** The first team to win the required number of races wins the event. Nobody has a head start. The others are placed by their points up to the deciding race, and ties are broken by qualifying position.
7. **Final Completed.** Press it when the final is decided (or to stop it early: the winner is then the finalist with the most wins, then the fewest points, then the better qualifying position). The page shows the ranking first.
8. **Overall ranking.** The Finals page, the standings page and the PDF show the overall ranking: 1st the winner of the final; the other finalists; then the semi-finalists who did not go through; then everyone else in qualifying order.

**Changing your mind.** Each completed stage is locked. **Uncomplete the final** to change it. **Uncomplete the semi-final** is possible until a final race has been scored (the final's pairing list is deleted, because it depended on the result). **Reopen the qualifying series** is possible until a semi-final race has been scored (the semi-final and final pairing lists are deleted).

**Redress.** In the semi-final and the final a redress can award points but cannot count as a win: a win is first place on the water.

**The Results website.** The semi-final format has its own results template. Ask the person who looks after the event settings to set the event's **Template** to `scl2026semi` in *Event details* (the Dashboard reminds you if it is not). The event's results page then shows the stage each class is in, the podium once the final is decided, and links to the Board's *Semi-final*, *Final* and *Overall* pages.

## Display and Board

- **Display** for a big screen: `https://sailingscoreboard.com/scl/display/<class number>`. See [SCL Display and Board](SCL_Display_and_Board.html).
- **Board** for phones: `https://sailingscoreboard.com/scl/board/`.

Both show only events that are **Published** and classes with the public board switched on, and need no login. The Dashboard has a button for each.

## Giving people access

On the **Access** screen you can see who has access to each class. An Administrator uses the existing access screen (button on that page) to add or remove people. People who run the event belong in the *Scorer* group and people who only enter results in the *Recorder* group.

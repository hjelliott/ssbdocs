---
layout: home
nav_order: 9
title: SCL Display and Board
---

# SCL Display and Board

Two public pages show a Sailing Champions League class live. They need no login and update by themselves.

***Contents***

* TOC
{:toc}

## The Display (big screen)

Open `https://sailingscoreboard.com/scl/display/<class number>` on the computer that drives the screen, and press the **Full screen** button (it hides itself, and the mouse pointer, after three seconds without movement). The class number is shown in the address of the class's Board page, and the workbench Dashboard has a **Display** button for each class.

It is designed for a 1920 by 1080 screen and scales to fit any screen.

**During qualifying** the left side is the leaderboard: rank, team logo, code and name, the number of races raced and the total points. While the qualifying series is running the list is ordered by races raced (most first) and then by total, because a team that has raced less always has fewer points; no rank is shown yet. Once the series is completed the list is in rank order with the rank. Individual race scores are not shown on the Display (a qualifying series can run to 40 or 50 races); they are on the Board. A long leaderboard changes page every ten seconds. The right side shows the **last race** in finishing order, a line for a race that is being scored now, and the **next races** with each boat's team.

**During the semi-final** (classes that use the semi-final format) the leaderboard is replaced by the semi-final: each semi-finalist with its qualifying position, its wins (filled circles are wins, empty circles are wins still needed) and its points, a note saying *Through, qualified after S3* or *Out*, the teams that went straight to the final, and the latest semi-final races with the boats that raced (five, then four, once teams have qualified). When the semi-final is decided it says so.

**During finals** the leaderboard is replaced by the finals: each finalist with its place, its wins (a diamond marks the leader's head start, filled circles are wins, empty circles are wins still needed) and its points, the final races so far, the next final race, and, once decided, a **winner** banner. The qualifying ranking is shown small beneath; in the semi-final format it is replaced by the **overall ranking** (places are shown as a dash until they are decided).

When a new result arrives the rows that changed are highlighted for five seconds. The small *Updated* time shows when the screen last heard from the server; if it cannot reach the server for a while it says so and keeps showing the last results.

### Options

Add them to the address after a question mark, for example `/scl/display/90001?next=5&theme=light`.

| Option | Effect |
|---|---|
| `next=5` | How many next races to show (1 to 8). |
| `theme=light` | A light background instead of the dark one. |
| `rotate=0` | Do not change pages; stay on the first page of the leaderboard. |

## The Board (phones)

Open `https://sailingscoreboard.com/scl/board/` for the list of published events and their classes, or go straight to a class: `https://sailingscoreboard.com/scl/board/<class number>`. It is made for phones and works on any screen.

- **Standings:** the leaderboard. Tap a team to see its race-by-race scores and its sailors (names and roles only).
- **Upcoming:** the series reads upwards, so the numbers run 1, 2, 3... up the page: at the top the **next races** (up to six, marked *Pending*) with each boat's team, the furthest first, then the race being scored now, then every race sailed (marked *Completed*), newest first, with the finishing order. Tap a race to open or close it.
- **Schedule:** every qualifying race in order, 1 to the last, as a table with one column for each boat (the boat's colour at the top) and the team that sails it. A tick marks a race that has been sailed. Choose **My team** to show only your team's races, with your team highlighted. **Download PDF** makes a printable A4 copy of the schedule (or of your team's races) that you can save to your phone or print. The semi-final and final races are not in the schedule: their pairings are made as teams qualify.
- **Semi-final:** (semi-final format only) appears once the qualifying series is completed: who has qualified, wins, points and the semi-final races.
- **Finals:** appears once the qualifying series is completed (in the semi-final format, once the finalists are known).
- **Overall:** (semi-final format only) the overall ranking and the stage that decides each place; a place reads *to be decided* until that stage is over.

Until the qualifying series is completed the standings are labelled **Provisional**: every race counts, so teams that have sailed more races have more points. So that the list is fair, the Board lists teams the same way the Display does: by races raced (most first), then by total points (fewest first), with each team's number of races shown, and no rank number until qualifying is completed. Afterwards each team counts the same number of races, and the scores of the races left out are shown faded on the Board (the Display shows only the totals).

Every page has its own address, so you can send a link to a class, a tab or a team. The Board checks for new results every ten seconds while the page is open.

## What is shown

Only events that are **Published** and classes with the public board switched on appear. Contact details are never shown.

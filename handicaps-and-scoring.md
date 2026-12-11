---
layout: home
nav_order: 6
title: Handicapping and Scoring Systems
---
# Handicapping and scoring systems

SailingScoreBoard works out a race result in two steps:

1. **Handicap (time classes only).** Each boat's elapsed time (ET) is converted to a corrected time (CT) using the class's *handicap system*. Boats are ranked by CT, fastest first.
2. **Scoring.** The finishing place becomes race points using the class's *scoring system*. Race points are added up over the series, discards are applied, and ties are broken.

You choose both on the class. A class's **result type** decides whether step 1 applies:

| Result type | How results are entered | Handicap used? |
|---|---|---|
| **Time** | Finish times. Elapsed and corrected times are calculated. | Yes |
| **Place** | Finishing places typed in directly. | No |

All the scoring systems are low-point: the lowest series total wins.

---

## Handicap systems

Elapsed time is measured in seconds from the boat's start (the race start, or the boat's own start time if one is recorded) to its finish. Multi-day races are supported. Corrected times are rounded to the nearest second, except RVPY, which is rounded to 0.1 s.

If two boats have the same corrected time, they share the same place. Each gets the average of the points for the places they occupy.

### Fixed handicaps

The boat's handicap number stays the same for the whole event. Changing a handicap on an entry recalculates all of that boat's races.

| System | Handicap number | Corrected time | Typical use |
|---|---|---|---|
| **Fastest time, no handicap** | none | CT = ET | Scratch results from a Time class |
| **TCF multiplier** | TCF, e.g. 1.025 | CT = ET × TCF | IRC and other time-on-time ratings |
| **HKPN** | HK Performance Number, e.g. 1000 | CT = ET × 1000 / HKPN | Hong Kong dinghy and keelboat fleets |
| **Portsmouth Yardstick (PYC)** | PN, e.g. 1000 | CT = ET × 1000 / PN | Dinghy club racing |
| **YTC Rating (YTC)** | Rating, e.g. 1000 | CT = ET × 1000 / rating | Calculated exactly as PYC |
| **Royal Varuna PY (RVPY)** | PN | CT = ET × 1000 / PN, to 0.1 s | As PYC, with times shown to the tenth of a second |
| **Texel (TR)** | Texel rating | CT = ET × 100 / TR | Texel-rated boats |
| **Time subtraction** | Minutes (decimals allowed) | CT = ET − (minutes × 60) | Simple time-on-distance allowances |

Higher TCF means a faster boat. For HKPN, PYC, YTC, RVPY and TR a higher number means a slower boat, so a boat with a higher number gets a bigger allowance.

### Dynamic handicaps

The handicap changes as the series goes on. Each race is corrected with the boat's **current** handicap. After each race, the race officer runs **Adjust Handicaps**. That calculates the handicap each boat will use in the *next* race. Boats that did not finish keep their current handicap.

Race 1 uses the entry's starting handicap, which is saved as the boat's *base* TCF. From race 2 on, each race picks up the handicap calculated after the previous race.

If you correct a boat's TCF on the **Edit Result** screen for a race, that race keeps the value you typed (it is not replaced by the starting or previously calculated handicap). That includes 0 (or a negative number), which is valid for Time Subtraction. Clearing the field goes back to the entry's TCF, or the calculated one for dynamic handicaps.

#### IRC National Handicapping (`ircnhc`)

Corrected time is ET × TCF. The adjustment is the original (pre-2015) NHC method:

1. Work out the TCF each finisher *achieved*: the TCF that would have made its elapsed time equal to the fleet's, scaled so the finishers' TCFs still add up to the same total.
2. Move the boat's TCF part of the way towards the achieved TCF. Race 1 moves it 60% of the way. From race 2, it moves 60% of the way up and 50% of the way down.
3. Limit the result to within ±10% of the boat's base TCF. Beyond that limit, the overshoot is reflected back.

#### 2015 National Handicapping (`nhc2015`)

Corrected time is ET × TCF. It follows the 2015 NHC method, which takes more account of unusual performances:

1. Work out each finisher's achieved TCF, then compare it with the old TCF to give a *comparison value*.
2. Calculate the mean and standard deviation of the comparison values across the fleet.
3. A boat inside the normal band moves towards its achieved TCF by a set proportion. A boat outside the band is an extreme performer. Its movement is reduced, and it is left out of the benchmark used for the other boats.
4. Scale all the new TCFs so their total equals the total before the race.

The proportions and the number of standard deviations for "extreme" are set per class. The class fields are **NHC OP/UP factor** and **NHC OP/UP count**. Both factors default to 0.3 and both counts to 1.

#### World Sailing Empirical (`wsemp`)

Corrected time is ET × TCF. After a race:

1. Take the corrected times of the finishers. Leave out the fastest 20% and the slowest part of the fleet, and average what is left. This gives the *standard corrected time* (SCT).
2. For each finisher, the TCF it achieved is SCT / ET. The new TCF is `old TCF + PM × (SCT / ET − old TCF)`.
3. PM is the adjustment weight. It is `max(1 / n, 0.2)`, where n is the number of races the boat has finished (never more than the race number). So the first race moves the TCF all the way, and the weight settles at 0.2 from the fifth race. The officer can override PM on the adjust form.

All boats must have finished or been given a code before adjusting.

**Status:** the *Adjust Handicaps* button runs `ircnhc` and `nhc2015` only. The World Sailing Empirical calculation is in the code (`AdjustWSEMP`). It is not offered by the standard adjust action (the `wsemp` case is commented out in `Race::AdjustIRCHandicaps`), so check it is reachable before promising it to an event.

---

## Scoring systems

For every system, a boat that finishes scores its finishing place. Place is by corrected time in a Time class, or the entered place in a Place class. Non-finishers get the system's default points (see the table). The scoring system is set on the class.

| Scoring system | Non-finisher points (DNF, DNS, OCS, DSQ and so on) | Notes |
|---|---|---|
| **Appendix A4 Low** (default) | Boats entered in the class + 1 | The standard low-point system |
| **Appendix A5.2** (RRS 2025–28) | Boats entered + 1 | Same figures as A4 Low |
| **Appendix A5.3** (RRS 2025–28) | **DNC:** boats entered + 1. **Everything else:** (boats entered − DNC boats) + 1 | Scores depend on the other results in the race, so they are recalculated whenever a result is saved |
| **ACYC A9** | Boats that finished + 2 | The ACYC modified A9 |
| **Kiteboard PKC11** | Boats entered + 1 | The winner of a race scores **0.7** points instead of 1. Other places score as normal |
| **Appendix B8** | Boats entered + 1 | Race scoring is as A4. The series tie-break is modified (see below) |
| **Sailing Champions League (SCL)** | Teams paired in that race + 1 | Team racing in supplied boats. Scored by its own rules, set out in [Sailing Champions League scoring](#sailing-champions-league-scoring) below |

**Time limit expired (TLE).** A boat with the TLE code scores finishers + 1, whichever scoring system the class uses. This follows the sailing instructions, not the scoring system.

### Result codes and adjustments

- **Penalty or adjusted scores:** `PEN`, `RDG`, `DPI`, `FPA` and `SCP` can carry *penalty points*, which replace the calculated score.
- **Redress and penalties awarded by the jury leave the other boats alone** (from December 2026). When the *Other boats unchanged* box is ticked on the Edit Result screen, which it is by default for a new adjustment, the boat scores its penalty points and is listed under its code (`RDG`, `PEN`...) in points order, next to the boats that have the same points. Every other boat keeps the place and points it earned on the water, so a boat that finished 10th and is given 3 points leaves nobody else moved: the boat that finished 11th is still 11th. Clear the penalty points (and set the code back to `FIN`) and the boat returns to where it finished.
- **Average points as redress.** There are no `AVG` or `ATD` codes in ordinary events; those belong to [Sailing Champions League](#sailing-champions-league-scoring) events only. To give a boat an average, give it `RDG` with the average as its penalty points. On the Edit Result screen, a box called *Average points (for redress)* works the figures out from the boat's other races in the class and offers two buttons: **Average to date** (only the races before this one, the usual choice) and **Series average** (all its other races). Both count the other races at the points they scored (including codes such as DNS or DNF, and penalties), leave out races that were themselves given `RDG` or have no points yet, and round to one decimal place with halves going up. Pressing a button sets the code to `RDG` and fills in the penalty points. Check the figure, then Save. **The figure is fixed when you save it**, but a result saved from one of these buttons is *marked* as an average, and the **Update Series Averages** button on the *End of Day* screen recalculates the marked averages in the class and day you choose on that screen (every class of the event, or every day, if you leave them on *All*). Each average counts all the boat's other races whichever day they were on, so choose *All Days* to bring a whole series up to date. Run it after the day's races are scored and the report lists each figure that changed; boats with no other race to average are left alone. An Average to date only changes if an earlier race was corrected. If you change the code or type different points by hand, the marker is cleared and End of Day leaves that result alone.
- **Older adjustments.** A result adjusted before this option existed is not ticked, and it scores as it always did: a penalty place pushes the other boats down so that no two boats share it, and in a timed class a boat given penalty points drops out of the finishing order and the boats behind it move up. Untick the box to score a new adjustment that way.
- **Disqualifications and other non-finishers.** A boat that finished and is then scored `DSQ`, `OCS`, `DNF` and so on does leave the finishing order, so the boats behind it move up one place. In a class scored by place this happens when the code is changed; results already entered are not re-shuffled.
- **Non-discardable:** `DNE` and `DGM` can never be discarded.
- **Entrants:** only boats still entered in the class count towards "boats entered".

### Series totals and discards

- **Number of discards.** Either a fixed number, or a drop string made of `races:discards` pairs such as `4:1 8:2`. With a drop string, the number of discards is the one for the largest race count not above the number of races *published* so far. Races that are not published, or are abandoned, are not scored.
- **Total.** Race scores are added up. The worst scores are discarded, up to the number allowed, but non-discardable scores always stay in.
- **Tied totals.** The tie is broken as in RRS A8:
  1. Compare the boats' scores in order, from best to worst, after discards. The lower score at the first difference wins.
  2. Any non-discardable scores are compared next.
  3. If still tied, the boat that scored better in the last race wins.
- **Appendix B8 tie-break.** The comparison also includes the discarded scores. It starts with the best discarded score, then the full list of scores before discards.
- **Place.** Boats with the same total and the same tie-break are shown with the same place. The next place after a tie is the next consecutive number.
- **All DNC.** A boat with DNC in every race is flagged so the results can show it as not competing.

---

## Sailing Champions League scoring

Sailing Champions League (SCL) is a team event sailed in a small fleet of identical boats. A pairing list says which team sails which boat in each short race. The Race Official records only the order in which the boat numbers finish, and the system turns that into team places. SCL classes use their own scoring rules, which differ from the systems above. They are set up and managed from the SCL screens, not from the ordinary class and race screens, and their results are entered in the SCL Scorer rather than on the finish sheet. The Results website, the REST interface and the printed reports show the SCL qualifying table in the usual layout.

**Race points.** A team scores its finishing place. A boat with a code (DNF, DNS, DSQ, OCS, RET, DNC, AVG or ATD) does not use up a place. Instead it scores **the number of teams paired in that race, plus one**, except **AVG** and **ATD**, which score the team an **average**. **AVG** is the average of the team's points in all the other completed qualifying races of the series, including later ones (so it changes as the team completes more races, until qualifying is completed, and scores like a DNC until the team has completed one). **ATD** (average to date) is the average of its points in the completed qualifying races before this one (and is refused when there are none). Both count finishes, codes such as DNS or DNF and penalties at the points scored, leave out races in which the team's score was itself an AVG, ATD or redress, and are rounded to one decimal place with halves going up. Because they are just standard ways of working out a redress, both are **shown as RDG**. It is only available in qualifying races, and a team needs an earlier race to be averaged. For example, if boats 3, 5 (OCS), 1 and 2 are recorded in that order in a race with four teams, boat 3 is 1st, boat 1 is 2nd, boat 2 is 3rd, and boat 5 scores 5 points.

**Qualifying series.** Only complete races count. Partial and abandoned races never do. A race that is abandoned can be sailed again as a *re-sail* (for example race 12R), which counts in its place.

**Teams on different numbers of races.** While the qualifying series is running, every race a team has sailed counts and nothing is dropped, so a team that has sailed more races will have more points. When an administrator marks the qualifying series as completed and the teams have not all sailed the same number of races, the administrator chooses how the teams that sailed fewer races are scored, after seeing what each choice gives:

- **First races.** Each team counts only as many races as the team with the fewest (among teams that have sailed at least one); a team's later extra races are left out and shown faded.
- **Average points.** Every race counts. A team that sailed fewer races than the team with the most is scored at its average points per race multiplied by the number of races of that team, so all teams are compared over the same number of races. Teams are ranked on the exact average.

When every team has sailed the same number of races there is nothing to choose. Qualifying races that were never sailed are hidden once the series is completed. If the series is reopened they come back.

**Tied totals.** Lowest total wins. Ties are broken as in RRS A8, using the races that count (every race sailed, for the average method):
1. Compare the teams' scores in order, from best to worst. The lower score at the first difference wins.
2. If still tied, compare the scores in the last race, then the race before it, and so on.

Teams that are still equal share the place, and the next place after a tie skips the shared places (for example 1, 1, 3).

**Completing the qualifying series locks it.** Once an administrator marks the qualifying series as completed, no qualifying race can be changed (results, redress or penalties, abandoning, clearing or re-pairing) until the administrator reopens the series. The same applies to the semi-final and the final in the semi-final format, below, once they are completed.

**Redress and penalties.** An administrator or a Scorer can give a team stated points for a race (redress, shown as RDG) or add penalty points. Both carry a comment, are marked on the displays, and stay in place if the Scorer later corrects the race.

**Finals.** After qualifying, an administrator marks the qualifying series as completed. The leading teams (four by default) go through to a final series. The qualifying leader starts with a head start of one race win (the default). The winner of each final race gets one win, and the first team to reach the number of wins required (two by default) wins the event. The finalists are ranked by the sum of their points in the final races, with no drops and no tie-breaks, so teams with the same total share a place. When a team wins the required number of final races the finals stop; that team wins the event and the other finalists are ranked by their total points up to that point. Teams that did not reach the finals follow, in qualifying order. If teams are tied across the last finalist place, or for the lead, the administrator must decide the order before the finals can start. No further final races can be scored once a winner is decided.

**The semi-final format.** A class can instead use a format with a semi-final between qualifying and the final. Qualifying, its scoring and the completing step are as above, with one difference: because the qualifying position decides the boats and breaks ties later, **every tie in the places that go on** (the direct finalists and the semi-finalists) must be put in order by the administrator before the qualifying series can be completed. With the usual settings (12 teams, 6 boats): qualifying places 1 and 2 go straight to the final, places 3 to 8 sail the semi-final, and places 9 onwards are final in qualifying order. Nobody has a head start in either stage.

- *Semi-final.* The six semi-finalists race together, each race scored as above (a boat with a code scores the number of teams in that race plus one). A team that wins the number of races required (two by default) **qualifies for the final and leaves**; its boat is empty in the later races, so the races have five boats, then four. The semi-final ends when two teams have qualified. The other semi-finalists are placed by their total points over the races up to and including the last one (they all sailed the same races), and ties are broken by qualifying position.
- *Final.* The two direct finalists and the two teams that came through the semi-final. The first team to win the number of races required wins the event. The others are placed by their total points up to and including the deciding race, and ties are broken by qualifying position, so no two teams share a place.
- *A win* is first place in a race on the water. A redress can award points in the semi-final and the final, but cannot count as a win.
- *Stopping early.* An administrator can complete the semi-final or the final before it is decided (for example because of the weather), after seeing the resulting ranking. In a semi-final closed early, the places still open go to the semi-finalists with the most wins, then the fewest points, then the better qualifying position. In a final closed early the winner is the finalist with the most wins, then the fewest points, then the better qualifying position. Every race sailed counts.
- *Overall ranking.* 1st the winner of the final; 2nd to 4th the other finalists by their final points; 5th to 8th the semi-finalists who did not go through, by their semi-final points; 9th onwards in qualifying order.

Both the semi-final and the final are sailed from a pairing list that an administrator uploads (a suggested list is available to start from). The Results website, the REST interface and the printed standings show the overall place beside the qualifying table.

**Sub-classes.** A sub-class such as Women is ranked from the main class's results for the teams in it. Boats are not re-placed within the races.

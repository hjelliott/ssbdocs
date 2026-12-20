---
title: Locking a Class
parent: For Scorers
nav_order: 5
---

* TOC
{:toc}

## Overview

When a class has finished its regatta and the results are final, a Scorer can **lock** the class. A locked class's results are frozen: nobody can change its races, results, entries or settings until it is unlocked. The results stay on the results website exactly as they are, and nothing there shows that the class is locked.

The lock is mainly a reminder to the scorer that the results are finished, and a stop for anyone else working on the event. It protects the results from a mistaken edit, and from buttons such as **End of Day** that work on every class of the event at once.

- **Scorers and Administrators** can lock and unlock a class.
- **Recorders** can do neither, and they can't change a locked class.
- A locked class blocks everyone, Administrators included. To change anything, unlock it first, make the change, then lock it again.
- Sailing Champions League classes are not locked this way. They have their own lock when a series is completed (see [SCL for Admins](SCL_for_Admins.html)).

## Locking a class

1. On the [Class Dashboard](Class_Dashboard.html), click the open padlock next to the class.
2. The Lock page shows what will be locked, and anything that looks unfinished:
   - races that are still **Provisional**. Leave **Set the Provisional races to Final as well** ticked to make them Final as you lock;
   - boats with no result in a published race;
   - races still in *Planning* that already have results.
   These are warnings only. You can still lock.

   ![Lock page](images/lock-class.png)

3. Give a **reason**. The first time a class is locked, the box already says **Series completed**.
4. Press **Lock**. The padlock on the Class Dashboard closes, the class's edit, delete and status buttons are greyed out, and its add-race button is gone.

## Subclasses

Locking a class also locks every [subclass](Sub_Classes.html) under it, with the same reason. Unlocking the class unlocks them again.

A subclass can be locked on its own while its parent class is open. But while its parent is locked, it can only be unlocked together with the parent: its Lock page says so and links to the parent.

## Unlocking a class

For example, when a late redress hearing changes a result:

1. Click the closed padlock next to the class.
2. Say **why** you are unlocking it, for example *Redress for 123 in race 4 after a hearing*. A reason is required.
   ![Unlock page, with the history of the class's locks](images/unlock-class.png)

3. Press **Unlock**, make the change, then lock the class again. The reason box is empty when you lock it again, so you can say what changed, for example *Redress applied*.

## What a lock stops

While a class is locked, the workbench refuses, with a message that says who locked it, when and why:

- entering, editing, deleting or re-calculating results, including Click to Finish, the finish sheets and CSV imports (rows for a locked class are skipped and counted);
- adding, editing, publishing or deleting races, and loading parent results into a locked subclass;
- adding, editing, moving or deleting entries, renumbering bow numbers and changing handicaps;
- editing, hiding, moving or deleting the class, and deleting the event;
- **End of Day** buttons: they carry on for the other classes and list the locked classes they skipped.

Viewing and printing results, entry lists and reports work as usual. Copying a locked class is allowed, and the copy starts unlocked.

## History

The Lock page lists every lock and unlock of the class: when, who and the reason.

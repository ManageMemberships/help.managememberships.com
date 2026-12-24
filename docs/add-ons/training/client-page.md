---
sidebar_position: 4
---

# A Client's Training Page

Each client has a page with their program, their logs and their progress. You can open it in any of these ways:

- click **View** on the **Clients** tab
- click a workout on **Recent workouts**
- click **Open** on **Needs attention**

Trainers can open their own clients' pages. Owners and managers can open anyone's.

:::note Beta
Training is marked **Beta** in the app, so things may change.
:::

---

## The Header

The header shows:

- the client's name and membership level
- their program, marked **Personal plan** if it's a personal one
- the current week, for example *Week 2 of 4*
- their last workout

It has two buttons:

- **Edit plan**, to change this client's plan only (see [below](#edit-plan-personal-plans))
- **Change program**, or **Assign program** if they have none

The tabs are **Logs**, **Progress**, **Body weight & photos**, **Maxes** and **Equipment**.

![A client's page header: program, week, last workout, Edit plan and Change program](/img/training/client-page-header.png)

---

## Logs

The left side lists the program **week by week**, newest first. The current week is marked **Now**. A week can show:

- a green check when every workout was logged
- an amber number for missed or partly logged workouts
- **Opened early**
- an opening date, such as *Opens 23 Nov*, for a week that isn't open yet

Each day shows **Logged**, a count such as *2 of 5*, **Today**, **Upcoming** or **Not logged**. Click a day to see that workout.

![The program week by week, with the current week marked Now](/img/training/client-page-logs.png)

### The workout

The workout card shows:

- chips such as **All 5 logged**, **1 PR**, **Felt: Hard** and **Readiness 3.8**
- each exercise's **Planned** sets next to what the member logged in **Set 1**, **Set 2** and so on, for example *135 lb × 8 · RPE 9*, *45 sec* or *500 m*
- reps in amber when they are below that set's plan, and a time or distance in amber when it falls short of its plan
- *≈ 285 lb max* after an AMRAP set, the set's [estimated max](training-maxes.md#amrap-estimated-max)
- a **PR** badge on a personal record
- the **Member note**, if they wrote one
- the comments and **Thumbs-up** for this workout. See [Comments and Thumbs-up](follow-up.md#comments-and-thumbs-up).

On a wide screen you also see **Best weight** (with a chart), **Personal records** and **Body weight** cards. For an exercise that isn't measured by weight, the first card reads **Best reps**, **Best time** or **Best distance**.

![A logged workout: planned sets next to each logged set, PR badges and the AMRAP estimate](/img/training/client-page-workout.png)

Planned weights on rows based on a lift are worked out from the client's training max. A workout that's already saved keeps the max it was planned with, though changes to your rounding settings or the program's sets still apply. See [Saved workouts keep their max](training-maxes.md#saved-workouts-keep-their-max).

### Open week now

Each week opens for members on its Monday. To let a client start the next week early, click **Open week N now**, then **Open week N**. They can see and log it straight away. They aren't notified, and only the next locked week can be opened.

![Confirming Open week 4 now for a client](/img/training/client-page-open-week.png)

### Ended programs

An ended program opens read-only, and its comments are closed. If exercises were removed from the program after the client logged them, those logs are listed under **Logged for exercises no longer in the program**.

![An ended program opened read-only, with comments closed](/img/training/client-page-ended-program.png)

---

## Progress

The **Progress** tab shows every exercise the client has logged, across all their programs, with their personal records and best set. Click an exercise to see a chart and its full history (**Date**, **Program**, **Sets**, **Best**).

![One exercise's chart and history on the Progress tab](/img/training/client-page-progress.png)

If readiness check-ins are on, a **Readiness** chart shows each workout's score. The dashed line is your low-readiness threshold.

![Readiness chart with the dashed low-readiness line](/img/training/client-page-readiness.png)

A **personal record (PR)** is a set that beats every earlier day in one of these ways:

- a heavier weight for the same number of reps
- the heaviest weight yet
- for exercises without weight, more reps
- for exercises measured by time, the longest time yet
- for exercises measured by distance, the farthest distance yet (1.5 km beats 1,400 m, but 100 ft doesn't beat 50 m)

The first day an exercise is logged is never a PR, and a tie is never a PR. Times are charted as minutes and seconds, and distances in the unit last used.

---

## Body Weight

The **Body weight & photos** tab shows a chart and every weigh-in, with who added it.

![Body weight chart, every weigh-in including one added by a coach, and the Add a weigh-in form](/img/training/client-page-body-weight.png)

To add a weigh-in:

1. Fill in the **Date** (up to today), the **Weight** and the **Unit** (lb or kg).
2. Click **Save weigh-in**.

If there's already a weigh-in on that date, it's replaced. Use **Edit** or **Delete** on a weigh-in to change or remove it.

Weights can be 44 to 882 lb (20 to 400 kg). Members can also add their own weight on My Training.

---

## Maxes

Save the client's training max for each lift here. Planned weights on rows that are based on a lift are worked out from it.

The **Training maxes** card shows each lift's current max, who set it and when, and a **History** of every entry, including deleted ones. A max updated from a [performance flag](performance-flags.md) is marked *from a performance flag*. See [Saving a Client's Training Max](training-maxes.md#saving-a-clients-training-max).

![Training maxes card with history, including a max from a performance flag and a deleted entry](/img/training/client-page-maxes.png)

---

## Equipment

The **Equipment** tab shows what the client can train with and how many days a week they want to train. You can fill it in or change it for them, then click **Save equipment**. Exercises they can't do with their equipment show **Missing:** on the **Logs** tab and in **Edit plan**. See [Equipment Lists and Warnings](equipment.md).

---

## Edit Plan (Personal Plans)

Normally everyone on a program follows the same plan, and changing the program changes it for all of them. To change the plan for **one client only**:

1. On their page, click **Edit plan**.
2. When asked **Edit \{name\}'s plan?**, click **Edit plan**. This makes a **personal copy** of their program, and their logs move onto it.
3. The program builder opens for their plan. Change their weeks, days, exercises and sets, then click **Save plan**.

![Confirming Edit plan, which makes a personal copy of the program](/img/training/client-page-edit-plan.png)

What to know about personal plans:

- The original program (the **template**) and everyone else on it don't change. Later changes to the template don't reach this client.
- The client sees no difference. The plan keeps the program's name and description.
- You can't change the name, length or description of a personal plan. **Copy week** changes only this client's plan.
- A personal plan doesn't save itself. Click **Save plan**, or **Save to all weeks** to make the same changes in the plan's other weeks too (see [Save to all weeks](programs.md#save-to-all-weeks)).
- The **Personal plan** card shows which weeks differ from the template.
- **Reset week N to template** puts a week back to the template's version. It shows **Already started** once the client has logged, checked in, written a note or commented in that week.
- Personal plans don't appear on the **Programs** tab. If you assign a new program with **Replace their current program** ticked, the personal plan ends and its history is kept.

To keep editing the same plan later, click **Edit plan** again.

![A personal plan in the builder: the Personal plan card and Reset week 4 to template](/img/training/client-page-personal-plan.png)

---

## Related

- [Clients and Assigning Programs](clients.md)
- [Training Maxes and Weight Ranges](training-maxes.md)
- [Recent Workouts, Comments and Needs Attention](follow-up.md)
- [Performance Flags and Flag Rules](performance-flags.md)
- [Equipment Lists and Warnings](equipment.md)

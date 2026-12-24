---
sidebar_position: 2
---

# Exercise Library and Demo Videos

The **Exercises** tab is your gym's exercise library. Coaches pick from it when they build a program. Every gym starts with a set of **default** exercises, named equipment first, such as *Barbell Bench*. You can add your own (**Custom**) exercises too.

Any coach can add exercises, archive them and add videos.

:::note Beta
Training is marked **Beta** in the app, so things may change.
:::

---

## Finding Exercises

Go to **Add-ons → Training → Exercises**.

- **Search exercises** by name, muscle group or equipment.
- Use the **Active**, **Archived** and **All** chips.
- Use the source menu: **All sources**, **Default** or **Custom**.
- Sort by name, muscle group or equipment.

![The exercise library with search, filter chips, source menu and sort](/img/training/exercises-library.png)

---

## Adding an Exercise

1. Click **Add exercise**.
2. In **Add your own exercise**, enter the **Exercise name**, naming it equipment first like the defaults. You can also add the **Muscle group** and **Equipment**.
3. Choose how it's **Measured by** (see below).
4. Click **Add exercise**.

![Add your own exercise dialog with name, muscle group, equipment and Measured by](/img/training/exercises-add-exercise.png)

If the name is already in your library, you'll see **Another exercise already has this name**. If an exercise with that name was archived, it's restored instead.

You can also add an exercise straight from the program builder's picker with **+ Add custom exercise**.

Exercises can't be renamed or deleted. Archive one you no longer want.

---

## Measured By

Each exercise is measured one of four ways. This is how members log it:

| Choice | For |
|---|---|
| **Weight: sets × reps @ weight** | Lifts such as a bench press |
| **Reps: sets × reps, no weight** | Bodyweight moves such as push-ups or burpees |
| **Time: sets × time** | Holds and timed work such as a plank |
| **Distance: sets × distance** | Rows and runs, in m, km, mi or ft |

Default exercises already have the right type, for example the planks are measured by time and the rowing machine by distance. Exercises that aren't measured by weight show their type next to the name.

To change it, open the exercise's **⋯** menu and click **Measured by…**, choose the type, then click **Save**. Rows already in programs don't change. Coaches can also change the type on each program row. See [Measured by](programs.md#measured-by).

![Changing how an exercise is measured: Bodyweight Plank, measured by time](/img/training/exercises-measured-by.png)

---

## Archiving

Open an exercise's **⋯** menu and click **Archive**. The exercise is hidden from the exercise picker, but programs and logs that already use it keep it. Click **Restore** to bring it back.

![The Archived chip showing an archived default exercise](/img/training/exercises-archived.png)

---

## Equipment

Open an exercise's **⋯** menu and click **Edit equipment…** to tick the equipment an athlete needs to do it. When a client's equipment list doesn't have a ticked item, coaches usually see **Missing:** next to the exercise in the client's **Edit plan** and on their **Logs** tab. Some cases don't warn: see [How warnings are worked out](equipment.md#how-warnings-are-worked-out). The default exercises come already tagged. See [Tagging Exercises](equipment.md#tagging-exercises).

---

## Default Lift

If you use [training maxes](training-maxes.md), open **⋯ → Default lift…** to choose the lift this exercise is usually **Based on**, and a **Multiplier**. When a coach adds the exercise to a program, the row starts out based on that lift. Rows already in programs don't change.

![Default lift for Barbell High Bar Back Squat: based on Squat, multiplier 1](/img/training/exercises-default-lift.png)

Only exercises measured by **Weight** have a default lift. If you change an exercise to another type, its default lift is removed, and you're told so before you save.

---

## Demo Videos

Each exercise can have **one** demo video: either a file you upload or a YouTube link. It plays:

- on the **Exercises** tab
- in the program builder (**Play video**)
- on the member's workout card on My Training (**Watch demo**)

![An exercise in the library with a YouTube video badge](/img/training/exercises-video-badge.png)

![The demo video playing from the Exercises tab](/img/training/exercises-play-video.png)

### Adding a video

1. Open the exercise's **⋯** menu and click **Add video**.
2. Choose one:
   - **Paste a YouTube link:** paste a youtube.com or youtu.be link (Shorts work too) and click **Save link**. YouTube links use none of your storage.
   - **Upload a file:** choose an MP4, MOV, M4V or WebM file of up to 750 MB, and click **Upload**.

If you only see the YouTube link box, file uploads aren't available, so use a YouTube link.

![Add video dialog with a YouTube link pasted](/img/training/exercises-add-video.png)

While a file uploads, you see its progress, then *Checking the video…*. The upload keeps going if you close the box, but **stay on the page** until it finishes. Only one upload runs at a time.

The upload box also shows how much of your gym's video storage is used.

:::tip iPhone videos
On iPhone, set **Settings → Camera → Formats → Most Compatible** so your videos play everywhere.
:::

### Replacing or removing a video

The **⋯** menu also has:

- **Play video**
- **Replace video**: the current video stays until the new one finishes uploading
- **Remove video**: coaches and members no longer see it, and the exercise stays in your library

![The exercise menu with Play video, Replace video and Remove video](/img/training/exercises-video-menu.png)

---

## Related

- [Programs and the Program Builder](programs.md)
- [Training Maxes and Weight Ranges](training-maxes.md)
- [Equipment Lists and Warnings](equipment.md)

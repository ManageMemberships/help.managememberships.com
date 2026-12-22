---
sidebar_position: 1
---

# Training

**Training** is an add-on for gyms that coach members. Coaches build workout **programs**, pick the members who are their **clients**, and assign each client a program. Members log every set they do from your member portal, and coaches follow their progress, comment on workouts and see who needs a look.

:::note Beta
Training is marked **Beta** in the app, so things may change.
:::

**New to Training?** Start with [How to Use Training](how-to-use-training.md), or [watch the Training demo](https://demo.managememberships.com/demo/cmx2us73k0scwqm8a79eivjp5).

Training is **off by default**. An owner or manager turns it on from the [Marketplace](../../settings/marketplace.md).

---

## Turning It On

1. Go to **Settings → Marketplace**.
2. On the **Training** card, click **Enable**.
3. In the **Turn Training on for your gym?** box, click **Turn on**.

![The Training card in the Marketplace, marked Beta and Off, with Enable](/img/training/index-marketplace-card.png)

![Confirming Turn Training on for your gym?](/img/training/index-turn-on-dialog.png)

An **Add-ons** menu now appears after **Calendar**, with a **Training** link.

![The Add-ons menu after Calendar, with Training marked Beta](/img/training/index-add-ons-menu.png)

To turn it off, click **Disable**, then **Turn off**. Nothing is deleted: programs, clients and logs come back when you turn Training on again.

---

## Who Can Do What

Coaches are:

- **Owners**
- **Managers**
- **Staff** who have the **Trainer/Available for Classes** checkbox ticked on the [Staff](../../settings/staff.md) page

Only coaches see **Training** in the **Add-ons** menu.

:::note
The **Trainer/Available for Classes** checkbox isn't shown on Free and Basic (Starter) plans, so you can't mark new trainers there. Staff who were already marked as trainers, for example before a plan change, can still coach.
:::

![Edit user panel for a staff member with Trainer/Available for Classes ticked](/img/training/index-staff-trainer-checkbox.png)

| Task | Owners and managers | Trainers | Members |
|---|---|---|---|
| Turn Training on or off | Yes | No | No |
| Create, edit, duplicate and delete programs | Yes, any program | Yes, any program | No |
| Add exercises and demo videos | Yes | Yes | No |
| See clients | Every coach's clients | Their own clients | No |
| Flag clients | For any coach | For themselves | No |
| Assign programs, edit a client's plan, open a week early, save maxes and body weight, comment | Any client | Their own clients | No |
| See and handle performance flags | Every coach's clients | Their own clients | No |
| Delete someone else's comment | Yes | No | No |
| Change Training **Settings** | Yes | No (they can view them) | No |
| Log their own workouts on **My Training** | — | — | Yes |

---

## The Training Pages

Go to **Add-ons → Training**. The tabs are:

| Tab | What it's for |
|---|---|
| **Programs** | Your gym's programs. See [Programs and the Program Builder](programs.md). |
| **Clients** | Flag clients and assign programs. See [Clients and Assigning Programs](clients.md). |
| **Recent workouts** | Workouts your clients finished or commented on. A red dot means something new. See [Recent Workouts, Comments and Needs Attention](follow-up.md). |
| **Needs attention** | Clients who need following up, with a count. Same article. |
| **Flags** | Sets that clearly beat their plan, so a training max may be out of date, with a count. See [Performance Flags and Flag Rules](performance-flags.md). |
| **Exercises** | Your exercise library and demo videos. See [Exercise Library and Demo Videos](exercises.md). |
| **Settings** | Weight ranges, readiness check-in, Needs attention, flag rules, lifts, equipment and the plate calculator. See [Training Settings](#training-settings) below. |

![The Training tabs: Programs, Clients, Recent workouts with a red dot, Needs attention 5, Flags 3, Exercises and Settings](/img/training/index-training-tabs.png)

On a phone, the tabs are one row that you swipe sideways.

![On a phone, the Training tabs are one row you swipe sideways](/img/training/index-training-tabs-phone.png)

---

## Getting Started

New coaches: follow [How to Use Training](how-to-use-training.md), from turning Training on to following up with a client.

---

## Training Settings

Click the **Settings** tab. Every coach can see it, but **only the gym's owner or a manager can change it**.

| Card | What it controls | Where it's explained |
|---|---|---|
| **Weight ranges** | How planned weights are worked out from a training max | [Training Maxes and Weight Ranges](training-maxes.md#weight-range-settings) |
| **Readiness check-in** | Whether members rate how they feel before a workout | Below |
| **Needs attention** | Which clients show on the Needs attention tab | [Recent Workouts, Comments and Needs Attention](follow-up.md#needs-attention-settings) |
| **Flag rules** | Which saved sets raise a flag on the Flags tab | [Performance Flags and Flag Rules](performance-flags.md#flag-rules) |
| **Lifts** | The lifts that program rows and training maxes are based on | [Training Maxes and Weight Ranges](training-maxes.md#lifts) |
| **Equipment** | Your gym's own equipment items, and what athletes typed in Other | [Equipment Lists and Warnings](equipment.md#your-gyms-own-equipment) |
| **Plate calculator** | Whether members can use the plate calculator, and which plates your gym has | [Below](#plate-calculator) |

![The Training Settings page with its cards](/img/training/index-settings.png)

### Readiness check-in

Before a workout, members can rate how ready they feel, from 1 to 5, where **5 is always best**. It's optional for members, never blocks logging, and **never changes planned weights**.

| Setting | What it does | Default |
|---|---|---|
| **Ask members for a readiness check-in** | Turns the check-in on or off for your gym | On |
| **Questions** | Which questions are asked: Sleep, Energy, Stress, Soreness, Mood, Fatigue. Tick at least one. | Sleep, Energy, Stress, Soreness |
| **Low readiness at or below** | 1.5, 2.0, 2.5 or 3.0. At or below this, the score shows red; from 3.5 it shows green, and amber in between. | 2.5 |

![Readiness check-in settings: on, four questions ticked, low at 2.5](/img/training/index-readiness-settings.png)

Click **Save readiness**. Turning the check-in off or unticking a question deletes nothing.

Coaches see each workout's readiness score on **Recent workouts**, on the client's **Logs** tab, and as a trend on the client's **Progress** tab. A low score can also put a client on **Needs attention**.

### Plate calculator

The plate calculator shows members which plates go on each side of the bar for a weight. It's **off by default**. While it's off, members don't see it anywhere.

To turn it on:

1. On the **Settings** tab, find the **Plate calculator** card.
2. Tick **Show the plate calculator to members**.
3. Under **Tick the plates your gym has**, untick any sizes your gym doesn't have.
4. Click **Save plate calculator**.

![The Plate calculator card: Show the plate calculator to members on, with every lb and kg plate ticked](/img/training/index-plate-calculator-settings.png)

Members now see a **Plate calculator** link on My Training, and a **Plates** button on barbell exercises. Members only see **Training** in their portal menu while they have a program. See [Plate Calculator](for-members.md#plate-calculator) for how members use it.

| Setting | What it does | Default |
|---|---|---|
| **Show the plate calculator to members** | Turns the plate calculator on or off for your gym | Off |
| **lb plates** | The lb sizes your gym has: 45, 35, 25, 10, 5 and 2.5 | All ticked |
| **kg plates** | The kg sizes your gym has: 25, 20, 15, 10, 5, 2.5 and 1.25 | All ticked |

To add another size, for example 7.5 lb:

1. Type the weight in **Add a size**.
2. Choose the **Unit**.
3. Click **Add size**. The new size shows **Not saved**.
4. Click **Save plate calculator**.

A size can be above 0 and up to 100 lb or 50 kg, in steps of 0.25. You can have up to 12 sizes for each unit. You can **Remove** sizes you added. The standard sizes can't be removed, but you can untick them.

Once it's saved as on, the card shows **Open the plate calculator**, so you can try it yourself.

Trainers see the card only while the plate calculator is on, and they can't change it.

The **Plates** button only shows on weight exercises tagged **Barbell and plates**. The default barbell exercises already have this tag. To tag your own exercises, see [Tagging Exercises](equipment.md#tagging-exercises).

---

## Related

- [Marketplace](../../settings/marketplace.md) for turning Training on or off.
- [Staff](../../settings/staff.md) for the **Trainer/Available for Classes** checkbox.
- [Performance Flags and Flag Rules](performance-flags.md) for the Flags tab.
- [Equipment Lists and Warnings](equipment.md) for clients' equipment and missing-equipment warnings.
- [For Members: My Training and My Progress](for-members.md) to share with your members, including the [plate calculator](for-members.md#plate-calculator).

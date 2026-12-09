---
sidebar_position: 5.5
---

# Equipment Lists and Warnings

Clients can tell you what equipment they have, and you can tag exercises with the equipment they need. When a program has an exercise a client can't do with their equipment, Training warns you, so you can swap it before they get stuck.

Warnings never block anything. You can still build, save and assign any program.

:::note Beta
Training is marked **Beta** in the app, so things may change.
:::

---

## A Client's Equipment List

Members fill in their own list on **My Training**, in the **My equipment** card (see [For Members](for-members.md#my-equipment)). Coaches can see and change it on the client's **Equipment** tab (see [below](#editing-a-clients-list)).

The list has:

| Part | What it's for |
|---|---|
| **Start from a preset** | **Full gym**, **Garage gym**, **Basic home gym** or **Bodyweight only**. A preset ticks its items, and you can change anything before you save. |
| The equipment groups | Boxes to tick, grouped by type: **Barbells & plates**, **Dumbbells & kettlebells**, **Racks, benches & bars**, **Machines & cables**, **Cardio & conditioning** and **Small gear**. If your gym has added its own items, they're last, in **Your gym's equipment**. |
| **Up to** | For **Dumbbells** and **Kettlebells**: the heaviest one they have, in lb or kg. Optional, and it doesn't affect warnings. |
| **Other equipment** | Anything else, as text, for example *Sandbag, TRX straps, a weight vest*. Optional. |
| **Preferred training days a week** | 1 to 7 days, or **No preference** |

**Clear all** unticks everything and empties the weights and **Other equipment**. The preferred days stay. Nothing changes until you click **Save equipment**.

Once a list is saved, it shows **Confirmed** with the date it was last saved and who saved it.

### Editing a client's list

1. Open the client's page and click the **Equipment** tab.
2. The **Equipment** card shows their saved list. If they haven't saved one, it says so.
3. In **Add their equipment** (or **Update their equipment**), change the list and click **Save equipment**.

Saving confirms the list today and shows that a coach updated it.

Trainers can edit their own clients' lists. Owners and managers can edit anyone's.

---

## Tagging Exercises

1. Go to **Add-ons → Training → Exercises**.
2. Open an exercise's **⋯** menu and click **Edit equipment…**.
3. In **Equipment for \{exercise\}**, tick everything an athlete needs to do it.
4. Click **Save**.

Leave out items that have an alternative, such as a bench or a box, so nobody is warned about something they can work around. If you leave out both alternatives, a client who has neither isn't warned either, so check that yourself. An exercise with nothing ticked never shows a warning.

The default exercises come already tagged, and you can change their tags. Any coach can tag exercises.

---

## Where Warnings Show

| Where | What you see |
|---|---|
| The program builder, on a program | A **Needs:** line under each day, with all the equipment that day's exercises need |
| The program builder, in a client's **Edit plan** | **Missing:** next to each exercise the client can't do, with the items they're missing |
| The client's **Logs** tab | **Missing:** next to the exercise in their workout |
| The **Assign program** dialog | For example *2 of 5 clients are missing equipment for 3 exercises in this program.*, then each client and what they're missing, and *You can still assign it.* |

The **Assign program** dialog also says how many of those clients haven't saved an equipment list. It also warns when a program has more training days a week than a client prefers, for example *This program has up to 4 training days a week; Sam prefers 3.*

### How warnings are worked out

- A client who has **never saved** a list gets no warnings.
- A saved list with nothing ticked means **no equipment**, so every tagged exercise warns, except for gym items added after the client last saved their list. Those don't warn until the list is saved again (see [Your Gym's Own Equipment](#your-gyms-own-equipment)).
- Exercises with no tags never warn.
- An **Adjustable bench (incline/decline)** counts as a **Flat bench** too.
- **Other equipment** is text for you to read. It doesn't cause or prevent warnings, unless you turn an entry into one of your gym's items (see [below](#reviewing-what-athletes-typed-in-other)).

---

## Your Gym's Own Equipment

If your athletes use equipment that isn't on the list, add it as one of your gym's own items. Go to **Add-ons → Training → Settings**, to the **Equipment** card.

Only owners and managers can change it. Trainers see the list, but can't change it. They can still tag exercises with your gym's items.

### Adding an item

1. Under **Your gym's items**, type a name in **New item, e.g. Sandbag**.
2. Click **Add item**.
3. Click **Tag exercises with it →** to tag the exercises that need it.

A name can be up to 40 characters. It can't match a built-in item (you'll see, for example, *“Kettlebells” is already in the equipment list.*) or another of your gym's items, including archived ones.

Your gym's items are last on every client's list and in **Edit equipment…**, in a group called **Your gym's equipment**. They work just like the built-in items, including warnings, with one difference: a client who saved their list **before** you added an item isn't warned about it until they, or a coach, save their list again. That way nobody is warned about an item they never had the chance to tick.

Presets don't tick or untick your gym's items. **Clear all** unticks them.

### Renaming, reordering and archiving

| Button | What it does |
|---|---|
| **Rename** | Change the name, then click **Save**. Ticks and tags stay. |
| The up and down arrows | Change the order the items show in |
| **Archive** | Hides the item from clients' lists and **Edit equipment…**, and its warnings stop. Clients' ticks and exercise tags are kept. |
| **Restore** | Brings an archived item back, with its ticks and tags |

Items can't be deleted. Archive one you no longer want.

---

## Reviewing What Athletes Typed in Other

Below your items, **What athletes typed in Other** lists what athletes wrote in **Other equipment**, grouped across athletes, with how many typed each entry. Only owners and managers see it.

Entries are split at commas, semicolons, new lines, "and", "&" and "+". Case, spacing and plurals don't matter, and nor do words like "a" and "my". For example, *Sandbag* and *my sandbags* are one entry.

For each entry, you can click:

- **Add as item**, to make it one of your gym's items. You can change the **Item name** before you add it.
- **Add to their lists**, when the entry **Matches** an item that's already on the list.

Both open a dialog with the **Athletes who typed it**, all ticked. Untick anyone you want to leave out, then click **Add item** or **Add to lists**. For each ticked athlete:

- the item is ticked on their list
- the entry is taken out of their **Other equipment**
- their **Confirmed** date doesn't change

Athletes you unticked keep their list as it was.

If an entry matches an archived item, it shows *(archived)* and has no button. Restore the item first.

---

## Who Can Do What

| Task | Owners and managers | Trainers | Members |
|---|---|---|---|
| Fill in their own equipment list | — | — | Yes |
| See and edit a client's equipment list | Any client | Their own clients | No |
| Tag exercises | Yes | Yes | No |
| Add, rename, reorder, archive and restore your gym's items | Yes | No (they can see them) | No |
| Review what athletes typed in Other | Yes | No | No |

---

## Related

- [Exercise Library and Demo Videos](exercises.md)
- [Programs and the Program Builder](programs.md)
- [Clients and Assigning Programs](clients.md)
- [A Client's Training Page](client-page.md)
- [For Members: My Training and My Progress](for-members.md)

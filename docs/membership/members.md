---
sidebar_position: 1
---

# Members

This comprehensive member management system allows owners to handle all aspects of member accounts, from basic information to advanced billing features. Manage active and inactive members with powerful filtering, bulk actions, and detailed member profiles.

:::tip Quick Start
Use the search bar to quickly find members by name, email, or bundled member names. Apply filters to focus on specific member groups that need attention.
:::

:::tip Adding a new member?
The recommended way is to let them sign themselves up with your sign-up link, so their card, password and waiver are all set up. See [How to add a new member](./add-a-member.md).
:::

---

## 📊 Overview Dashboard

The member overview provides at-a-glance insights into your membership base:

- **Total Active Members** - Current active subscription count
- **Payment Issues** - Members with failed payments requiring attention  
- **Pending Renewals** - Upcoming billing dates within the next 7 days
- **Agreement Status** - Members missing required agreement signatures

---

## 📋 Table Columns

| Column | Description | Default Visibility |
|--------|-------------|-------------------|
| 🖼️ **Profile Pic** | Member's profile photo | Hidden (saves space) |
| 👤 **Name** | Full name + bundled members listed below | ✅ Visible |
| 📦 **Bundled Members** | Hidden searchable column for bundle member names | Hidden |
| 💵 **Cash Member** | "Yes" for manually managed (non-subscription) members — can be toggled from the badge on the member details page | ✅ Visible |
| 📧 **Email** | Member's email address | Hidden |
| 🏷️ **Membership** | Current membership level name | ✅ Visible |
| 📈 **Subscription Status** | Active, Expired, Paused, Failed, Cash, Awaiting Payment, etc. | ✅ Visible |
| ⚡ **Account Active** | Toggle for account activation status | ✅ Visible |
| ✍️ **Signed All** | Boolean showing if all agreements are complete | ✅ Visible |
| 📅 **Renewal Date** | Next billing date or last successful payment date | ✅ Visible |
| 📋 **Renewal Details** | Detailed renewal information with billing context | Hidden |
| 🔄 **Renewal Status** | `good`, `paused`, or `failed` status indicator | ✅ Visible |
| 📊 **Joined** | Time since joining (hover for exact date) | ✅ Visible |

---

## 🔍 Advanced Filtering System

:::info Filter Strategy
Use combination filters to create targeted member lists. For example: "Payment Failed" + "Membership Level: Premium" to focus on high-value members needing billing attention.
:::

### 🚨 Status Filters
- **💳 Payment Failed** – Members with failed payment attempts
- **⏸️ Paused Subscriptions** – Currently paused subscriptions (for a fuller list with resume dates and pause fees, see the [Paused Members](/docs/reports/paused-members) report)  
- **💵 Cash User** – Manually managed members
- **❌ Inactive** – Deactivated accounts
- **📝 Missing Agreements** – Unsigned required documents
- **⚽ Team Athlete** – Team-based member filter
- **⏳ Pending Approval** – Members awaiting approval for membership levels that require it

### 📊 Advanced Filters
- **👤 Role** – Filter by member role
- **🏷️ Membership Level** – Filter by specific membership tiers
- **📅 Renewal Date Range** – Target upcoming, current, or past renewals
- **🔄 Renewal Status** – Focus on `failed`, `paused`, or `good` statuses
- **✅ Signed All** – Members with complete agreement status
- **🔖 Has Subscription For** – Filter members who have an active subscription tied to one or more specific membership levels. Matches both primary subscription items and add-ons. Select multiple levels to find members with any of them. Paused, canceled, and expired subscriptions are excluded — only active or trialing subscriptions count.

---

## ⚡ Bulk Actions

> **Pro Tip:** Select multiple members using checkboxes to perform batch operations efficiently.

![Bulk Selection](/img/bulk2.png)

### Available Bulk Operations

After you tick members, **Merge Accounts** shows as a button and the other actions are under **More actions**, with the two delete actions last, in red.

| Action | Description | Use Case |
|--------|-------------|----------|
| 🔀 **Merge Accounts** | Combine duplicate accounts into one, or link them as parent and child. See [Merging Duplicate Member Accounts](#merge-accounts) | One person with two accounts, or a family |
| 📥 **Export Contact Info (CSV)** | Download contact details for the selected members | Mailing lists, class rosters, offline outreach |
| ✅ **Mark as Active** | Switch the selected accounts back on | Bulk account restoration |
| 🚫 **Mark as Inactive** | Switch the selected accounts off (billing is not stopped) | Members who should no longer have access |
| 🎯 **Add to CRM Pipeline** | Add the selected members to a CRM pipeline, in the status you pick. Members already in the CRM are skipped | Follow-up and win-back lists |
| ♻️ **Restore Members** | Bring back members you deleted. Members are skipped if you've reached your plan's member limit. Find them with the **Member Status** filter set to **Deleted Only** | Undoing a delete |
| 🗑️ **Delete Members** | Remove the selected members from the member list. Members with an active subscription are skipped | Old or test accounts |
| ⛔ **Permanently Delete Members** | Erase members you've already deleted, and all their data, for good. Can't be undone. Members with an active subscription or any payments are skipped | Data you no longer want to keep |

All bulk actions need the *Manage Memberships* permission. **Restore Members** and **Permanently Delete Members** only work on deleted members: to see them, set the **Member Status** filter to **Deleted Only**.

:::tip Voiding pending invoices when marking members inactive
If any of the selected members have pending invoices, **Mark as Inactive** (under **More actions**) will also ask whether you want to void them. If you don't, the system keeps trying to collect on those invoices even though the members are now inactive. A partially paid invoice is never voided by this option, and it only appears for staff with the *Manage Memberships* permission.
:::

:::info Marking members inactive does not stop billing
The confirmation reads *"Members with an active subscription will keep being charged: marking them inactive doesn't stop it. To stop charges, pause or cancel the subscription on each member's Subscriptions tab."* The void option is the checkbox **Also void pending invoices for these members**. In the members list, with several members selected, **Mark as Active** (under **More actions**) asks you to confirm; the **Active** toggle on a single member's page does not. Neither action sends an email to the member.
:::

![Bulk Actions Menu](/img/bulk1.png)

---

## 🔀 Merging Duplicate Member Accounts {#merge-accounts}

Sometimes one person ends up with two accounts. For example, they signed up online with one email, and you added them at the front desk with another. **Merge Accounts** moves most of their data into one account. A few things stay behind: see [What Doesn't Move](#what-doesnt-move).

You can also use it to link family members as parent and child.

### Full Merge or Link as Parent/Child?

| Choice | What it does | Use it when |
|---|---|---|
| **Full Merge** | Moves most data into the account you keep, then deletes the other accounts. Some items stay behind (see [What Doesn't Move](#what-doesnt-move)) | One person has two or more accounts |
| **Link as Parent/Child** | Keeps every account and its data. The other accounts become sub-accounts of the one you pick | A family, like a parent and their kids |

**Link as Parent/Child** is selected when the window opens. To combine accounts, choose **Full Merge**.

### How to Merge

1. Go to **Members** > **Members**.
2. Tick the box next to each account you want to merge. The bulk action buttons only appear once you tick a box. On a phone, swipe the button row sideways to see them all.
3. Click **Merge Accounts**.
4. Under **How would you like to combine these accounts?**, choose **Full Merge**.
5. Under **Select account to keep**, pick the account to keep. The one with the most recent successful payment is marked **✓ RECOMMENDED** and is already picked for you.
6. Read the warning, then click **Confirm**.

When it's done, you'll see **Accounts Merged Successfully**.

:::warning A Full Merge can't be undone
The window says *"This action cannot be undone."* The other accounts are deleted. You can still find them with the **Member Status** filter set to **Deleted Only**, but their data has already moved. Restoring one won't move anything back.
:::

### What Moves to the Account You Keep

- Payments and payment history
- Subscriptions and invoices
- Check-ins and door history
- Class bookings, event sign-ups and resource bookings
- Class feedback
- Signed waivers and agreements
- Notes, emails and texts. A note is also added that says which account was merged in.
- Check-in credits and points
- Account credit
- Discounts. If the account you keep already has the same discount on the whole account, it isn't added twice.
- Sub-accounts. They're linked to the account you keep.
- CRM records
- Custom field answers, when the account you keep hasn't filled in that field
- For staff: shifts, time clock entries and availability
- Saved cards. Most cards move. If a card can't move, the success message says so, and you can add the card again on the account you keep.

### What Doesn't Move

- Package bookings
- Class waitlist spots
- Gift cards
- Achievements and certificates
- Requests to re-sign an updated agreement
- Bundle members
- The other account's name, email, phone and membership level

If any of these matter, sort them out before you merge. For example, add the bundle members again on the account you keep.

### If the Merge Is Stopped

Sometimes a Full Merge is stopped to protect a member's billing. You'll see **Merge Failed** with the reason and what to do. Nothing is changed.

| The message says | What to do |
|---|---|
| Two accounts *both have an active Stripe subscription* | Cancel the subscription the message names, choosing **End immediately (today)**, then merge again. See [Cancelling a Subscription](#-cancelling-a-subscription). |
| *Choose [name] as the account to keep* | Merge again and pick that account under **Select account to keep**. |
| *Contact support for help* | These accounts can't be merged as they are. Contact support. |

For any other reason, follow the steps in the message.

:::tip Ask Janus
[Janus](../janus.md) can walk you through these steps. It can't merge accounts for you, and it can't set up a merge for you to approve.
:::

### 🎥 Walkthrough

<div style={{position: "relative", paddingBottom: "calc(66.66666666666666% + 27px)", height: 0, width: "100%"}}>
  <iframe src="https://demo.managememberships.com/demo/cmkh4ribx17xj1363audq7jrn" loading="lazy" title="Merge Multiple Member Accounts in Memberships" allow="clipboard-write" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowFullScreen style={{position: "absolute", top: 0, left: 0, width: "100%", height: "100%"}} />
</div>

---

## 🛠️ Member Profile Management

### 🎯 Quick Actions

#### 🟩 Manual Check-In
- Select member or bundled sub-members
- Assign to specific classes
- Track attendance history
- Apply quota usage automatically

#### ⚙️ Comprehensive Edit Panel
Access the full member management interface with organized sections:

#### ⚡ Active / Inactive Toggle
At the top of the member details page, the **Active** toggle switches the member's account on or off. You need the *Manage Memberships* permission (owners and managers always have it).

- **Turning a member Active** — takes effect immediately and sends no email to the member. In the members list, with several members selected, **Mark as Active** (under **More actions**) asks you to confirm; the **Active** toggle on a single member's page does not.
- **Turning a member Inactive** — a dialog titled *Mark [member name] inactive?* opens:
  - If the member has pending invoices, it says how many and warns that the system keeps trying to collect payment even though the member is inactive. Choose **Mark Inactive & Void Invoices** or **Mark Inactive, Keep Invoices**.
  - If there are no pending invoices, the only choice is **Mark Inactive**.
  - If the member has a subscription that bills them, the dialog adds *"Billing continues: marking them inactive doesn't stop their subscription. To stop charges, pause or cancel it on the Subscriptions tab."*
  - **Cancel** closes the dialog without changing anything.
- A partially paid invoice is never voided by this option.
- No email is sent to the member when you turn them inactive.
- If the member has notes, ManageRegister also shows them in its inactive pop-up. See [Member Notes](#-member-notes).

#### 🧭 Inactive vs Paused vs Canceled
Inactive and paused are easy to mix up. They are separate things:

| | **Inactive** | **Paused** |
|---|---|---|
| **Applies to** | The member's whole account | One subscription |
| **What it means** | The account is switched off | Billing is on hold, and the account stays **Active** |
| **Door, kiosk and class, event or resource bookings** | Blocked | Blocked |
| **Billing** | Carries on. Marking a member inactive does not stop their subscription | The regular charge stops. A pause fee may apply |
| **How it starts** | You switch **Active** off or use **Mark as Inactive**, or the system does it when payments keep failing (**Failed Payments Before Inactive**) | You click **Pause** on the Subscriptions tab |
| **How it ends** | You switch **Active** back on, or a successful payment can do it (see below) | **Resume Now**, or automatically on the **Resume on** date |

Canceled is different again: it ends one subscription for good. Inactive and paused members still have their subscriptions.

Inactive and paused members can still log in, see their account, update their card and pay invoices.

**Reactivating an inactive member:** switch **Active** back on (no confirmation and no email). After a successful payment, the system can switch the account back on by itself. It does not do this if staff switched the account off by hand. In that case only staff can switch it back on.

#### 💵 Cash / Card Billing Toggle
Next to the Active/Inactive status at the top of the member details page, a badge shows the member's billing type: **Cash Member** or **Card Billing**.

- **Click the badge** to toggle between the two billing types (a confirmation is shown before the change is applied)
- **Safe to use** — the toggle only changes how the member is classified; it does **not** modify their subscriptions, payment methods, or billing dates
- **Audit logged** — every change is recorded in the member's audit log
- **When to use it** — handy when a member was set up with the wrong billing type, e.g. imported as a cash member but actually paying by card
- Requires the *Manage Memberships* permission

#### 🎓 Staff Access Toggle
Also on the Overview tab, a **Staff Access** toggle next to Active lets you promote a member to staff or convert a staff member back to a regular member — without deleting the account.

- **Promote to staff** — sets the account's role to Staff and applies the default Staff permission set, the same defaults used when adding a new staff member from the [Staff](/docs/settings/staff) page
- **Demote to member** — clears the account's permissions immediately and converts the role back to Member
- **Membership is untouched either way** — the member's membership level and subscription are never changed by this toggle, since staff status is independent of billing
- **Member ↔ Staff only** — this toggle only switches between Member and Staff. To change someone to Manager or Accountant, or to fine-tune their permissions, use the [Staff](/docs/settings/staff) page's Edit action instead
- **Confirmation required** — a modal confirms the change before it's applied
- **Not available for your own account** — you can't change your own staff status from here
- Requires the *Manage Staff* permission

#### 🛂 Citizenship and Safety Briefing Flags
When your gym turns on **Require Citizenship Verification** or **Require Safety Briefing** in **Settings → Portal Settings → Privacy & Access**, the Overview tab shows a pill for each, under the member's name and email:

- **Citizenship: Verified** (green) or **Citizenship: Not Verified** (red)
- **Safety Briefing: Needed** (red) or **Safety Briefing: Complete** (green)

- **One click, no confirmation** — click a pill to switch it. Hover over it to see what the click will do
- **Permission** — you need the **Manage Membership Levels** permission. Without it the pills are still shown, but you can't click them
- **Audit logged** — each change is recorded under **Activity & History → Change History**
- **Shown on rosters** — the applicable labels show next to names on Class Registrations and the check-in screens. Members who were never flagged and never briefed have no Safety Briefing label

See [Citizenship Verification](../citizenship-verification.md) and [Safety Briefing](../safety-briefing.md).

#### 📝 Member Notes
The **Member Notes** card on the Overview tab keeps internal notes about a member, such as conversations, special arrangements or anything your staff needs to know.

- **A history, not a single field** — each note is saved with the staff member who wrote it and the date and time
- **Add a note** — type in **Add New Note** and click **Save Note**
- **Edit or delete** — staff with permission see **Edit** and **Delete** next to each note. Deleting asks you to confirm and can't be undone. An edited note is marked *edited*
- **Permission** — you need the *Manage Memberships* permission and an active account to add, edit or delete notes
- **Staff only** — notes are internal. The card says members never see them
- **Audit logged** — editing or deleting a note is recorded in the member's audit log. Adding a note is not, but every note keeps its author and date
- **Shown in ManageRegister** — ManageRegister gets the member's newest 3 notes (long text is cut at 500 characters) and shows them at the POS as a pop-up the cashier must acknowledge, and as a banner on the sale. The register can take about a minute to show a change. A note typed in ManageRegister for a ManageMemberships member is saved here as a new note

#### 🏆 Award Points
The **Award Points** section on the Overview tab lets staff manually award points and review the member's point history.

- **Award manually** — enter an amount and an optional reason (e.g. "Shared us on Instagram") and click **Award**
- **Full history** — every point transaction is listed: amount, source (check-in, class attended, first class booking, trigger, or manual), reason, who awarded it, and when
- **Audit logged** — manual awards are recorded in the member's audit log with the before/after balance
- Points are earned automatically from check-ins and class attendance — see [Points & Leaderboard](./points-leaderboard.md) for configuration

---

## 💳 Subscription & Billing Management

### 📊 Subscription Overview
- **Current Subscriptions** - Active membership tiers and billing cycles
- **Subscription Items** - Add-ons like lockers, towels, personal training
- **Billing History** - Complete payment and invoice timeline

### ➕ Adding Subscriptions

#### Single Subscription
1. **Select Membership Level** from available tiers
2. **Choose Pricing** - Full price or half-off discounts
3. **Quota Assignment** - Direct quota to main or child accounts
4. **Immediate Billing** - Prorated charges processed instantly

#### Adding Multiple Subscriptions at Once
You can add several subscriptions in a single action without repeating the form:

1. Open the member's **Subscriptions** tab and expand the **Add Subscription** panel
2. Click **+ Add Row** to add another subscription line
3. For each row, select a **Membership Level**, set the **Quantity**, optionally pick a **Coupon**, and enable a **Trial** with an end date if needed
4. Click **Add All (N)** to submit every row at once

Each subscription is processed independently — if one row is invalid (missing membership level, bad trial date), the whole batch is rejected before any are created, so you won't end up with a partial result.

:::tip
The row count and per-row quantity are both capped at 10. If a membership level includes a check-in quota, it is applied immediately for each row dispatched.
:::

### 🔧 Subscription Modifications
- **Add Items** - Attach recurring services with prorated billing
- **Remove Items** - Cancel add-ons with immediate adjustment
- **Edit price** - Click the pencil on a subscription item to change its price. On a Stripe subscription, the new price keeps the subscription's own billing period
- **Pause/Resume** - Temporary subscription holds, with an optional pause fee (see [Pausing a Subscription](#pausing-a-subscription))
- **Cancel** - End at the end of the paid period, or immediately, with or without a penalty fee
- **Switch Level** - Move the member's subscription to another level, now or when their paid period ends (see [Switching a Member to Another Level](#-switching-a-member-to-another-level))
- **Prepay months** - Take 2, 3, 6 or 12 months of payment at once (see [Prepaying Several Months](#prepay-months))

### 🔀 Switching a Member to Another Level

When a member upgrades or downgrades, you can change their subscription and their access in one step. You need the *Manage Memberships* permission.

:::tip
Members can also change their own level from their dashboard. See [Member Upgrade Page](./upgrade-page.md).
:::

1. On the member's **Overview** tab, pick the new level in **Membership Level**. A popup opens before anything is saved, with an **Upgrade**, **Downgrade** or **Change** badge.
2. If the member has more than one subscription that can be switched, choose the one to switch.
3. Choose one of the three options below and click **Confirm**. **Cancel** closes the popup and puts the dropdown back.

| Option | When to use it | What the member is charged |
|---|---|---|
| **Switch now** | The new level should start today | The current subscription ends today, and the new level's subscription starts today at its list price and is charged today. There's no credit for the unused part of the current period, and no cancellation fee. |
| **At period end** | The member has already paid for this period | The current plan stays active until its paid-through date, shown next to the option. The new level starts then and is charged its list price on that date. Their access level changes on that date. No refund, no credit, no cancellation fee. |
| **Change access level only** | Only what the member can access should change | Nothing changes. Their billing stays exactly as it is. |

- **List price** — a custom price or coupon on the current subscription isn't carried over. The popup warns you, for example *"Currently billed at a custom $45.00 — the new subscription uses the list price."*
- **Invoices for staff to collect** — if your gym doesn't charge cards through ManageMemberships and staff collect invoices instead, an invoice is created (today, or on the switch date) for staff to collect.
- **Calendar billing** — **Switch now** charges a prorated amount today for the rest of the month, then the full price on the 1st.
- **Pending invoices** — with **Switch now**, tick **Also void N pending invoice(s) for this subscription** if the current subscription has unpaid invoices. Otherwise the system keeps trying to collect them.
- **Declined card** — **Switch now** charges the new subscription before it ends the current one. If the charge is declined, the new subscription is cancelled and the current one is unchanged, for example *"The card was declined, so the new Gold subscription was cancelled. The current subscription is unchanged."*
- **Emails** — the member gets the usual membership-change email and no cancellation email. With **At period end** it is sent when you schedule the switch.
- **Check-in credits** — the new level's check-in credits are added once, when the new plan starts.

#### Undoing a Scheduled Switch
After **At period end**, the member's **Subscriptions** tab shows both plans until the switch date:

- The new subscription's card says **Starts [date] — replaces “[current plan]”** and has an **Undo scheduled switch** button.
- The current subscription's card says **Switching to [new level] on [date]**.

To cancel the switch, click **Undo scheduled switch**, then **Undo switch** in the *Undo scheduled switch?* dialog. The current plan keeps running and the new one is cancelled before it starts. Nothing is charged and no email is sent. You can only undo before the switch date.

On the switch date the new plan starts and the member's level changes to it automatically.

:::note Both subscriptions are locked while a switch is scheduled
Until the switch happens or is undone, the two subscription cards only offer **Undo scheduled switch**. Ending or cancelling, end dates, **Edit**, **Update Next Invoice**, pausing and resuming, items and coupons are refused with *"This subscription has a scheduled switch. Use Undo scheduled switch first."* To change something, undo the switch, make the change, then schedule it again.
:::

:::warning Level changes while a switch is waiting
If you use **Change access level only** while a switch is scheduled, the member's level is still set to the new plan's level on the switch date.
:::

#### Why an Option Is Greyed Out
A subscription that can't be switched is greyed out in the popup with the reason, and only **Change access level only** is offered for it. Ended subscriptions aren't listed.

| Reason | What the popup says |
|---|---|
| Not active (for example past due) | *"Only active subscriptions can be switched (this one is past_due)."* |
| Paused | *"This subscription is paused. Resume it first, or change the access level only."* |
| A pause is booked | *"This subscription has a pause booked for [date]. Remove it with “Cancel Scheduled Pause” first, or change the access level only."* |
| Already set to end | *"This subscription is already set to end on [date]."* |
| Part of a scheduled switch | *"This subscription is being replaced by a scheduled switch. Undo the scheduled switch on the Subscriptions tab first."* |
| Cash subscription | *"Cash subscriptions aren't billed automatically, so there's nothing to switch."* Change the access level, and collect the new price at the next cash payment |
| Sub-accounts or bundle members linked | Switch it by hand, because ending it would unlink them |
| Add-ons or more than one seat | Switch it by hand, so nothing is dropped |
| No card on file | *"No card on file for this member, so the new subscription can't be charged. Add a card first, or change the access level only."* |
| The level can't be identified, or the member's billing setup doesn't match the subscription | Switch it by hand on the Subscriptions tab |
| The new level is one-time, free, or has no price set up | It can't replace a recurring subscription |
| Already on the new level | *"This subscription is already on [level]."* |

**At period end** can be unavailable on its own while **Switch now** is still offered. The reason shows under the option:

- The subscription has no future paid-through date
- The new level runs for a fixed number of months, so it can only start now
- The card on file expires before the switch date: *"The card on file expires before [date], so it couldn't be charged then. Update the card first, or use Switch now."*
- Stripe already has the subscription set to end, or its billing period couldn't be read from Stripe

:::info Members who pay by bank account
**Switch now** isn't available for a Stripe member who pays by bank account. After **Confirm** you'll see *"This member pays by bank account. A bank payment takes days to clear, so Switch now can't confirm the first charge went through. Use At period end instead. Nothing was changed."*
:::

### ❌ Cancelling a Subscription

Click **Cancel** on the subscription you want to end. You'll be asked *how* it should end:

| Option | What happens |
|---|---|
| **At end of paid period** | The member keeps access through the period they've already paid for, then the subscription stops. No further billing. The date is worked out for you and shown on the button — you don't need to look it up or type it in. |
| **End immediately (today)** | Access stops right now, including any time already paid for. |

You can also tick **Charge the cancellation penalty fee** with either option. The amount comes from the penalty settings on the member's membership level.

If the subscription has pending invoices, you can also tick **Void pending invoices for this subscription**. If you don't, the system keeps trying to collect on those invoices even after the subscription is cancelled. This only appears when there's something to void, and only for staff with the *Manage Memberships* permission — and it only affects invoices tied to this specific subscription, so a member's other subscriptions are untouched. A partially paid invoice, or the cancellation penalty invoice this same cancellation may create, is never voided.

:::tip Which one should I pick?
**At end of paid period** is almost always the right choice, and it's selected by default. It's what a member expects when they say "cancel" — they've paid through a date, so they keep access until it. Ending immediately takes away time the member already paid for, so save it for situations where you genuinely need to cut access off today.
:::

:::info "End immediately" is the only option available
That means we don't have a paid-through date on file for this subscription — most often on a cash membership where no next invoice date has been set.

If the member *has* paid beyond today, close the box, use **Update Next Invoice** to set the date they're paid through, then cancel again. The period-end option will then be available with the right date.
:::

:::warning Cancel vs. Pause
**Cancelling** ends the subscription for good — you'd need to create a new one to bring the member back. **Pausing** is a temporary hold you can lift at any time. If a member is coming back after a few weeks away, pause them instead.
:::

:::tip Quick End button
Each subscription row also has a quick **End** button that cancels immediately without opening the popup above. If that subscription has pending invoices, clicking it now asks whether to void them first, the same way; otherwise it still cancels immediately with no prompt, just as before.
:::

### 📅 Updating Billing Dates & Pausing Subscriptions

You can modify a member's next billing date or pause their subscription directly from the subscription details panel.

<div style={{position: "relative", paddingBottom: "calc(66.66666666666666% + 27px)", height: 0, width: "100%"}}>
  <iframe src="https://demo.managememberships.com/demo/cmohs6r6m3ft4za2i9pp5vlvb" loading="lazy" title="Modify Subscription Billing Dates &amp; Pausing" allow="clipboard-write" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowFullScreen style={{position: "absolute", top: 0, left: 0, width: "100%", height: "100%"}} />
</div>

#### Updating the Next Invoice Date
If you want to keep a member's account active but delay their next charge:
1. Navigate to the member's **Subscriptions** tab
2. Click **Update Next Invoice** on the subscription
3. Select the new billing date
4. Click **Save** to confirm the change

:::tip When to Use
Updating the billing date is ideal when a member needs a short break but you want to keep their account active and their access uninterrupted.
:::

#### Pausing a Subscription
If a member needs to temporarily stop their subscription entirely, staff with the *Manage Memberships* permission can pause it (owners and managers always have it). Members can't pause their own subscriptions. Cash subscriptions can't be paused.
1. Navigate to the member's **Subscriptions** tab
2. Click the **Pause** button on the subscription. A dialog titled *Pause "[subscription name]"* opens and says *"Billing will be paused. Optionally pick a date to automatically resume."*
3. Under **Resume on (optional)**, optionally pick a date to automatically restart billing. The hint says *"Leave blank to pause indefinitely."* If you leave it blank, the pause lasts until you resume the subscription yourself.
4. If a pause fee applies, an orange line shows it, for example *"The member will be charged $15.00 per month while paused, starting on Nov 02, 2026."* (It says *per billing period* on plans that aren't monthly, and *starting on their next billing date* when the date isn't known yet.) A free pause shows no fee line.
5. Click **Confirm Pause** to apply, or **Cancel** to close the dialog without pausing.

After you confirm, you'll see a message like *"Subscription paused — will auto-resume on Nov 30, 2026. A pause fee of $15.00 per month will be charged starting Nov 02, 2026. May take a few seconds; hit Refresh on the left."* The auto-resume and pause-fee parts only appear when they apply.

:::info Pause vs. Update Billing Date
**Pausing** stops the regular charge and blocks door, kiosk and booking access, but the member's account stays **Active**. **Updating the billing date** keeps the subscription active and the member's access intact, it just delays when they're next charged.
:::

:::note Maximum pause length
If your **Portal Settings** set a **Maximum Pause Length (months)**, the dialog says **Resume on (required)**, only allows dates within that many months, and adds *"A pause can last at most N months."* See [Portal Settings](/docs/settings/portal-settings#maximum-pause-length-months).
:::

:::info What a paused member can and can't do
A paused member's account stays **Active**. They can still log in, see their account, update their card and pay invoices. But door access, kiosk check-in and bookings for classes, events and resources in the portal or app are refused until the pause ends. No email or text is sent to the member when a pause starts, ends or resumes automatically, so let them know yourself.
:::

#### Resuming a Paused Subscription
A paused subscription's card shows a red **Paused** badge, or **Paused until [date]** when a resume date is set. From the card you can:

- **Resume Now** – ends the pause right away.
- **Set Resume Date** (shown as **Edit Resume Date** once a date is set) – pick an **Auto-resume on** date and click **Save**. Click **Clear** to remove the date and keep the member paused until you resume them yourself. (A pause that was started under a Maximum Pause Length always keeps a resume date, so **Clear** isn't offered for it.)

If a resume date is set, the subscription also resumes by itself overnight on that date.

When a member resumes, either way, billing continues on their **original billing day**, not on the day they resumed. The cycles they were paused for are skipped. For example, a member who is billed on the 2nd and resumes on the 19th is next billed on the 2nd of the following month.

#### Pause Fee
If you charge a pause fee (set on each membership level and turned on in Portal Settings; see [Membership Levels](/docs/membership/membership-levels) and [Portal Settings](/docs/settings/portal-settings#charge-a-pause-fee)), a paused member is charged it while they're paused. Their regular membership charge stops for the whole pause, and nothing is billed later to make up for it.

- **When:** on the member's normal billing day, once each billing period (not every day). A monthly plan is charged every month, a quarterly plan every 3 months.
- **Every 2 weeks plans:** a pause with a fee isn't available on a Stripe subscription that bills every 2 weeks. Pauses on manual billing work.
- **How:** as its own invoice, charged to the member's saved card through your gym's payment processor.
- **How much:** the **Pause Fee ($)** of the level the subscription is on, locked in on the day the pause starts. Changing the level's fee or the Portal Settings later does not change a pause that has already started.
- **One fee per subscription**, not per person. A paused subscription is charged one fee however many people or units it covers.
- **Where you see it:** the paused subscription's card shows, for example, *Pause fee $5.00 per month, next Nov 02, 2026*. The charge appears in [Financial Transactions](/docs/reports/financial) with a description that starts with **Pause fee**, and as an invoice on the member's account.
- **If it fails:** a failed pause fee is retried like any other failed payment. It also counts toward **Failed Payments Before Inactive**, so the member can end up marked inactive.

### 🗓️ Scheduled Cash Invoices {#scheduled-cash-invoices}

Cash members who pay at the front desk can get an invoice on a regular schedule, plus automatic reminders, so staff don't have to keep track of who owes what and chase them by hand.

This is optional and **off by default**. Existing cash members aren't affected until your gym turns it on in [Portal Settings](/docs/settings/portal-settings#scheduled-cash-invoices) and you put a member on a schedule.

#### Putting a Member on a Schedule
You can set up a schedule in three places:
- **Register Cash Member** (Members → Members → **Register Cash Member**): the **Bill this member on a schedule** section appears once the "collected" box is ticked
- **Add Manual Subscription** on the member's **Subscriptions** tab: tick **Bill this member on a schedule** in the form
- An existing cash subscription: click **Bill on a Schedule** on its card in the member's **Subscriptions** tab, then **Save Schedule**

For each schedule, set:
- **Amount**: what the member is invoiced each time (it starts at their current rate)
- **How often**: every 1–12 weeks or every 1–12 months
- **Due day**: the day of the month for monthly schedules. Due days 29–31 fall on the last day of shorter months. For weekly schedules, the first invoice date sets the weekday

The card then shows **Billed on a schedule** with the amount and the next invoice date, for example *$40.00 every 2 weeks (Tue) · next invoice Dec 29, 2026*. Use **Edit Schedule** to change it, including the next invoice date, or **Turn Off Schedule** to make it a plain cash membership again.

#### Invoices
On each due date, a pending invoice for the schedule amount is added to the member's account (**Financial** → **Invoices**). It shows an **Overdue** badge once the due date has passed.

These invoices are paid at the front desk. They're never charged to a card and have no payment link. If the member opens the invoice, they see *"Please pay this invoice at the front desk."*

#### Reminders
The member is reminded before, on and after the due date, following the reminder settings in [Portal Settings](/docs/settings/portal-settings#scheduled-cash-invoices):
- An **email** every time
- A **text** as well, if they have a mobile number and haven't opted out of texts. Texts are only sent between 8am and 8pm in your gym's time zone; one that falls outside those hours waits until 8am

Each reminder is sent once. To send one yourself while the invoice is unpaid, click **Send Reminder** on the invoice (**Remind** on smaller screens).

#### Owner's Daily Email {#owners-daily-email}
Once a day, after the reminders go out, the gym owner gets one email about cash members who need attention. It can have two parts:
- **Cash payment reminders**: members on a schedule who were due a reminder
- **Cash memberships ending soon**: cash members whose last day is within the next 3 days and who haven't renewed, so staff can collect the renewal before access stops

The subject depends on what's in it: *Cash payment reminders — (your gym's name)*, *Cash memberships ending soon — (your gym's name)*, or *Cash payments due and memberships ending — (your gym's name)*. On days with nothing to list, no email is sent.

Each payment reminder line shows:
- The member's name, linked to their page
- The amount, the due date, and how early or late it is (for example *Due in 3 days*, *Due today* or *3 days overdue*)
- Whether the reminder reached the member

Lines in red need a follow-up. For example, a member with no email or mobile on file is still listed, so staff know to contact them.

Each ending-soon line shows:
- The member's name, linked to their page
- Their usual rate, their last day, and how many days are left (for example *Ends in 3 days* or *Ends today*)
- *Not renewed yet*

Members on a schedule, members whose membership was cancelled, and members who already renewed aren't listed as ending soon. A member who renews before the email goes out is left out of it. This part works even if your gym doesn't use Scheduled Cash Invoices.

Each reminder and each end date is listed only once. If the email can't be sent, it's tried again the next day. Only the owner gets it, not staff or managers.

It's on by default. To turn it off, use **Email Me About Cash Members Due or Ending Soon** in [Portal Settings](/docs/settings/portal-settings#email-me-about-cash-members-due-or-ending-soon).

#### Getting Paid
When the member pays, open the invoice under **Financial** → **Invoices** and use:
- **Record Payment** when you took the money: enter the full amount or a partial amount, or
- **Mark Paid**, when it was paid some other way (it doesn't record the money as revenue)

Either one marks the invoice paid, moves the member's end date to the end of that period, and reactivates the member if needed. A partial payment is recorded, but the end date doesn't move until the rest is paid.

:::info Collect Cash is blocked for members on a schedule
Use **Record Payment** on their invoice instead, so the membership is extended once for that period.
:::

#### Stopping Billing
- **Turn Off Schedule** stops new invoices right away
- **Cancelling** the membership at the end of the paid period or on a date stops invoices from that date
- Unpaid invoices don't deactivate the member on their own; what happens when someone doesn't pay is still up to your gym
- Any pending invoices stay on the account for staff to collect or void

### 💵 Prepaying Several Months {#prepay-months}

A member can pay for 2, 3, 6 or 12 months at once. Their regular billing skips those months and starts again the day after the prepaid period ends, unless the prepay used up the plan's last billing cycles (see [Plans With a Fixed Number of Billing Cycles](#plans-with-a-fixed-number-of-billing-cycles)). You need the *Manage Memberships* permission (owners and managers always have it).

Prepay works for monthly memberships of:
- Members billed by card through ManageMemberships
- Cash members with a paid-until date
- Cash members billed on a schedule (see [Scheduled Cash Invoices](#scheduled-cash-invoices)), when the schedule bills every month

#### Taking a Prepayment
1. Open the member's **Subscriptions** tab
2. Click **Prepay months** on the membership's card
3. Pick how many under **Months**. The popup shows:
   - The price per month × the number of months, for example *$40.00 per month × 3*
   - Any coupons on the membership, for the months they apply to
   - The **Processing fee** and **Tax**, when your gym charges them
   - The **Total**
   - The **Period covered**, for example *Jan 5 to Apr 4, 2027*
   - The new date: **New next charge date** for a card member, **New paid-until date** for a cash member, or **New next invoice date** for a cash member on a schedule
4. Click **Continue**, then confirm with **Charge $…** (card) or **Record $…** (cash)

Coupons, tax and the processing fee only apply to card prepays. A cash prepay is the member's cash rate, or their schedule amount, times the number of months, just like a normal cash payment.

:::info Card prepays use the primary card only
The charge goes to the member's primary card, and other saved cards aren't tried. If a bank account is the primary payment method, prepay isn't offered. Account credit isn't used: the popup says *"Account credit $… is kept for later renewals."*
:::

#### After It's Paid
- The membership card shows a **Prepaid until [date]** badge, with the last prepaid day
- The next charge (or the paid-until date, or the next scheduled invoice) moves past the prepaid months. Normal billing starts again the day after the prepaid period ends, if the plan still has billing cycles left
- The invoice is listed under **Financial** → **Invoices**. Its description includes the months, for example *3 months prepaid (Jan 5 to Apr 4, 2027)*, and the invoice page shows a **Prepaid period** line
- **Check-in limits:** on a level with a check-in limit, a card prepay refills the member's check-ins each prepaid month, on the day a normal renewal would have. A cash prepay doesn't, the same as normal cash billing

#### If the Card Is Declined
Nothing changes. The prepay invoice is voided, and there's no late fee, no retry and no change to the member's status. You'll see *"The card was declined: … Nothing was changed, and the prepay invoice was voided."*

#### If the Charge Can't Be Confirmed
Once in a while the payment processor doesn't say whether a charge went through. Don't charge the member again. The membership card shows *"Prepay charge of $… on [date] is unconfirmed. Check Stripe for this payment, then choose:"* (or CardPointe, if that's your processor). Look for the payment there, then click:
- **It went through**: the prepaid months are applied
- **It didn't go through**: the prepay invoice is voided and nothing else changes

Until you choose, the membership isn't billed for the months the prepay would cover. Switching, pausing, changing the billing date, adding items and adding a coupon aren't available, and the membership can only be cancelled immediately.

#### While a Membership Is Prepaid
Some changes would bill or skip months the member already paid for, so they wait until the prepaid period ends:

| Action | What happens |
|---|---|
| **Pause** | Not available: *"Prepaid until [date]. Pausing isn't available during a prepaid period."* |
| **Switch now** | Not available. The switch popup says *"Prepaid until [date]. Switch now isn't available."* **At period end** still works |
| Adding items | Not available: *"This member prepaid until [date]. Add items after [date]."* |
| **Update Next Invoice** | Only to the day after the prepaid period or later: *"This membership is prepaid until [date]. Choose [date] or later."* |
| **Edit Schedule** | The due day and how often can't change: *"This member prepaid until [date]. The due day and how often they're billed can't change until [date]."* The amount can still change, and the schedule can still be turned off. The next invoice date can change too, but only to the day after the last prepaid day or later: *"This member prepaid until [date]. The first invoice date must be [date] or later."* |
| **Prepay months** | Not offered again until the prepaid period ends |
| Cancelling or ending early | Allowed, with a warning such as *"This member prepaid until [date]. Ending now loses the remaining prepaid months. No refund is made."* |

:::warning No automatic refund
Ending a prepaid membership early doesn't refund anything. If you agree to give money back, refund it yourself in your payment processor.
:::

#### Plans With a Fixed Number of Billing Cycles
If a card member's level has **Max Billing Cycles** (see [Membership Levels](/docs/membership/membership-levels)), a prepay counts as that many cycles, and **Months** only offers what's left. If the prepay uses up the cycles that are left, billing doesn't start again after the prepaid period. With fewer than 2 cycles left, prepay isn't offered. Cash members on these levels can't prepay.

#### When Prepay Months Isn't Offered
The **Prepay months** button only appears when the membership can be prepaid. It doesn't appear for:
- Memberships billed directly by Stripe (managed in Stripe)
- Cash members with no paid-until date. Set one with **Collect Cash** first
- Cash members on a level with **Max Billing Cycles**
- Plans that aren't billed monthly
- Memberships that aren't active, are paused or have a pause booked, are in a trial, have a switch scheduled, or are already set to end
- Memberships with an unpaid invoice, or a charge that's still unconfirmed
- Levels that don't renew
- Memberships that are already prepaid
- Card members with no primary card, a bank account as their primary payment method, or no upcoming billing date
- Gyms that take card payments outside ManageMemberships

#### Reports
- [Financial Transactions](/docs/reports/financial): the **Membership prepayments** filter lists card and cash prepayments
- [Collected MRR](/docs/settings/dashboard-widgets#collected-mrr): a prepay is spread across the months it covers. For example, $120 for 3 months counts as $40 in each of those months

---

## 💰 Credit Balance Management

:::warning Important
All credit transactions are automatically logged for audit purposes.
:::

### 💡 Credit System Overview
The credit system allows you to:
- Add prepaid credits to member accounts
- Apply credits automatically to future invoices
- Track credit usage and balance history
- Provide customer service flexibility

### 📈 Current Balance Display
- **Positive Balance** - Shows available credit amount in green
- **Zero Balance** - Indicates no credits available
- **Real-time Updates** - Balance refreshes after each transaction

### ➕ Adding Credits

- **Amount Range:** $0.01 - $10,000.00
- **Common Uses:** Admin-added credits, refunds, promotional credits

#### Credit Addition Process:
1. **Enter Amount** - Specify dollar amount (minimum $0.01)
2. **Confirm** - Verify the credit purpose and amount
3. **Applied Immediately** - Credit is added to the member's balance right away

### ➖ Removing Credits

:::note Manual billing members only
The Remove Credits controls are only available for manual billing members. For Stripe-billed members, manage credits directly in Stripe.
:::

You can reduce a member's credit balance two ways:

| Action | When to use |
|--------|-------------|
| **Remove Credits** | Deduct a specific dollar amount (e.g. correct an overage) |
| **Clear balance to $0** | Zero out the entire balance at once |

#### Remove Credits process:
1. Enter the dollar amount to deduct in the **Amount to Remove** field
2. Click **Remove** — a confirmation modal appears showing the exact amount
3. Confirm to apply; the balance updates immediately

#### Clear balance to $0:
- Click the **Clear balance to $0** link (only visible when balance > 0)
- Confirm in the modal — the entire balance is removed in one action
- Bypasses the $10,000 per-submission cap since accumulated balances can exceed that limit

:::warning Audit trail
Both remove and clear actions write a `manual_credit_removed` audit entry recording the old balance, new balance, amount removed, and the staff member who performed the action.
:::

### 📊 Credit Usage
- **Automatic Application** - Credits used for future invoices
- **Priority Billing** - Credits applied before payment methods
- **Transparent Tracking** - All usage logged in transaction history

---

## 👥 Account Relationships

### 👨‍👩‍👧‍👦 Sub-Accounts (With Login Access)
Perfect for family members who need independent portal access:

- **Individual Logins** - Separate credentials for each family member
- **Shared Benefits** - Access to primary account's membership benefits
- **Independent Profiles** - Personal check-in history and preferences
- **Email Management** - Automatic welcome emails with password reset links

#### Creating New Sub-Accounts:
1. **Name & Email** - Required contact information
2. **Relationship** - Define family connection (spouse, child, etc.)
3. **Automatic Setup** - System generates secure login credentials
4. **Welcome Email** - Password reset link sent automatically

#### Linking Existing Members as Sub-Accounts:
Link existing members to create family account relationships while preserving their login credentials and history:

- **Search Existing Members** - Type name or email to find members
- **Preserve History** - Maintains check-in records, agreements, and account data
- **Automatic Membership Sync** - Sub-account inherits parent's membership level
- **Flexible Relationships** - Optionally define relationship type (spouse, child, etc.)
- **Instant Connection** - Link takes effect immediately

**Linking Process:**
1. **Search Bar** - Enter member name or email (minimum 2 characters)
2. **Select Member** - Choose from filtered results (max 10 shown)
3. **Define Relationship** - Optionally specify connection type
4. **Confirm Link** - Member becomes sub-account with preserved login

**Requirements & Restrictions:**
- Target member must not already have a parent account
- Target member must be in the same portal
- Member cannot link to themselves
- Existing member cannot be re-linked if already a sub-account

:::info Linking vs Creating
**Link Existing Members** when they already have an account with history you want to preserve. **Create New Sub-Accounts** for family members who don't have existing accounts.
:::

#### Breaking Out a Sub-Account
When a sub-account needs to become a standalone member (for example, a child who has aged out of a family plan), staff with the *Manage Memberships* permission can click **Break Out** in the Sub Accounts table under **Account & Access** on the member's page.

The person gets their own login, keeps their history, and has to sign their agreements again. They start without a subscription of their own unless a linked subscription was kept. If they need one, plan to set one up. See [Breaking Out a Sub-Account](./sub-accounts.md#breaking-out-a-sub-account) for the full steps and what to do afterwards.

### 📦 Bundle Accounts (Name-Only Access)
Ideal for tracking multiple members under one billing account:

- **No Login Required** - Simple name-based tracking
- **Membership Assignment** - Each bundle member can have different membership levels
- **Shared Billing** - All members bill to primary account
- **Easy Management** - Add/remove bundle members instantly

#### Bundle Member Management:
1. **Add Members** - Name and membership level selection
2. **Flexible Levels** - Different membership tiers per bundle member
3. **Instant Updates** - Changes take effect immediately
4. **Agreement Tracking** - Separate agreement requirements per member

:::tip Account Type Selection
- Choose **Sub-Accounts** when family members need app access and individual profiles
- Choose **Bundle Accounts** for simple name tracking without login complexity
:::

---

## 📄 Agreement & Document Management

### 📋 Agreement Types
- **Membership Agreements** - Standard terms and conditions
- **Liability Waivers** - Required safety documentation  
- **Bundle Agreements** - Separate documents for bundle members
- **Custom Forms** - Facility-specific requirements

### ✅ Completion Tracking
- **Signed Status** - Green checkmarks for completed agreements
- **Missing Documents** - Red alerts for outstanding requirements
- **Bundle Tracking** - Individual agreement status for each bundle member
- **Date Stamps** - Complete signature timeline

### 🖊️ Digital Signing
- **One-Click Access** - Direct links to signing interface
- **Multi-Party Support** - Handle bundle member signatures
- **PDF Generation** - Automatic document creation and storage
- **History** - Complete signing history with timestamps

---

## 💬 Communication Center

### 📧 Email Management
- **Send Individual Emails** - Choose who it's from (your own address, a shared one, or the gym default), format it with the editor, and personalize it with `{{first_name}}`. See [Sending Addresses](../settings/sending-addresses.md)
- **Email History** - Complete conversation timeline
- **Template System** - Pre-built message templates
- **Open & Click Tracking** - Each email shows whether it was opened (and how many times), when it was last opened, and whether any links were clicked. Hover a badge for details.

### 📱 SMS Messaging

:::note Plan Restrictions
Sending text messages and viewing the send text form requires a **Core**, **Growth**, or **Premium** plan. Text message history is visible on all plans if messages exist.
:::

#### Sending Texts
From a member's profile, you can send an individual text message directly:
1. Navigate to the member's **Activity** section
2. Type your message in the text area (160-character limit with a live character counter)
3. Click **Send Text**

The system checks that the member has a phone number on file and has not opted out before sending.

#### Receiving Texts
When a member replies to a text message, the system automatically:
- **Logs the message** in the member's text message history with a "Received" label
- **Notifies the portal owner** via email with the member's name, phone number, message content, and a direct link to the member's profile. The email reply-to is set to the member's email for easy follow-up.
- **Notifies the admin** with additional domain context

If a member's phone number exists across multiple portals, the system will skip processing and alert the admin to avoid cross-tenant issues.

#### Text Message History
The Activity section displays a complete two-way conversation log in a table with:
- **Date** — When the message was sent or received
- **Direction** — A color-coded badge: blue for **Received**, green for **Sent**
- **Message** — The full message content

#### Opt-Out Handling
When a member replies **STOP**, the system automatically:
- Marks them as opted out so no future texts are sent
- Removes their phone number from any prospect records
- Sends a confirmation reply: *"Thank you for opting out. You will no longer receive messages from us."*
- Notifies the admin

Delivery failures (e.g., invalid numbers, carrier blocks) also automatically opt the member out to prevent repeated failed sends.

---

## 💰 Financial Management

### 🧾 Invoice System
- **Generate Invoices** - Create custom billing statements
- **Payment Processing** - Accept online payments
- **Mark Paid** - Mark a pending invoice as fully paid in one click, no charge attempted
- **Record Payment** - Log a partial cash payment against an invoice's remaining balance; the invoice shows the updated balance still owed until it's paid in full
- **Void** - Stop collection on a pending invoice; it's marked "Voided" and the system no longer tries to collect it. You can void one directly, or choose to void them when marking a member Inactive or cancelling a subscription (see above)
- **Refund Processing** - Handle payment reversals
- **Add Item / Remove** - Add an item to a pending invoice or remove one, and the invoice total changes to match. See [Adding and Removing Items on a Pending Invoice](#adding-and-removing-items-on-a-pending-invoice)
- **Scheduled cash invoices** - Invoices created on a schedule for cash members and paid at the front desk. See [Scheduled Cash Invoices](#scheduled-cash-invoices)

#### Adding and Removing Items on a Pending Invoice
Open the member (**Members** → the member), click **Financial** in the sidebar and expand **Invoices**. Each pending invoice lists its items: the description, the quantity × unit price when the quantity is more than 1, and the amount.

You need the *Manage Memberships* permission to see the **Add Item** button and the **Remove** links (owners and managers always have it).

**To add an item:**
1. Click **Add Item** next to the invoice's other actions
2. Enter an item description, a unit amount ($) and a quantity
3. Click **Save**

The invoice total goes up by the item's amount. Items added this way don't get tax or a processing fee.

:::tip Manual invoices with no items
A manual invoice may have no items yet. The first time you add an item to it, the original charge becomes the first item, so it stays visible next to the new one.
:::

**To remove an item:**
1. Click **Remove** next to the item
2. Confirm

The invoice total goes down by that item's amount.

- **Can be removed:** add-ons, setup fees, pause fees, trigger fees and items added with **Add Item**
- **Can't be removed:** membership items, credits, discounts, tax and processing fees
- **Late fees:** still removed with the **Remove Late Fee** button

An item also can't be removed when:
- It's the only item left on the invoice. Use **Void** instead
- Removing it would bring the total below what has already been paid, for example with **Record Payment**
- The invoice has tax, a processing fee or a discount on it. **Void** the invoice and create a new one instead. A payment already recorded on it stays with the voided invoice and isn't moved to the new one, so create the new invoice for the remaining balance only

If a removal brings the remaining balance to zero, the invoice is marked paid. A member who was deactivated because of failed payments is reactivated once they have no other unpaid invoices; a member deactivated by staff stays inactive.

**Invoices that can't be edited:** cancellation penalty invoices, invoices billed directly through Stripe, an invoice whose earlier payment is still being confirmed, and paid or voided invoices.

- **Audit logged** — every add and remove is recorded under **Activity & History → Change History**, with the old and new totals
- **Editing a one-item invoice** — using **Edit** on an invoice with one item also sets that item's quantity to 1

:::info After you change an invoice
The member's next charge, a retry, or the member's **Pay** button collects the remaining balance (the new total minus anything already paid). Reminder or dunning messages that were already sent still show the old amount.
:::

### 💳 Payment Methods
- **Credit Card Management** - Add, update, delete payment methods
- **Default Payment** - Set primary billing method
- **Secure Processing** - Payment data is handled securely
- **Payment History** - Complete transaction timeline

### 📊 Transaction History
- **Complete Records** - All payments, refunds, and credits
- **Searchable History** - Filter by date, amount, or type
- **Export Capabilities** - Download transaction reports
- **Audit Compliance** - Detailed financial tracking

---

## 📈 Analytics & Reporting

### 🔄 Renewal Management
Understanding renewal timing is crucial for retention:

#### **Renewal Date Logic:**
- **Active Subscriptions** → Next scheduled billing date
- **Failed Payments** → Last successful payment date
- **Paused Subscriptions** → Date when pause ends

#### **Renewal Status Categories:**
- 🟢 **Good** - Active and current with successful payments
- 🟡 **Paused** - Temporarily suspended, not billing for the membership (a pause fee may apply)
- 🔴 **Failed** - Payment issues requiring immediate attention

### 📊 Check-In Analytics
- **Attendance Tracking** - Complete visit history
- **Class Preferences** - Most attended class types
- **Usage Patterns** - Peak usage times and frequency
- **Quota Management** - Remaining visits and expiration dates

---

## ⚡ Header Actions

:::note Plan Restrictions
Some features are available only on paid plans. Upgrade to access full functionality.
:::

### 💵 Cash Member Registration
For someone who truly pays in cash or gets a comped membership. It isn't the recommended way to add a member: a member added by hand has no card on file, no automatic billing, no welcome email and no signed waiver. For most new members, send your sign-up link instead. See [How to add a new member](./add-a-member.md).
- **Manual Entry** - Staff fill in the member's details, including their password
- **Collected box** - **Check if you've collected the amount due** starts unticked. Tick it only if you've taken the money; left unticked, the member is created inactive
- **Payment Tracking** - Record offline payments with **Collect Cash**
- **Bill on a Schedule** - Optionally put the member on a schedule as you register them, so invoices and reminders go out automatically. See [Scheduled Cash Invoices](#scheduled-cash-invoices)

### 💰 Collect Cash Payments
Streamlined cash transaction recording:
- **Quick Entry** - Fast payment processing
- **Receipt Generation** - Automatic payment confirmations
- **Tax Handling** - Proper tax calculation and reporting
- **Balance Updates** - Immediate account credit application
- **Every 2 weeks levels** - Each 2-week period covers 14 days, and the number you enter in **Number of 2-week periods** sets how long the payment covers
- **Members on a schedule** - Collect Cash is blocked for them; use **Record Payment** on their invoice instead. See [Scheduled Cash Invoices](#scheduled-cash-invoices)
- **First payment** - For a member who hasn't paid yet (for example a walk-in who signed the kiosk waiver and pays at the front desk), the amount includes the level's signup fee. See [Paying at the front desk](../kiosk.md#paying-at-the-front-desk)

### 📥 Export CSV
Download member contact info as a spreadsheet.

**Export CSV** in the header exports **every member matching your current search and filters** — so filter the list first, then export. To export only specific people instead, tick their checkboxes and choose **More actions → Export Contact Info (CSV)**.

Either way you get a file named `members-YYYY-MM-DD.csv` containing:

| Column | Notes |
|---|---|
| Name, Email, Phone | Phone falls back to the secondary number when no mobile is on file |
| Address, City, State, Zip | Blank where the member hasn't provided them |
| Membership Level | Blank for members without a level |
| Role | Member, staff, manager, or accountant |
| Account Active | Yes or No |
| Joined | The date the account was created |

The export never includes your own account or other portals' members, and exporting with no matching members shows a warning instead of downloading an empty file.

:::note
Exports are logged for security review, including who exported and how many records. Member contact details are personal data — handle the file accordingly and delete it when you're done.
:::

---

## 🚀 Best Practices

### 🎯 Workflow Optimization
1. **Daily Review** - Check failed payments and renewal alerts
2. **Weekly Cleanup** - Process pending agreements and inactive accounts
3. **Monthly Analysis** - Review renewal trends and member retention
4. **Quarterly Planning** - Analyze membership level performance

### 📋 Member Retention Strategies
- **Proactive Communication** - Contact members before payment failures
- **Flexible Options** - Offer pauses instead of cancellations
- **Credit Incentives** - Use credit system for customer service wins
- **Agreement Compliance** - Ensure all legal requirements are met

### 🔧 System Maintenance
- **Regular Backups** - Protect member data with frequent backups
- **Security Updates** - Keep payment systems current and secure
- **Performance Monitoring** - Track system response times and uptime
- **Staff Training** - Ensure team understands all features and workflows

---

:::success Need Help?
Visit our [Help Center](https://help.managememberships.com/docs/membership/members) for detailed guides on sub-accounts vs bundle accounts, or contact support for personalized assistance.
:::

---
sidebar_position: 7
---

# Kiosk

The kiosk is a self-check-in screen used by members to register for classes and mark attendance quickly. It can be used by individual members or bundle (family) accounts.  It is always located at yourdomain.managememberships.com/kiosk 

---

## How to Check In

### 1. **Enter your Info**
Type in **your email**, **name**, or **phone number** into the kiosk input field. The system will try to match it to your account.

- If **no match** is found, you’ll see an error.
- If **multiple matches** are found, you’ll be asked to pick one.

### 2. **Confirm Subscription**
The system checks if you have an **active membership** or valid **trial status**. If not, you won’t be able to proceed.

If your membership is **paused**, the kiosk says *Membership is paused until [date]*, or just *Membership is paused* when no resume date is set. A paused member can't check in until the subscription resumes, or until staff tap **Check In Anyway**. (A member whose account is marked inactive still sees *Member does not have valid subscription*.)

---

## Bundle Accounts

If your account includes **family members or dependents**, you’ll see a list of linked users after logging in.

### What you can do:
- Select a member from your bundle to check them in.
- View membership level names for each linked user.
- See which classes are available to each user.

### Sub accounts checking in bundle members

If you are a **sub account** (e.g., a spouse linked to a primary account), you can also check in dependents on the primary account. When you enter your own email at the kiosk:

1. Your own check-in button appears at the top.
2. Bundle members from the primary account appear below — tap any of them to check that person in.

Bundle member check-ins are recorded against the primary account’s history and quota, exactly as if the primary account holder had checked them in.

---

## Agreements

If any **waivers or agreements** are pending, you’ll be prompted to sign them before you can check in. You’ll need to complete those before continuing.

---

## Check In Anyway (Overriding a Blocked Check-In)

When a check-in is blocked — either by the subscription check (*"Member does not have valid subscription"* or *"Membership is paused until [date]"*) or by pending agreements — a yellow **Check In Anyway** button appears under the message.

Tapping it lets the member proceed past that block and continue to the normal class selection. If a member is blocked by both (no valid subscription *and* unsigned agreements), tap **Check In Anyway** on each message in turn — the kiosk remembers the first override while applying the second.

A few things to know:

- **It's recorded.** An overridden check-in is stamped with the reason it was overridden (`subscription_override`, `waiver_override`, or both), so it stays distinguishable from a normal check-in.
- **It's scoped to that member.** The override only applies to the member who was blocked, and it resets as soon as a new search is started or the panel is dismissed — it never carries over to the next person at the kiosk.
- **When to use it** — the front desk knows something the system doesn't yet: the member just paid cash, their renewal is being processed, or they'll sign the waiver after class. Use it as a bridge, then fix the underlying issue (record the payment, activate the subscription, or have them sign) so they aren't blocked again tomorrow.

---

## Available Classes

After validating your account:
- You’ll see a list of available classes **today**.
- The list is based on your gym’s time zone and your membership level.
- Only classes **within 10 minutes before or after the start time** will appear.

### Time Window
Check-in opens **10 minutes before** and closes **10 minutes after** the listed class time.

---

## Class Check-In

When a class is shown:

1. Tap the class name to check in.
2. You’ll see a message confirming successful check-in with your name and the class title.

---

## Common Messages

| Message                          | Meaning                                                              |
|----------------------------------|----------------------------------------------------------------------|
| `Member not found`               | Your input didn’t match any users. Try again.                        |
| `Multiple matches found`         | Choose from the list shown to continue.                             |
| `Member does not have valid subscription` | Your membership may be inactive or expired. Staff can tap **Check In Anyway** to override. |
| `Membership is paused until [date]` | Your membership is paused and resumes on that date (or just `Membership is paused` if no resume date is set). Staff can tap **Check In Anyway** to override. |
| `You have agreements to sign`   | You need to sign documents before check-in. Staff can tap **Check In Anyway** to override. |
| `You are now checked in`        | Success! You’re marked present for your class.                      |

---

## Kiosk Waiver Signup

Walk-ins without an account can sign up and sign your waiver on the kiosk waiver page. It is always located at yourdomain.managememberships.com/kiosk/waiver. Their new account gets the level you pick under **Settings → Portal Settings → Member Requirements → Kiosk Waiver Membership Level**, and the page can take payment for that level. You can also offer several levels for walk-ins to choose between, or switch card payment off and take payment at the front desk.

### What the walk-in pays

It depends on the level you picked:

| Level | At the kiosk |
|-------|--------------|
| **Free** | No charge. The walk-in just signs up and signs the waiver. |
| **Paid, doesn't renew** (**Is Recurring** off), for example a $25 "Drop-in" level with **Expiration Days** set to 1 | The walk-in pays by card. The charge is the level's price plus any **Signup Fee**. |
| **Recurring** (monthly etc.) | No charge at the kiosk. The walk-in signs up and signs the waiver. |

- **Family or minor members** added on the form don't change the price.
- **Returning members** who enter their email just re-sign their waiver. They are never charged.

### How a paid signup works

1. The walk-in fills in their details and signs the waiver.
2. They enter their card in the **Secure Payment** box, which shows the level and the amount.
3. They tap **Sign + Pay**.

The card is charged first. The account is only created if the payment goes through.

- **Declined card:** nothing is saved. The walk-in can check their card details or use a different card.
- **Something fails after the charge:** the payment is refunded automatically.
- **Cards that need extra bank verification (3D Secure)** can't be used at the kiosk. The card isn't charged, and the walk-in is asked to use a different card.

After a paid signup:

- The walk-in gets a receipt by email.
- If the level has **Number of check-ins / class credits** set, they get those check-ins.
- The payment shows on the member's **Financial** tab under **Transaction History**, and in the [Financial Transactions](./reports/financial.md) report. To refund it, click **Refund Full** next to the payment on the member's **Financial** tab.

### Offering a choice of levels

Some gyms want walk-ins to pick, for example a free **Drop-in** or a paid **10 for 10** class pack. In **Settings → Portal Settings → Member Requirements**, add the extra levels under **Additional Kiosk Waiver Levels**.

- **Leave it empty** and nothing changes. The kiosk waiver page goes straight to the form for your one **Kiosk Waiver Membership Level**.
- **Add one or more levels** and the page first asks **What are you signing up for?** It shows a card for the main level and each extra level, with its price (or **Free**). The walk-in taps one and gets the normal waiver form for that level. A **Change** link takes them back to the choices.
- **Each level works by its own rules.** A free level has no card step. A paid level that doesn't renew takes the card, as described above. A recurring level isn't charged at the kiosk.
- **Returning members** who enter their email just re-sign their waiver and are never charged.

### Taking payment at the front desk instead

Under **Kiosk Waiver Membership Level** there is a switch, **Collect payment at kiosk waiver**. It is on by default, so nothing changes unless you turn it off. It only affects paid levels that don't renew. Free and recurring levels behave the same either way.

When it is **off**:

- The walk-in signs the waiver with no card step. The page says "You'll pay $X for (level) at the front desk after you sign up", and the button reads **Complete Signup**. This also works if your gym doesn't have Stripe card payments set up.
- They are saved as **unpaid**. Their membership isn't active, they can't check in, and **Check In Anyway** isn't offered, until you take the payment.
- On the member's profile and in the Members list they show as **Awaiting Payment**.
- To take the payment, open **Collect Cash** for that member. The amount is pre-filled with the level's price **plus the signup fee**. For a level that doesn't renew, the membership runs from the day you take the payment.
- If they come back to the kiosk and re-sign before paying, they are reminded to pay at the front desk.

:::note
Members who were registered unpaid with **Register Cash Member** work the same way: their first **Collect Cash** payment includes the signup fee, they show as **Awaiting Payment**, and they can't use **Check In Anyway**.
:::

### Card payments must be set up

Taking payment at the kiosk needs Stripe card payments set up for your gym. If they aren't:

- The kiosk waiver form still shows, with a notice. New walk-ins are asked to see the front desk. Returning members can still re-sign their waiver.
- When you save a paid level in **Portal Settings**, you see the warning **Kiosk waiver can't take payments yet**.

### How to set it up

1. Go to **Members → Membership Levels** and create the level walk-ins pay for. For example: name it "Drop-in", set **Price** to $25, turn **Is Recurring** off and set **Expiration Days** to 1. See [Membership Levels](./membership/membership-levels.md).
2. Go to **Settings → Portal Settings → Member Requirements**. Pick the level as the **Kiosk Waiver Membership Level** and click **Save Settings**.
3. Optional: to let walk-ins choose, add more levels under **Additional Kiosk Waiver Levels**. To take payment at the front desk instead of by card, turn off **Collect payment at kiosk waiver**.
4. Open yourdomain.managememberships.com/kiosk/waiver and do a test signup with your own card. Check that the receipt email arrives and that the payment shows under **Transaction History** on the new member's **Financial** tab. When you're done, refund it there with **Refund Full**.

:::tip
On the kiosk device, turn off the browser's "save card" / autofill payment option, so one walk-in's card isn't offered to the next.
:::

---

## Safety Briefing Kiosk

The safety briefing has its own kiosk at `/kiosk/briefing`, unlocked with an employee's own code. See [Safety Briefing](./safety-briefing.md).

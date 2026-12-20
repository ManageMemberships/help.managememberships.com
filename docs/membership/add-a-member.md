---
sidebar_position: 1.5
---

# How to add a new member

The best way to add a new member is to let them sign themselves up with your sign-up link. They enter their own card, set their own password and sign your waiver, so billing, the app and the door all work from day one.

You can also add a member by hand, but they miss out on a lot. Keep that for the few cases that need it. See [Not recommended: adding a member by hand](#by-hand).

:::tip Someone at the front desk with a card?
They can scan your QR code or open your link on their own phone, right there at the desk. It's still the best way.
:::

---

## Recommended: let the member sign themselves up {#self-registration}

Every membership level has its own sign-up link. Share the link for the level the person wants.

1. Go to **Members → Membership Levels**.
2. Click **Share** on the level's row.
3. A popup named after the level opens, for example **Share Bronze**. It has the sign-up link with **Copy**, a QR code, **Download SVG** and **Download PNG (print)**. If you can use the URL Shortener, there's also a **Shorten** button.

{/* SCREENSHOT 1: Membership Levels list with the Share button on a row.
![The Membership Levels list with the Share button on a level's row](/img/add-a-member/share-button.png) */}

![The Share popup with the sign-up link, Copy, the QR code and the download buttons](/img/add-a-member/share-popup.png)

The same link, with **Copy** and **QR code** buttons (and **Shorten**, if you can use it), also shows as **Public link** when you edit the level. See [Copy, Shorten and QR code](../communication/url-shortener.md#copy-shorten-and-qr-code-next-to-your-links).

### Ways to share it

- **Text or email the link.** If you see **Shorten**, click it first for a short link that's easier to send.
- **Print the QR code** for the front desk or the door. **Download PNG (print)** gives you a file ready to print.
- **At the desk**, let the person scan the QR code or open the link on their own phone.

The sign-up page opens with that level picked. If they want a different one, they can click **See all plans**.

### Someone already in Prospects CRM

1. Go to **Marketing → Prospects CRM** and open the prospect.
2. Click **Send Registration Link**.
3. Pick the **Membership Level** and send it.

{/* SCREENSHOT 3: the Send Registration Link popup on a prospect, with Membership Level picked.
![The Send Registration Link popup with a Membership Level picked](/img/add-a-member/send-registration-link.png) */}

The prospect gets an email with the sign-up link for that level. It's sent by email only, so the prospect needs an email address. Once a prospect is marked **Converted**, the button isn't shown. See [Prospect CRM](../communication/prospect-crm.md).

---

## What the member does, and what they get {#what-they-get}

On the sign-up page, the new member:

1. Picks the level. If they used a level's link, it's already picked.
2. Fills in their details and enters their own card.
3. Sets their own password under **Password** and **Confirm Password**, then clicks **Sign Up**.
4. Signs your waiver when they log in. Their dashboard shows **Membership Agreements** with a **Sign Now** button, and the portal asks them to sign before anything else.

{/* SCREENSHOT 4: the member's sign-up page on a test gym, opened from a level's link (card fields and Sign Up visible). Use a test card and test details.
![The sign-up page with the level picked, the card box and the Sign Up button](/img/add-a-member/sign-up-page.png) */}

They get:

- Their card on file, with automatic billing
- A welcome email
- An app login with the password they chose
- A signed waiver
- Door access that works, for the doors their level opens

:::note
- Free and trial levels don't ask for a card.
- If the level has **Requires Approval** on, the member doesn't pay until you approve them. See [Membership Levels](./membership-levels.md).
:::

---

## Not recommended: adding a member by hand {#by-hand}

:::warning Use this only when you have to
For example, when someone truly pays in cash, gets a free (comped) membership, or can't sign up on their own. If they can use your link, use the link.
:::

### What a member added by hand misses

- **No card on file and no automatic billing** to start with. To add a card, see [A card member, added by hand](#a-card-member-added-by-hand). Staff take each payment with **Collect Cash**, except for a member on a cash invoice schedule: use **Record Payment** on their invoice instead. See [Scheduled Cash Invoices](./members.md#scheduled-cash-invoices).
- **No welcome email.**
- **Staff type the password**, and nothing sends it to the member.
- **No signed waiver.** The door refuses them until they log in and sign it, or sign it on the [kiosk waiver page](../kiosk.md#kiosk-waiver-signup).

### A member who pays cash

1. Go to **Members → Members** and click **Register Cash Member**.
2. Fill in the form.
3. **Check if you've collected the amount due** starts unticked. Tick it only if you've taken the money. Left unticked, the member is created **inactive**.
4. Click **Save User**.

![The Add Cash Member form with the Check if you've collected the amount due box and Save User](/img/add-a-member/register-cash-member.png)

To send them invoices and reminders on a schedule, see [Scheduled Cash Invoices](./members.md#scheduled-cash-invoices).

### A comped (free) member

1. Go to **Members → Members**, click **Register Cash Member** and fill in the form.
2. Leave **Check if you've collected the amount due** unticked, then click **Save User**.
3. On the member's page, go to **Subscriptions** and click **Manual/Cash Subscription** to open it.
4. Pick the **Membership Level**. **Click in Price and type 0.** Set the **Start Date**. Leave **End Date (Optional)** empty for a comp with no end. Click **Add Manual Subscription**.
5. Go to **Overview** and turn on **Active**. The member was created inactive, so without this step they can't get in.

:::warning Click in Price and type 0
The **Price** box shows a grey *0.00*, but that's only a hint, not the price. If you leave the box as it is, the subscription is set at the level's full price (for example $25.00/month), not $0. Click in **Price** and type **0**, then check that the new subscription shows $0.00.
:::

![The Manual/Cash Subscription form with 0 typed in Price](/img/add-a-member/comp-manual-subscription.png)

{/* SCREENSHOT 7: the Overview section of the member's page with the Active toggle.
![The Active toggle in the member's Overview](/img/add-a-member/active-toggle.png) */}

### A card member, added by hand

1. Go to **Members → Members**, click **Register Cash Member** and fill in the form.
2. Leave **Check if you've collected the amount due** unticked. If you tick it, a paid cash period is recorded and the card is billed on top of it.
3. Click **Save User**.
4. On the member's page, go to **Financial** and click **Add New Card** under **Payment Methods**. Enter the card.
5. Go to **Subscriptions**, open **Add New Credit Card Subscription**, pick the level and click **Add Subscription**.
6. Click the **Cash Member** badge at the top of the page and confirm, so it says **Card Billing**. The badge is hidden on narrow phone screens, so use a computer or tablet for this step.

Add the card before the subscription: without a card, the subscription can't be added. The member turns active once the first card payment goes through.

### Staff accounts

Staff aren't added this way. Add them under **Settings → Staff**. See [Staff](../settings/staff.md#-adding-new-staff).

:::tip Ask Janus
[Janus](../janus.md) can walk you through these steps. It can't add a member for you, and it can't set one up for you to approve.
:::

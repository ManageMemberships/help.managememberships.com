---
sidebar_position: 7
---

# Door Access

The **Door Access** report shows a log of all door access events — both successful scans and denied attempts. This helps you monitor facility usage, track member attendance, and investigate security events.

---

## Time Period

Filter the log by time period:
- **Last 24 Hours** (default)
- **Last 7 Days**
- **Last 30 Days**
- **Last 90 Days**
- **All Time**
- **Custom** - Specify a custom date range

---

## Access Log

The log shows each door access event including:
- Member name
- Door name
- Access time
- Whether access was granted or denied
- Access method (QR code, card, etc.)

Use this report to identify unusual access patterns, verify member attendance, or troubleshoot door access issues.

---

## Possible Tailgates

When someone scans in, the door unit takes a photo a few seconds later. With [Tailgate Detection](/docs/settings/privacy-controls#tailgate-detection) turned on, ManageMemberships checks that photo with AI (OpenAI). If 2 or more people seem to come in together on one scan, the entry is marked **Possible tailgate**.

- A red **Possible tailgate** badge shows in the **Tailgate** column. Hover over it to see the reason.
- Turn on the **Possible tailgate** filter to see only those entries.
- Click **View Image** to open the exact photo that was checked.

:::warning Warning only
Tailgate Detection never locks, unlocks or blocks a door. It can miss some tailgates and flag some entries by mistake, so always check the photo before acting on a warning.
:::

It works best when the door camera clearly sees the doorway. If the photo doesn't show the door, nothing is flagged.

### Not a Tailgate

If the photo shows a false alarm, click **Not a tailgate** on the entry and confirm. The badge is removed and the entry no longer shows in the **Possible tailgate** filter.

Owners and managers can always do this. Staff need both the **View Door Access Reports** and **Manage Doors** permissions (see [Staff](/docs/settings/staff)).

---

## Paused Members

A member whose subscription is paused is turned away at the door, the same as before. Their scan shows **Denied: membership paused** in the log, so you can tell a paused member from one with a payment problem. The member is also told by text (or by email if they have no phone number or have opted out of texts) that their scan was blocked because their membership is paused.

To see why a specific member is being denied, use the [Door Access Debugger](/docs/settings/doors).

---

## Unknown Scans

Scans that don't match any member also appear in the log, shown as **Unknown** along with what was scanned:

- An unrecognized email address is shown as-is — useful for spotting typos or someone scanning a card from a deleted account
- An invalid QR token is shown as a short fingerprint (e.g. `qr-token:a1b2c3...`) rather than the raw code, so the log never contains a usable credential

Common statuses for unknown scans:

| Status | Meaning |
|--------|---------|
| `denied-unknown` | The scanned email or QR code didn't match any member |
| `denied-legacy-email` | An email-based QR code was scanned, but legacy email codes are disabled for your portal (see [Digital Cards](/docs/settings/digital-cards)) — the member needs to re-add their wallet card or use the app |

You can search the log by the scanned input, just like member names.

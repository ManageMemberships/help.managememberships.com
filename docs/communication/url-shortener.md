---
sidebar_position: 10
---

# URL Shortener

The URL Shortener creates compact, trackable links that can be used in text campaigns, emails, banners, and other communications. Short URLs use the `mbrs.app` domain for a clean, professional appearance.

---

## Overview

Short URLs are automatically created when you use features like referral links or `{refer_link}` variables in campaigns, or when you click **Shorten** next to one of your links (see [below](#copy-shorten-and-qr-code-next-to-your-links)). They provide click tracking and analytics for your links.

## URL Details

Each short URL tracks the following information:

| Field | Description |
|-------|-------------|
| **Short URL** | The shortened link (e.g., `mbrs.app/abc123`) |
| **Destination** | The original full URL the short link redirects to |
| **Clicks** | Total number of times the link has been clicked |
| **Last Click** | When the link was last clicked |
| **Created** | When the short URL was created |
| **QR** | A QR code that encodes the short URL for easy scanning |

---

## Copy, Shorten and QR code next to your links

Wherever the owner app shows one of your gym's shareable links, you'll find three buttons next to it: **Copy**, **Shorten** and **QR code**.

### Where you'll find them

| Where | What you'll see |
|-------|-----------------|
| **Membership Levels** edit form | Next to the **Public link** |
| **Events** edit form | Next to the **Public link** |
| **Classes** edit form | Next to the **Public View Link** |
| **Packages** edit form | Next to the **Shareable Link** |
| **Resources** edit form | Next to the **Public View Link** |
| **Membership Levels**, **Squeeze Pages**, **Pages** and **Blog** lists | A **Share** button on each row |
| **Drip Campaigns**, email step **Link Builder** | **Shorten** and **QR code** under the **Generated URL** |
| Dashboard **Leaderboard** widget | A **Share** button next to the leaderboard link |
| Scoreboard welcome page | The same buttons under your leaderboard link |

A few things to know:
- In edit forms, the link appears once the item has been saved.
- Squeeze Pages show **Share** only on active pages, and Pages and Blog only on published ones.
- In the Link Builder, Shorten and QR code always use the link you've just built, so pick the link type, membership and coupon first.

### Copy

Copies the full link, ready to paste into an email, a text or a social post.

### Shorten

Turns the link into a short `mbrs.app` link and shows it under the full link, with its own **Copy** button. Shortening the same link again gives you the same short link, so you don't end up with duplicates. Every short link also appears in the list on this page, with its clicks.

**Shorten** only shows for people who can use the URL Shortener: people with the **Manage Text Campaigns** permission, on Core plans and above.

### QR code

Opens a **Share** popup named after the item (for example "Share Monthly"), with the link, its QR code and two downloads:
- **Download SVG** — a sharp file that scales to any size, for print shops and design tools.
- **Download PNG (print)** — a large 2048 × 2048 image, ready for flyers and posters.

Once a short link exists, the QR code uses it, which makes it quicker to scan. The popup tells you whether it scans to the short link or the full link.

The **Share** buttons on list rows and on the Leaderboard widget open the same popup, with **Copy** and **Shorten** inside it.

:::note
Private links, such as card-update links or login links, can't be shortened or turned into QR codes. They give access to someone's account, so they should only ever reach the person they were sent to.
:::

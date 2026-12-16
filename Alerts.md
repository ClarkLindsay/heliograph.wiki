Heliograph can tell you when something needs you, so you don't have to open it to find out. It sends one message when
a problem starts and one when it's gone. A problem that clears itself within a few minutes never alerts.

## What it tells you about
| Alert | When |
|---|---|
| **Syncing has stopped** | A whole sync cycle fails: Hardcover can't be reached, or your Hardcover token was rejected. |
| **&lt;Service&gt;: login failing** | A service rejects Heliograph's login, e.g. the Goodreads cookie expired or a StoryGraph cookie was signed out. Nothing goes to that service until it's fixed. |
| **Goodreads: browser check needed** **(0.13.0+)** | Goodreads' bot check is blocking a page Heliograph needs, and waiting didn't help. Your login is fine. The alert says what to do ([more](Goodreads#when-goodreads-wants-a-browser-check-0130)). |
| **&lt;Service&gt;: N book(s) keep failing** | Books that fail on a service cycle after cycle, with their errors. Not sent while that service's login is failing (that alert covers it). Turn off with **Alert when books keep failing**. |
| **BookOrbit: progress isn't reaching Hardcover** | The same problem as Home's BookOrbit warning ([what to do](BookOrbit#progress-stuck-on-hardcover)). |

A problem alerts once it has lasted **Alert once a problem has lasted this many minutes** (15 by default; 0 = at
once). Each problem is sent once, not every cycle, and "Fixed: …" follows when it's gone. Restarting Heliograph
doesn't repeat an alert or send a false "Fixed".

Problems also show on **Home** as **⚠ Needs you**, whether or not alerts are set up.

On a phone, the number on the app's icon clears when you open Heliograph **(0.13.0+)**. Home keeps showing the problem
until it's fixed.

## Setting it up
In **Settings → Alerts**, each channel folds open on its own and has a badge: *On*, *Off* or *Not set up*. Open the ones
you want, fill them in, press **Save settings**, then that channel's **Send a test alert**.

### Notifications from Heliograph (no other app)
*From 0.11.0.* Open Heliograph on the device, go to **Settings → Alerts** and press **Turn on for this
device**. Do this on each device you want them on; the list there shows them all and turns any of them off.

- **iPhone and iPad** (iOS 16.4 or later): in Safari, tap **Share → Add to Home Screen**, then open Heliograph from the
  Home Screen and turn notifications on there. Safari itself can't receive them.
- **Brave** on a computer or Android: if you get *"Registration failed - push service error"*, open
  `brave://settings/privacy`, turn on **Use Google services for push messaging**, restart Brave and try again.
- Heliograph must be opened at an `https://` address, and the server must be able to reach your browser's push service
  (Apple, Google or Mozilla). That service carries the messages but can't read them.
- The app's icon shows the number of open problems, where the device supports it. It's updated by each notification
  and whenever you open Home.
- They're for alerts only unless you change **Use notifications on your devices for**.
- Signing out turns them off on that device.

### ntfy (a notification on your phone)
1. Install the ntfy app ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) or
   [iOS](https://apps.apple.com/app/ntfy/id1625396347)) and subscribe to a topic. Anyone who knows a topic's name on
   ntfy.sh can read it, so make it long and random, e.g. `heliograph-7f3k9q2m`.
2. In Heliograph, set **ntfy topic URL** to `https://ntfy.sh/<your topic>`. With your own ntfy server, use its address
   instead. If the topic needs a login, create an access token in ntfy and put it in **ntfy access token**.

### Email
Set **Email alerts to**, then pick your provider under **Email provider**: it fills in the server, port and security
and says which password to use. Pick **Other** to type them yourself; for reference:

| Provider | SMTP server | Port | Security | Username / password |
|---|---|---|---|---|
| Gmail | `smtp.gmail.com` | 587 | starttls | your address, and an [app password](https://myaccount.google.com/apppasswords) (not your Google password) |
| Outlook.com | `smtp-mail.outlook.com` | 587 | starttls | your address and password |
| Fastmail | `smtp.fastmail.com` | 465 | ssl | your address and an app password |

**Send from** can stay blank: it uses the SMTP username.

### Webhook (Slack, Discord, Home Assistant, …)
Put the webhook URL in **Webhook URL**. Heliograph POSTs JSON:
```json
{"title": "Goodreads: login failing", "message": "…", "level": "problem", "text": "title + message", "content": "the same"}
```
Slack reads `text` and Discord reads `content`, so their incoming-webhook URLs work as they are. `level` is
`problem`, `fixed` or `digest` (the weekly digest). The URL is stored like a password, as webhook URLs usually contain their own key.

## Which channel gets what

Each channel has a **Use … for** setting: **Alerts and the weekly digest** (the default, except for notifications on
your devices, which start on *Alerts only*),
**Alerts only** or **Weekly digest only**. For example, set ntfy to *Alerts only* and email to *Weekly digest only*
to get problems on your phone and the digest in your inbox. **Send a test alert** tries only the channel
it's on, whatever that channel is used for, unless it's off.

To stop a channel without losing its settings, choose **Nothing (off)** and save. Its address, token and password stay
for when you turn it back on. Problems still show on Home. One that's still there when you turn a channel back on is
sent then, unless another channel already sent it.

## Weekly digest
Turn on **Weekly digest** and pick a **Weekly digest day**. At the first sync after 6 pm that day (your container's
time zone), Heliograph sends your week in books by every channel you've set up:

```
Your week in books: 2 finished
Dec 4 – Dec 10

Finished: 2
• Dune by Frank Herbert ★4.5
• Emma by Jane Austen
Pages read: 1,240

Reading now:
• Middlemarch — 40%

2026 Reading Goal: Goal reached: 24 of 20 books, 4 more than planned.

Sent to your services this week: 14 update(s) (Goodreads 7, StoryGraph 7)
Needs you: nothing
```

It goes once a week even if the container restarts. If Hardcover can't be reached, the rest still goes out.
**Send the digest now** (on **Weekly digest**) sends one straight away, so you can see it (save first if you
changed something). On a webhook it arrives with `level` `digest`; on ntfy at normal priority.

## Several users
Each user sets up their own alerts and hears only about their own books and logins.

## What the emails look like

Alert and digest emails come in Heliograph's look: the gradient header with the app icon, a coloured badge,
and for the digest number tiles, covers, progress bars and a chip per service. They follow your mail app's light or
dark mode and carry a plain-text copy. The icon is attached to the email, so it always shows; book covers are
Hardcover's pictures, so apps that block remote images show lettered tiles until you allow them.
Any sender photo comes from your mail app, not from Heliograph.

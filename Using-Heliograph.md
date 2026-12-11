A tour of the web UI, tab by tab. These are the tabs from **0.11.0**.

## Home
- **Getting started**: a short list, until Hardcover and a service are set up.
- **Syncing**: the last result, the next run, and **Sync now**.
- **⚠ Needs you**: anything that needs your attention. Heliograph can also [send you an alert](Alerts).
- **Services**: a login test and the linked, no-match and error counts for each one. A service's icon opens your profile
  there.
- **Currently reading**: click a book to open it.

### Next in your series
For each series you've finished a book of, Home suggests the next book that's out and isn't on any of your Hardcover
shelves. It skips novellas such as #2.5 and translations.
- A book's cover or title opens it on Hardcover.
- **Want to read** adds the book to your Hardcover Want to Read. It then syncs to your services like any other book.
- **Hide series** stops suggestions from that series.
- **Release calendar** lists the next book of a series when it isn't out yet, soonest first, with a countdown. Dates
  come from Hardcover; books without one are at the end. Press its heading to fold or open it: it starts folded on a
  phone, and each device remembers how you left it.
- It's worked out at most every 6 hours. **Check again** redoes it now.

## Books
Every Hardcover book, with its status, progress and a chip for each service: linked, recorded, no match, error or
skipped. [What "recorded" means](FAQ#what-does-recorded-mean-on-the-books-tab).

**Add a book** searches Hardcover, or takes a pasted hardcover.app link, and puts the book on your Want to Read.

Click a book to open its page:
- **Push to all services** sends its current status, progress and rating everywhere.
- **Find edition…**, **Unlink** and **Skip** fix how it's linked: see [Linking and matching](Linking-and-Matching).
- **Share card** makes [a picture of the book to share with friends](First-Sync#share-card-after-090).
- **Series** shows every numbered book in order, with your status on each and **Want to read** on the ones you don't
  have. **Author** has a short biography and how many of their books are on your shelves. Both link to Hardcover.
- **Similar books** lists Hardcover's similar books, leaving out those on your shelves and in the same series.
  A cover or title opens the book there.
- **History**, at the bottom, lists what was sent to each service and when, and anything that failed. A failure
  retried every cycle shows once, with a count. The last 100 entries are kept.

## Reading
- **Reading goal**: your Hardcover goal for the year, whether you're ahead of an even pace, and what it takes to finish.
  Set the goal itself on Hardcover.
- **Reading stats**: books, pages, hours listened, average rating, days a book, top authors and genres, and books
  finished by month or year. Pick 30 days, 12 months, this year, last year, all time or your own dates.
- **Your year in books**: see [Your year in books](First-Sync#your-year-in-books-after-090).

## Tools
Occasional jobs: [importing your library](First-Sync), the
[health check](First-Sync#health-check-after-090),
[Hardcover cleanup and linked editions](First-Sync#tidying-up-afterwards-optional), [BookOrbit](BookOrbit), and a
live **Log** you can filter.

## Settings
Pick a section along the top. Saved secrets are never shown: leave a field blank to keep its value, or press **Clear**
to remove it. Settings given as `HELIOGRAPH__...` environment variables show as locked. Changes apply on the next
cycle. Every setting is in the [Settings reference](Settings-Reference).

## On your phone
Open Heliograph in your phone's browser and add it to the Home Screen (iPhone: **Share → Add to Home Screen**). With an
`https://` address it can also:
- send [notifications](Alerts#notifications-from-heliograph-no-other-app);
- open without a connection, showing what it last loaded. That copy stays on the device and is removed when you sign
  out.

On Android, long-press the icon for **Add a book**, or share a page to Heliograph. An installed copy reloads by itself
after Heliograph is updated.

## App keys
**Account → Apps** makes keys for your own apps and scripts. A key can see and sync your books, but can't change your
password, picture, users or keys. It's shown once, and **Disconnect** stops it at once.

Send it as a header: `Authorization: Bearer <key>`.

| Request | What it does |
|---|---|
| `GET /api/app/summary` | What Home shows: sync status, problems, services, current books and goal |
| `GET /api/app/search?q=...` | Finds a book on Hardcover by text or a hardcover.app link |
| `POST /api/app/want` with `{"book_id": 123}` | Adds that book to your Hardcover Want to Read |

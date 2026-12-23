A tour of the web UI, tab by tab. These are the tabs from **0.11.0**.

## Home
- **Getting started**: a short list, until Hardcover and a service are set up.
- **Syncing**: the last result, the next run, and **Sync now**.
- **⚠ Needs you**: anything that needs your attention. Heliograph can also [send you an alert](Alerts).
- **Services**: a login test and the linked, no-match and error counts for each one. A service's icon opens your profile
  there.
- **Currently reading**: click a book to open it. After a few days of reading, each one says about when you'll finish it
  at your pace over the last two weeks **(0.12.0+)**.

- **What should I read next?** **(0.14.0+)**: while you aren't reading anything, three books from your Want to Read
  list: the next one in a series you've been reading, a short one (350 pages at most), and one that has waited a long
  time. **Others** shows more. Books that aren't out yet are left out.
- **How was it?** **(0.14.0+)**: a book you finished in the last two weeks without a rating shows five stars. Tap one,
  or its left half for a half star, and the rating goes to Hardcover, then to your services. **×** stops asking about
  that book. If Hardcover got a rating in the meantime, that one is kept. With [BookOrbit](BookOrbit), the rating also
  goes there if **Copy your Hardcover star ratings and reviews into BookOrbit** is on. To turn this off:
  **Settings → Sync**.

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

**Sort** orders the list by status (the default), title (a leading The, A or An doesn't count), author's surname,
recently read, recently finished, recently added, rating or progress **(0.14.0+)**.

**Add a book** searches Hardcover, or takes a pasted hardcover.app link, and puts the book on your Want to Read.

Click a book to open its page:
- **Push to all services** sends its current status, progress and rating everywhere.
- A book you've finished more than once shows each read's dates **(0.12.0+)**.
- **Hardcover → Find edition…** switches your Hardcover edition, and each service's **Find edition…**, **Unlink** and
  **Skip** fix how it's linked: see [Linking and matching](Linking-and-Matching). Picking another edition sends that
  edition the book's status, progress, dates and rating straight away **(0.14.0+)**.
- **Share card** makes [a picture of the book to share with friends](First-Sync#share-card-0100).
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
- **Your year in books** and **your month in books**: see [Your year in books](First-Sync#your-year-in-books-0100).

## Tools
Occasional jobs: [importing your library](First-Sync), the
[health check](First-Sync#health-check-0100),
[Hardcover cleanup and linked editions](First-Sync#tidying-up-afterwards-optional), [BookOrbit](BookOrbit), and a
live **Log** you can filter. **Copy** **(0.14.0+)** copies the lines shown, for a bug report. Read them through before you
post them: they can include book titles and your username.

### Backup (0.12.0+)
Once a day, Heliograph saves a copy of your whole Hardcover library: every book with all its reads, ratings, reviews,
lists and notes, and what each book is linked to on your services. The last 14 days are kept, and the first of each
month for a year, in a `backups` folder with your other data. Making a backup changes nothing on Hardcover.
- **Everything (JSON)** is the complete copy. **For other book apps (CSV)** uses Goodreads' layout, which most book apps
  can import, but holds one finish date per book and whole stars only.
- A failed backup is tried again every hour and never replaces a good one. After a few days you get an
  [alert](Alerts).
- Backups contain your private notes and reviews, and aren't encrypted. They never contain logins.

#### Put something back (0.14.0+)
Pick a day and press **See what changed**. Heliograph compares that copy with your Hardcover library now:
- **Gone** lists books that are no longer in your library, and ratings, read dates, reviews and private notes that were
  there and now aren't.
- **Changed to something else**, folded, lists the ones that now say something different, so you can go back to the old
  one.
- Normal reading isn't listed: books you've started, finished, rated or added since.

Tick what you want back and press **Put back**. Until then nothing is written. Good to know:
- Each book is read again just before it's written. If it changed after you looked, it's left alone, and says so.
- Nothing is ever deleted. When a book changes shelf, Hardcover may add a read of its own. Heliograph uses that one for
  a read it's putting back, or tells you about it.
- A book that was removed comes back with its shelf, rating, review, private notes, edition and reads, and stays linked
  to the same editions on your services.
- Lists, and your notes and quotes on a book, are in the backup file but can't be put back with this.

### Library checkup (0.12.0+)
In **Hardcover cleanup**. It lists likely mistakes: a finish date before the start, a date in the future, the same read
or book twice, reads that overlap, and books marked Read without a finish date. A book's title opens it on Hardcover,
where you can put it right. **It's fine** stops listing one. The checkup only looks; it changes nothing.

## Settings
Pick a section along the top, or type in **Search settings** to find one wherever it is **(0.13.0+)**. Saved secrets are never shown: leave a field blank to keep its value, or press **Clear**
to remove it. Settings given as `HELIOGRAPH__...` environment variables show as locked. Changes apply on the next
cycle. Every setting is in the [Settings reference](Settings-Reference).

## On your phone
In the installed app, pull down on any page to refresh it, which also brings in a new version of Heliograph **(0.13.0+;
on Home and Books only in 0.12.0)**. On Home it also starts a sync.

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

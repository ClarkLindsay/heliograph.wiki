### Does Heliograph change anything on Hardcover?
Syncing never does. It only reads Hardcover, through the official API, and sync is one way: Hardcover → your other
services. The exceptions only write when you press their button. Two are under **Tools → Hardcover cleanup** (the
**Hardcover** tab before 0.6.1), where it's **Apply**:
- **Reading dates from Goodreads** (0.5.0+) fills in missing start dates. See
  [the question below](#hardcover-has-my-finish-dates-but-not-my-start-dates).
- **Hardcover editions** (0.3.0+; on the Import tab before 0.5.0) changes a book's edition, for example from a
  translation to an edition in your language. See
  [Linking and matching](Linking-and-Matching#fixing-the-edition-in-hardcover-itself).

The others:
- **Putting something back** from a backup (0.14.0+): see [Backup](Using-Heliograph#put-something-back-0140).
- **A star rating** you tap on Home for a book you've just finished (0.14.0+).
- **Want to read**, wherever Heliograph suggests a book.

From 0.6.4, **Tools → BookOrbit → Mark as owned** also adds your BookOrbit books to your Hardcover **Owned** list,
only when you press it (or turn on its setting).

The other [BookOrbit](BookOrbit) features (0.6.0+) write to BookOrbit, not Hardcover. BookOrbit's own Hardcover sync may then
send what it has to Hardcover, which is why Heliograph is careful about what it changes there.

### Hardcover has my finish dates but not my start dates
That's how a Goodreads import into Hardcover works: it brings the date you finished each book but not when you started.
From 0.5.0, open **Tools → Hardcover cleanup** (the **Hardcover** tab before 0.6.1) and press **Scan Goodreads** under **Reading dates from Goodreads**. You need a
working Goodreads login in Settings, but Goodreads syncing doesn't have to be on.

The scan reads your Goodreads *My Books* list and your Hardcover reads, and pairs each Goodreads reading session with
the Hardcover read that has the same finish date. Missing start dates are pre-selected. Anything that would replace a
date Hardcover already has, or add a read, is listed for you to tick if you want it. Nothing changes until you press
**Apply**.

### If I remove a book from Hardcover, is it removed from my other services?
Only if you turn it on (0.3.0+): **Settings → When you remove a book from Hardcover, also remove it from your services**.
- `want` removes books that were on Want to Read. `all` removes any status, which also deletes your rating and review
  there.
- Removed books are spotted within about 30 minutes.
- **Safety:**
  - An entry is never removed if another book still in your library is linked to it. For example, swapping a single
    volume for an omnibus that matched the same Goodreads book leaves that Goodreads book alone.
  - If more than 5 books disappear at once, nothing is removed: a card in Tools → Import asks you to confirm or dismiss.
  - An empty library from Hardcover is never treated as "everything removed".
- Works for StoryGraph, Goodreads, Fable and Pagebound.

Changing a book's *status* in Hardcover is always synced; this setting is only about removing books.

### I listened to some books. Will they be linked to print editions?
No (0.3.0+). If your Hardcover edition is an audiobook, Heliograph prefers an audiobook edition on each service, and
on StoryGraph it moves an existing entry onto one. Books you read in print or ebook avoid audiobook editions.

### Will it overwrite my existing history on Goodreads, StoryGraph and the rest?
Not by default. The first run is a **baseline**: it records your library and sends nothing. After that, only changes
you make in Hardcover are sent. If you use Tools → Import, keep **Skip books that are already up to date** ticked and
preview first. See [Your first sync](First-Sync).

### Does it sync reviews?
From 0.6.0, yes, if you turn on **Settings → Sync reviews**. A review you write or edit on Hardcover goes to
Goodreads, StoryGraph, Fable and Pagebound (not LibraryThing yet), with its spoiler flag where the service has one.
- A review that's already there (say, imported from Goodreads long ago) isn't sent again.
- A different review you wrote on a service yourself is left alone, unless you also turn on **…even replacing a
  different review…**.
- Deleting a review on Hardcover never deletes it anywhere else.

If you use [BookOrbit](BookOrbit), your Hardcover reviews and star ratings are also copied into it.

### Does it sync books I own?
From 0.6.4, yes (on by default, **Settings → Sync owned books**). Books on your Hardcover **Owned** list are marked as
owned on Goodreads (*I own a copy of this edition*), StoryGraph and Pagebound. Fable has no owned option.
- Take a book off your Owned list and it's unmarked, but only where Heliograph marked it. A book you marked as owned
  on a service yourself is never unmarked.
- If you use [BookOrbit](BookOrbit#mark-as-owned-064), **Mark as owned** puts your whole BookOrbit library on the list.

### Does it sync my favorites?
From 0.6.5, yes (on by default, **Settings → Sync favorites**). Books on your Hardcover **Favorites** list go to:
- **StoryGraph:** its own favorites.
- **Fable:** your list called **Favorites** (make it in Fable first).
- **Goodreads:** a **favorites** shelf (the name is a setting, `favorites_shelf`), made the first time a book goes on it.
- **Pagebound:** a **favorites** shelf, made if you don't have one.

As with owned books, a book taken off your Favorites list comes off only where Heliograph put it.

### My progress went backwards on a service
From 0.6.4 it shouldn't. If Hardcover says you're further back in a book you're still reading, Heliograph holds that
progress instead of sending it: the services keep the further position. Home shows a banner, the Books
filter has **↩ Progress went back**, and the book asks **Yes, send it** or **No, keep my services' progress**.
- It usually means an app reset its position (an audiobook player starting from the wrong spot, say). Fix it there
  and syncing carries on as normal.
- Starting a re-read isn't counted. Switching between the audiobook and the ebook compares percentages, so it isn't
  mistaken for a jump.

### What does "recorded" mean on the Books tab?
Heliograph has noted where the book stands for that service but hasn't linked it to a book there yet. A service's
first sync only records your library; each book is found and linked the first time it changes on Hardcover. It isn't an
error. To link them all now, use **Tools → Linked editions → Link everything** (0.8.0+). See
[Linking and Matching](Linking-and-Matching#linking-everything-at-once-080).

### If I change something on Goodreads, does it come back to Hardcover?
No. Changes made on the other services aren't read or copied anywhere. Make changes in Hardcover.

### How quickly do changes show up?
Within one poll interval, which is 5 minutes by default. Click **Sync now** on Home to check right away.

### Do I need KOReader?
No. Heliograph started as a port of the KOReader plugin [ShelfSync](https://github.com/Lyfts/ShelfSync), but it works
with anything that updates your Hardcover library: the Hardcover app, the website, or a reading app that syncs to it.

### Is it safe for my accounts?
Fable uses an official API, and Pagebound uses the same API as its own website. Goodreads, StoryGraph and LibraryThing
are **unofficial**: Heliograph replays your logged-in session the way your browser would. That may go against those
services' terms of use, and there is always some risk to the account. Heliograph acts only on your own account, at a
modest pace. See [Goodreads → Avoiding WAF challenges](Goodreads#avoiding-waf-challenges).

### Where are my passwords stored?
In `config.json` in the Docker volume, in plain text **unless you set up encryption**. See [Security](Security).

### Can I run it on a Raspberry Pi or a NAS?
Yes. The image is built for linux/amd64 and linux/arm64. Any device that runs Docker Compose v2 works.

### Can I use it for more than one person?
Yes (0.4.0+). Everyone gets their own account on the sign-in page, with their own Hardcover token, services, settings
and library. The first account is the admin, who invites the others with one-time codes (**Users → Create invite
code**). See [Security → Accounts and sign-in](Security#accounts-and-sign-in-040).

A shared Goodreads cookie refresher works too: see
[Goodreads → Several people on one refresher](Goodreads#several-people-on-one-refresher-040).

Before 0.4, run a separate copy per person. In that copy's `docker-compose.yml`, change `name:`, `container_name:` and
the port.

### I forgot my password
The admin can delete your account and invite you again; your data folder is kept aside, not deleted. If you're the
admin, run `docker compose exec -it heliograph python -m heliograph --reset-password NAME` on the server, then
`docker compose restart`.

### How do I add real service logos?
Put files named like `goodreads.png` (`.svg`, `.png`, `.webp` or `.jpg` also work) in the `icons/` folder next to
`docker-compose.yml`. The keys are `hardcover`, `goodreads`, `storygraph`, `fable`, `pagebound` and `librarything`. To
replace the app's own icon, add `icons/heliograph.png`. Logos are other companies' trademarks, so they're never
included in the repo.

### Why do some links open the app on my phone and others don't? (0.7.0+)
A phone only opens a book app when that service's website says its app handles those links. Goodreads, Hardcover
and Fable do, so on a phone their links open the app. StoryGraph, Pagebound and LibraryThing don't, so their links
open in the browser.

### How do I uninstall it?
```sh
docker compose down -v      # -v also deletes the data volume (settings, links, history)
```
Then delete the folder. Leave out `-v` to keep your data.

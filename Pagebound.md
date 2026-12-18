Pagebound is synced through **the same API its own website uses**, signed in with your email and password.

## What syncs
| Hardcover | Pagebound |
|---|---|
| Want to Read / Currently Reading / Read | Interested / Current / Finished |
| Paused / DNF (off by default) | Paused / DNF |
| Progress | pages or % |
| Rating | half stars (rounded down). A rating taken off on Hardcover is removed here, unless its review has text **(0.10.0+)** |
| Start and finish dates | Hardcover's dates for the read (start date from **0.6.6**; before that, only the finish date). Books shelved earlier have no start date: an [import](First-Sync#what-can-be-compared-before-writing) fills them in. Dates changed on Hardcover later are sent within about an hour, and a book you're reading gets Hardcover's start date instead of today's **(0.10.0+)** |
| Owned / Favorites | owned flag / a *favorites* shelf (0.6.4+ / 0.6.5+) |
| Your other lists, if you send them **(0.13.0+)** | a shelf of the same name. A list called **TBR** or **To Be Read** is different: its Want to Read books go to Pagebound's own *TBR* shelf instead of *Interested*. Books you're reading or have read keep their own shelf. See [`lists`](Settings-Reference#sync-behaviour-common) |

## Credentials
Enter your Pagebound **email** and **password** in Settings.

**Signed up with Google or Apple?** Set a password on your Pagebound account first. Heliograph can only sign in with
an email and password.

## Matching
Pagebound has **no ISBN lookup**, so every book is matched by title and author. **(0.2.0+)** Heliograph searches the
title on its own, limited to the book's authors, then the title alone in case Pagebound spells the author differently.
Putting the author's name in the search text, as older versions did, made Pagebound rank comics, box sets and
biographies with that name in their *title* above the book itself. See [Linking and matching](Linking-and-Matching).

If a book still isn't found automatically, open **Find edition…** and search. Removing the subtitle often helps.

## Linking by hand
Paste the book's page link, e.g. `https://pagebound.co/books/8804d280-1d5a-4f53-8f31-d46b4d4d81b2`, into
**Find edition…**. **(0.2.0+)** Heliograph looks up Pagebound's internal ID for you. On 0.1.0, paste it in the
`<number>:<uuid>` form the edition picker shows instead.

## Books Pagebound doesn't have (0.14.0+)
When Pagebound has no match for a book and the book is linked on Goodreads, its Pagebound row has an **Add to
Pagebound** button. Pagebound adds the book from its Goodreads page, as its own **Add a missing book** does, and
If Pagebound says which book it made, that's linked at once. Otherwise Heliograph looks for it 2 and 10 seconds later, then at 30 seconds, a minute and 15 minutes, and links it when it shows up (Pagebound's search can take half a minute to list a new book). Pagebound's volunteer librarians review new books later.

## Already on your shelves as another entry (0.6.6+)
Pagebound often has the same book more than once, for example *Nemesis Games* and *Nemesis Games (The Expanse
Book 5)*. If a book is linked to one record but you already have the other on your shelves, Heliograph won't add a
second copy. The book shows **Already on your shelves as …**:
- **Use this** links your own entry, and syncing carries on there.
- **Push current status now** adds the linked record as well, if you really want both.

**(0.14.0+)** An entry that's linked to another of your books is never offered, so the next book in a series isn't taken
for the one you have. Picking one with **Find edition…** settles it too.

## Environment variables
`HELIOGRAPH__pagebound__enabled`, `__email`, `__password` (or `__password_FILE`), `__home_url`.

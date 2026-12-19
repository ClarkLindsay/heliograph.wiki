Before Heliograph can update a book on a service, it needs to know which book on that service is *yours*. It finds
the match once, remembers the link, and uses it from then on.

## How automatic matching works
1. **ISBN first.** If the Hardcover edition has an ISBN, Heliograph looks it up on the service. Pagebound has no ISBN
   lookup, so it goes straight to step 2.
2. **Then title and author,** judged by **smart matching** (below).
3. **No confident match? It leaves the book alone.** Heliograph doesn't guess, because a wrong link would push your
   status to someone else's book. The book is flagged **⚑ no match**, its best near miss is offered as a
   **suggestion**, and matching is retried every 6 hours.

## Smart matching (0.6.0+)
Smart matching decides whether a search result is your book. It runs entirely on your own server: no AI service, no
download, nothing sent anywhere.

- **It reads titles the way you would.** Volume numbers in any form (*Vol. 2*, *Volume II*, *Book Two*, *#2*), series
  tags such as *(Mistborn, #2)*, subtitles, edition notes (*Anniversary Edition*, *Unabridged*) and small differences
  (*vs* / *versus*, *&* / *and*) are understood. *"White Sand, Vol. 1"* matches *"White Sand, Volume 1"*, but never
  *Volume 2*.
- **Hard no's:** it never links a box set, omnibus, study guide, summary or dramatised adaptation to a single book, a
  different volume, or a book by someone else.
- **Authors:** a service that lists only the main author of a co-written book still matches.
- **Subtitles:** if Hardcover's title has a subtitle the service leaves off (*"The Hobbit, or There and Back Again"* vs
  *"The Hobbit"*), it matches when the author agrees. If it's the *service's* title that adds one (*"Green"* vs
  *"Green: The Beginning and the End"*), it only links on its own when the ISBN or page count agrees too; otherwise it
  becomes a suggestion.
- **Second tries:** when the first search finds nothing usable, it searches again with the main title and the
  author's surname, then the title alone (one extra search on Goodreads, which is stricter about request rates).
- **Suggestions:** a result it's fairly sure of, but not sure enough to link alone, is shown on the book and in the
  *Not matched* list in Tools → Import with how sure it is and why. **Use this** links it.
- **It learns from you.** **Find edition…** shows its verdict on every result. When you pick one there, it nudges its
  weights towards the kind of result you chose. It's a small model (a handful of weights, kept close to the defaults)
  stored per account. **Settings → Sync → Smart matching** shows what it has learned and can reset it.

## The right edition: language and format (0.3.0+)
StoryGraph, Goodreads and Fable say which language and format each edition is, and Heliograph uses that:
- **Language:** only editions in your **Preferred edition language** (Settings, default English; leave it blank to
  allow any) are linked. A translation with the same title won't be picked.
- **Format follows your Hardcover edition:**
  - **Read** (print or ebook in Hardcover): audiobook editions are avoided, unless you turn off
    **Avoid audiobook editions**.
  - **Listened** (an audiobook edition in Hardcover): an audiobook edition is preferred. If the service has none,
    print is used.
- **StoryGraph:** when the search turns up an audiobook or a translation, Heliograph picks an edition of the same work
  that fits: Hardcover's own ISBN first, then print, then digital. If your existing entry is on the wrong edition, it
  is **moved** with StoryGraph's own "switch to this edition", keeping your dates, rating and review. A preview only
  reports it.
- **Goodreads and Fable:** an edition that doesn't fit is skipped, and the next match is tried.
- **Pagebound and LibraryThing** don't say which edition is which.

### When the title is written another way (0.14.0+)
If Hardcover's title finds nothing, Heliograph also searches for:
- **your edition's own title**, such as *Henry V* when Hardcover calls the book *The Life of King Henry the Fifth*;
- **the book's editor**, because some services list an anthology under its editor instead of its writers.

These only link when the title is the same to the word. Anything less is a suggestion for you to accept. A series or
imprint in brackets at the end of a service's title, such as *(Folger Shakespeare Library)*, doesn't count as a
difference.

### Linking everything at once (0.8.0+)
When you turn a service on, its first sync only *records* where each book stands on Hardcover. It doesn't search the
service, so those books show **recorded** in blue on the Books tab until something changes and they get linked.
**Tools → Linked editions → Link everything** links them all now, on every service you sync to:
1. Books already on your shelves there are matched to them first, by ISBN, then by title and author. If Hardcover
   has no ISBN for a book, the ISBN of its entry on your other services is used. On your own shelves, an entry with
   the same author and the same title apart from a subtitle or series tag counts, but only if it's the only one that
   fits (0.9.0+).
   The same pass also fixes links that matching set up wrongly. Links you made by hand are never changed (0.9.0+):
   - a book linked to an edition that isn't on your shelves moves to the entry that is;
   - two books linked to the same entry are matched again, and any that still share an entry are named in the log.
2. Every book still unlinked is searched for, including books that recently failed to match.
3. It only links: nothing is sent to the services.

Books it can't find stay unlinked; link those by hand (below). If a service fails three books in a row (for example
Goodreads' bot check), the rest of its books are left for this run and counted as *not tried*: run it again later.

### Checking the editions you already have
**Tools → Linked editions** (on the Import tab before 0.6.1) checks every linked book:
1. **Check editions** lists the books linked to the wrong language or format, and what would be done about each. It
   only looks. Books a service wouldn't answer for are listed apart under **Couldn't check** (0.8.0+), not as wrong
   editions: run the check again later for those.
2. **Fix them** relinks those books. On StoryGraph your entry is moved to the right edition. On Goodreads and Fable
   the current status is sent to the new edition; the old entry stays there for you to remove.

## Fixing a book with no match
1. Open **Books** and set the filter to **Flagged: no match**, or open the **Unmatched** list in Tools → Import.
2. Click the book, then **Find edition…** next to the service.
3. The search box is filled in with the title and author. Click **Search**, or edit the text and search again. Removing
   a subtitle often helps.
4. Click **Use this** next to the right edition. Covers are shown next to your Hardcover cover to help you choose.
5. Books recorded during a *baseline* are assumed to already be correct on the service, so click
   **Push current status now** to send the current status.

### Pasting a link instead
If you've found the book on the service's website, paste its URL (or ID) into **Find edition…** and link it directly:

| Service | Paste |
|---|---|
| Goodreads | `https://www.goodreads.com/book/show/12345…` or just `12345` |
| StoryGraph | `https://app.thestorygraph.com/books/<uuid>` |
| Pagebound | `https://pagebound.co/books/<uuid>`. **(0.2.0+)** Heliograph looks up the internal ID for you; on 0.1.0, paste the `<number>:<uuid>` the picker shows |
| LibraryThing | `https://www.librarything.com/work/12345` or just `12345` |
| Fable | **(0.6.0+)** `https://fable.co/book/<title>-<isbn>` or the book's id. Before 0.6.0, use the search |

An edition you pick is linked even when Heliograph wouldn't choose it itself, for example one the service labels as
another language or an audiobook **(0.14.0+)**. Services sometimes label an edition wrongly, and you can see which one
it is.

**Find edition…** looks the same for Hardcover and every service **(0.14.0+)**, in two parts:

- **Book on …**: the book it's linked to, marked **Yours**, then search results and a box to paste a link, to link
  another book instead.
- **Edition on …**: the editions of that book, yours marked **Yours** and listed first, then those in your preferred
  language. **Use this** makes another one yours there, and the book is sent to it again.

Every row shows the cover, the format and other details, and an **open ↗** link. Chips filter either list to Print,
Audiobook or Ebook. Where a service doesn't say an edition's format, Hardcover's record of that edition does.
**Hide editions** closes the picker.

Each service's editions come from the service itself. Goodreads' come from Hardcover, which records which Goodreads
entry each of its editions is. On StoryGraph, picking an edition moves your entry there with StoryGraph's own
switch edition. On Pagebound, which keeps every edition under one book, it changes the edition of your entry.
LibraryThing keeps one entry per book, so it has no editions to pick. Hardcover can't move your reading to another
book, so for Hardcover only the edition can be changed.

## Other options per book
To see every book you've chosen to skip a service for, set the Books filter to **⊘ Skipping a service**
**(0.14.0+)**.

- **Unlink** forgets the link. The next sync matches the book again.
- **Skip** never syncs this book to this service. That's useful for editions you track differently there.
- **Push to all services** (top of the book) sends the current status, progress and rating everywhere at once.
- **Hardcover ↗** (top of the book, 0.6.0+) opens the book on Hardcover at the edition your library uses.

## Fixing the edition in Hardcover itself
If **Hardcover** has the wrong edition, say a translation you never read, use the **Hardcover editions** card under
**Tools → Hardcover cleanup** (the Hardcover tab in 0.5.0–0.6.0, the Import tab before that):
1. **Find non-English editions** lists your books whose Hardcover edition isn't in your preferred language. For each
   one it pre-selects the most-used edition in the same format.
2. **Apply** changes that book in your Hardcover library after you confirm. Your status, rating and dates stay, and any
   reading session on the old edition moves with it.

### One book at a time (0.14.0+)
To switch any one book, in any language or format, open it on the **Books** tab and press **Find edition…** under
**Hardcover**, above your services. It lists the most-read editions of each format with their covers, yours marked
**Yours**, then those in your preferred language. Filter by Print, Audiobook or Ebook, and press **Use this** on the
one you want. Your status, rating and dates stay, and any reading session on the old edition moves with it.

Whether you change it here or on Hardcover, Heliograph then sends the book to each service again, so what goes out
fits the new edition. If you use [BookOrbit](BookOrbit), its copy of the book takes the new edition too: BookOrbit
sends its own Hardcover edition along with your reading progress, so otherwise the next page you read there would
put the old edition back. A BookOrbit book whose Hardcover edition is locked keeps it.

These, and **Reading dates from Goodreads** on the same tab, are among the few parts of Heliograph that write to
Hardcover, and only when you press the button. If the right book is a
different *book* on Hardcover (for example, a single volume vs. an omnibus), change it on Hardcover itself.

## BookOrbit
To get the Hardcover links in a BookOrbit library right (book, edition and language), see [BookOrbit](BookOrbit).

## Service-specific behaviour
- **StoryGraph** follows to the edition you already have a status on, as long as it fits (see above).
- **Progress** is mapped to the linked edition's page count. Page 100 of a 400-page Hardcover edition becomes page 125
  on a 500-page edition.
- **Audiobooks** (0.4.2+): when Hardcover has your progress as time listened, it is sent as a percentage of the
  audiobook's length, whatever the progress mode. It uses the percent step size.

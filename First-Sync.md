The first time a service is turned on, Heliograph has to decide what to do with the books already in your Hardcover
library. There are two choices.

| Mode | What happens | Choose it when |
|---|---|---|
| **baseline** (default) | Records your library as it is now and **pushes nothing**. Only *later* changes are sent. | You've already imported your history into that service, or you only care about books from now on. |
| **import_all** | Pushes your whole library to the service. | The service is new or empty, and you want everything copied over. |

The setting is **When you turn on a service**, at the bottom of **Settings → Services** (`HELIOGRAPH__common__initial_sync`). Each service
gets its own first run, so a service you turn on later doesn't resend anything to the others.

## The safer way: baseline, then Tools → Import
Keeping **baseline** and running an import by hand from **Tools → Import** gives you more control:

1. Open **Tools → Import** and choose the services and the statuses to send: Want to Read, Reading, Read, Paused, DNF.
2. Leave **Skip books that are already up to date** ticked. Heliograph reads what each service already has and writes
   only what differs:
   - a book already on the right shelf, with the same rating and read dates, is skipped;
   - a missing book is written;
   - a wrong rating gets only the rating fixed.
3. Tick **Preview only** for the first run. Heliograph does all the searching and matching, then reports what *would*
   be sent and which books have no match, without changing anything.
4. Check the results, [link any unmatched books](Linking-and-Matching), then run it again without **Preview only**.

You can download a full log (`.txt`) or a results table (`.csv`) from Tools → Import. Logs are also saved in the data
volume under `imports/`.

### What can be compared before writing
| | Goodreads | StoryGraph | Fable | Pagebound | LibraryThing |
|---|---|---|---|---|---|
| Shelf / status | ✓ | ✓ | ✓ | ✓ | ✓ |
| Rating | ✓ (when shown on the page) | ✓ | ✓ | | |
| Finish date | ✓ | ✓ (0.10.0+) | ✓ (0.10.0+) | ✓ | ✓ |
| Start date | | ✓ (0.10.0+) | ✓ (0.10.0+) | ✓ (0.10.0+) | |

Anything a service can't read back is assumed correct when the book is already on the right shelf.

**Filling in missing dates (0.10.0+).** Books that were on StoryGraph, Fable or Pagebound before Heliograph sent
dates there have no start date, and on StoryGraph and Fable their finish date is the day they were shelved. Run an
import for those services with only **Read** ticked: the books whose dates differ from Hardcover's are re-sent, and
the rest are skipped. A book with no finish date on Hardcover keeps the dates the service has.

## Big imports and Goodreads
An import sends many requests to Goodreads in a row, and that can trigger its WAF bot check. Heliograph retries
challenged requests and slows down by itself **(0.8.0+)**, but it's still kind to keep it gentle:
- import Goodreads **on its own**, rather than together with the other services;
- raise **Seconds between Goodreads requests** to 5–10 for the import;
- don't repeat full imports more than you need to.

See [Goodreads → Avoiding WAF challenges](Goodreads#avoiding-waf-challenges).

## Tidying up afterwards (optional)
Once your services are in sync, the **Tools** tab (0.6.1+) has a few one-off jobs. You only need them if something
looks off:
- **Hardcover cleanup:** if you came to Hardcover through a Goodreads import, fill in the start dates it left out and
  switch books on a translated edition to your language. They write to Hardcover
  only when you press **Apply**.
- **Linked editions:** **Link everything** links the books your first sync only recorded, and **Check editions** checks
  that every book is linked to the right edition (not an audiobook or a translation) and fixes the ones that aren't.
- **BookOrbit:** only if you use [BookOrbit](BookOrbit).

## Your year in books (0.10.0+)
Each December, Heliograph greets you with your year in books: a set of pages you tap through. It's
made from the reads you finished that year on Hardcover: how many books and pages, your busiest months, top genres
and moods, your most-read author, favorites, a few records, and how the year began and ended. The last page has
**Share picture**, so you can show your friends. (In January it shows the year just ended, if you didn't see it in December.)

It pops up once. After you close it, find it on the **Reading** tab under **Your year in books**, which can also
open any other year.

**Your month in books (0.14.0+)** is the same for a single month, also on the **Reading** tab: this month so far, or any
of the last 24. It compares the month with the one before, and has its own picture to share.

## Share card (0.10.0+)
In **Books**, open a book and press **Share card**. You get a tall picture to share with your friends:
the cover, your stars, the title and author, when you finished it (or started, if you're reading it) and the start of
your review. A review marked as having spoilers is left off. The picture is made on your own server from Hardcover's
data, and nothing is posted anywhere.

- **On a phone** the card opens inside Heliograph. Press **Save / Share…** to save it or send it to another
  app. **Close** takes you back to the book. (Over plain http the share button isn't offered: press and hold the
  picture to save it.)
- **On a computer** it downloads as a PNG.

## Health check (0.10.0+)
**Tools → Health check** reads what each service holds for every book linked there and compares it with Hardcover:

- the shelf;
- the rating, including one still on a service after you took it off Hardcover (Pagebound's rating is read from your
  reading list; Goodreads only when its page shows it);
- the start and finish dates of finished books, where the service keeps them;
- the start date of a book you're reading (0.10.0+).

Tick the services to check and press **Check**. Every book is read, so it takes a while: Goodreads alone is several
seconds a book, and you can **Stop** at any time. Each difference is listed under its book, and the ones Heliograph can
send are ticked. Nothing changes until you press **Fix**: the ticked books are sent from Hardcover again, then read
back to confirm (**✓ fixed**, or what still differs).

Some differences can't be sent from Hardcover, for example a finish date on a service for a book Hardcover has no
finish date for. They're listed for you to put right on the service itself. Books not linked on a service aren't
checked; the message counts them ([Linked editions](#tidying-up-afterwards-optional) links them).

## If an import has failures
- A failed book is retried twice, after a pause. The pause is longer for login problems.
- Five login failures in a row pause that service.
- At the end, failed items get up to two more rounds, each only after the service passes a login check.
- Anything still failing is listed with its error, and **Retry failed** re-runs just those books.

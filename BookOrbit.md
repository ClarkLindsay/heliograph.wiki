[BookOrbit](https://github.com/bookorbit/bookorbit) is a self-hosted ebook and audiobook library with its own
Hardcover sync. When you read a book in BookOrbit, it sends your status, progress and dates to Hardcover. From there,
Heliograph sends them on to Goodreads, StoryGraph and the rest.

For that to land on the right book, each BookOrbit book needs the right **Hardcover book** and **edition**. From
0.6.0, Heliograph sorts that out for your whole library under **Tools → BookOrbit** (its own tab in 0.6.0). It can also copy your Hardcover star
ratings and reviews into BookOrbit.

## Setting it up
In **Settings → BookOrbit** (from 0.6.1 it's the last section, folded away until you open it):

| Setting | What to enter |
|---|---|
| **BookOrbit URL** | How Heliograph reaches BookOrbit. From Docker that's usually `http://host.docker.internal:3000`. |
| **API key** | Create one in BookOrbit under **Settings → API keys**. It's stored encrypted, like every other secret. |
| **BookOrbit address in your browser** | Where *you* open BookOrbit, for example `https://bookorbit.example.com`. The **BookOrbit ↗** links use it. Leave it blank if you open both apps as `localhost`. |

Press **Test** to check the key.

### Your libraries (0.15.0+)
If you have more than one library in BookOrbit, choose under **Settings → BookOrbit → Your libraries** which ones
Heliograph works with. The books of a library you untick are left alone: nothing of theirs goes to Hardcover, and the
BookOrbit tool, covers, shelves, Want to Read and Owned skip them.
- The libraries you have when you update stay on, so nothing changes until you untick one.
- A library you make later stays **off** until you tick it. It's marked **New** in the list.
- BookOrbit sends your reading progress to Hardcover itself. To keep a library's progress off Hardcover too, leave it
  out in BookOrbit's own Hardcover settings.

## Tools → BookOrbit
Until BookOrbit is set up, this only shows a short note pointing you to Settings.

**Scan BookOrbit** checks every book and lists what it would change. **Nothing is written until you press Apply.**

### What it checks
- **The Hardcover book**
  - A wrong link (another title, author or volume, or a box set instead of one book) is replaced.
  - A missing link is found by ISBN, then by title and author, using [smart matching](Linking-and-Matching).
  - **(0.6.3+)** Hardcover often has several records for one book. When your Hardcover library has the book under a
    different record, the scan uses your library's record, so BookOrbit's own sync doesn't add the book to your
    Hardcover library a second time. If the two records are only a subtitle apart, it asks you under *Needs a look*.
  - When it isn't sure, it shows its best guess as a **suggestion** with how sure it is and why.
- **The edition**
  - A book that's already in your Hardcover library keeps **the edition from your library entry**: the one you read.
    If you read the paperback, BookOrbit points at the paperback, even though you own the ebook.
  - Any other book gets the **English** edition that matches your files: an ebook file → the ebook edition; only audio
    → the audiobook edition; neither → print. It never picks an audiobook when you have the ebook.
- **The language:** set to `eng`. English written any other way (`English`, `en`, `en-US`…) is tidied up; other
  languages are flagged for you to look at.

Fields you've **locked** in BookOrbit are never changed.

A linked Hardcover book whose title differs is kept **(0.14.0+)** when one of its editions has your ISBN, when the linked
edition has your title, or when you picked the match yourself.

### Working through the list
- **Filter chips** group the books: *Left off Want to Read* **(0.14.0+)**, *Wrong Hardcover book*, *Not linked yet*, *Edition*, *Language*, *Needs a look*,
  *Set aside* and *Done*. The counts only include books still waiting.
- **Select all / suggestions / none**, then **Apply**. A ticked book that only has a suggestion is linked to it.
- **Use this** links a suggestion straight away.
- **Find on Hardcover…** on any book:
  - searches Hardcover and shows the matcher's verdict on each result, with covers;
  - or paste a Hardcover **book** URL, slug or id (Heliograph picks the edition by the rules above), or an **edition**
    URL or `edition:<id>` (that exact edition is used).
- **Not on Hardcover: set aside** is for books Hardcover doesn't have (some self-published or digital-only releases, for example). Scans
  skip them from then on, even a full recheck. **Check it again** brings one back.
- **Links to compare:** each book links to itself in **BookOrbit ↗**, to the Hardcover book it's **linked now ↗**
  (when that's being replaced) and to the **proposed** one.
- **Done** lists the books you've linked or applied, and the books that were already right.

### Rescans
- Books found right are remembered and skipped next time, unless something about them changes. Tick **Recheck every
  book** to look at all of them again.
- A book you've since read on Hardcover with a different edition is picked up again automatically.
- The list is kept across restarts.
- Scans use Hardcover's API, which allows 5,000 requests a day. A first scan of a big library uses a good share of
  that. If the allowance runs out, the scan pauses and says when it resets; scan again then and it carries on.

### Ebooks added later
With **When you add an ebook to an audiobook you haven't read yet, switch its Hardcover edition to the ebook** on
(the default), Heliograph checks every 6 hours for audiobooks you've added an ebook to, and moves them to the ebook
edition. That's the only change it makes in BookOrbit without asking.

### Mark as owned (0.6.4+)
Your BookOrbit books are copies you own. **Mark as owned** (under the main BookOrbit card) takes each BookOrbit book
that's in your Hardcover library and:
- adds it to your Hardcover **Owned** list;
- marks it as owned on Goodreads (*I own a copy of this edition*), StoryGraph and Pagebound. Fable has no way to mark
  a book as owned.

Nothing else about the book changes. Books already marked are remembered and skipped. A BookOrbit book that isn't in
your Hardcover library is skipped too. To add those, see [Books that aren't on Hardcover
yet](#books-that-arent-on-hardcover-yet-0140).

To keep up with books you add later, turn on **Your BookOrbit books are copies you own…** in Settings → BookOrbit
(off by default). It checks every 6 hours.

### Books that aren't on Hardcover yet (0.14.0+)
**Settings → BookOrbit → Books not on Hardcover yet** can put BookOrbit books that aren't in your Hardcover library on
your **Want to Read** there. It's off by default. Press **See which books** first: it lists what would go on and what
would be left out, and changes nothing.

Once it's on:
- Two books go on at each sync, so a big library takes a day or so. From Hardcover they go on to your services, like
  any other book on your Want to Read (if **Sync Want to Read** is on).
- Books you add to BookOrbit later go on too. BookOrbit is checked every hour.
- Each book goes on once. Take one off on Hardcover and it stays off.
- If a service already has the book as started or read, it's left as it is there.
- While a service is being left alone for a while (Goodreads, after its bot check), no more books go on. It carries on
  by itself.
- To stop, untick it and save. Books already put on stay on.

Books you've started, finished or rated in BookOrbit don't go on. They're listed on their own, and there's nothing to fix.

Others are left out until you check their match. They're listed in one place, the
[BookOrbit tool](#tools--bookorbit): Settings shows how many, and **Fix in Tools** opens them there. A book the tool already has a problem for is listed once, under that problem, with
a note that it's also left off Want to Read. There, **Find on Hardcover…** matches one to the right book, and **Set aside** stops
listing it. A book you match goes on at one of the next syncs.
- **Not matched to Hardcover**, or matched to a page Hardcover no longer has. The [BookOrbit tool](#tools--bookorbit)
  finds the right one. If Hardcover doesn't have the book at all, paste its Goodreads link under **Find on
  Hardcover…** and press **Link**: Hardcover adds it from Goodreads and it's linked. This needs one more
  permission, so sign in to Hardcover again first (**Settings → Hardcover**).
- **Matched to a different title.** The title or author on Hardcover doesn't fit, and the ISBN isn't one of that
  book's. Press **Same book** if it's right (some books have another title there), or fix the match with the BookOrbit
  tool.

### Your shelves as Hardcover lists (0.13.0+)
In **Settings → BookOrbit → Your shelves**, tick the BookOrbit shelves and smart shelves to send, or **All my
shelves** to send every one, including ones you make later. Each shelf becomes a Hardcover list of the same name:
- If you already have a Hardcover list with that name, it's used. If not, one is made, visible only to you (you can
  share it on Hardcover).
- Books that come onto the shelf go on the list, and books that leave it come off, but only books Heliograph put
  there. A book you add to or take off the list on Hardcover yourself is left as you set it.
- A book BookOrbit hasn't linked to Hardcover is left out. The [BookOrbit tool](#tools--bookorbit) links them.
- **Smart shelves** work the same way. BookOrbit works out which books match the shelf's rules, and a book that stops
  matching comes off the list.
- Each sync looks at your shelves in BookOrbit, and a shelf that changed is sent then. Hardcover is only contacted
  when something changed, plus a full check every hour, which catches a smart shelf that swapped one book for another.
- A big shelf goes a few hundred books at a time, so it doesn't use up Hardcover's daily allowance in one go. The rest
  follow at the next syncs.
- It changes nothing on BookOrbit.

From Hardcover, the lists go on to your services like any other list: tick them, or **All my lists**, under
**Settings → Sync** (see [`lists`](Settings-Reference#sync-behaviour-common)).

### Cover shapes (0.10.0+)
Covers of mixed shapes show as tiles of mixed heights on an e-reader and in BookOrbit's grids. **Cover shapes** (its own
card on the BookOrbit tab) makes every audiobook cover square and gives every ebook cover one shape.

- The ebook shape is the one most of your ebook covers already have. To pick one yourself, type it as width:height,
  for example `2:3`.
- A cover that's close to the target (within 6%) is stretched to it, which you won't notice. One further off keeps
  its artwork whole and gets blurred bars made from the cover itself. Covers are never enlarged or shrunk.
- **Check covers** lists what would change. **Nothing changes until you press Reshape them.**
- Each original is saved in Heliograph's data folder first.
- If your BookOrbit library writes covers to files, BookOrbit puts each new cover into that book's files too.

The same thing runs without Heliograph (it needs `requests` and `pillow`):

```
python heliograph/covershape.py --url http://localhost:3000 --key bok_...            # list what would change
python heliograph/covershape.py --url http://localhost:3000 --key bok_... --apply    # change it
```

`--ratio 2:3` sets the ebook shape, `--only ebook` or `--only audio` limits it to one kind, and `--backup` chooses
where the originals go (default `./cover-backup`).

## Ratings and reviews from Hardcover
**Copy your Hardcover star ratings and reviews into BookOrbit** is on by default. Hardcover is the source: whenever a
book changes on Hardcover, its rating and review are copied to the BookOrbit book linked to it. The first run goes
through your whole library.

- **Reviews** go into BookOrbit's **Personal Review**.
  - A different note you wrote there yourself is kept, unless **…even replacing a different review you wrote on a
    service yourself** is on.
  - Deleting a review on Hardcover doesn't delete the note.
- **Ratings:** half stars are copied to BookOrbit 3.12.0 or newer **(0.9.0+)**; older BookOrbit takes whole stars
  only. A quarter star, or a half star on an older BookOrbit, leaves BookOrbit's rating blank rather than rounding
  it. A rounded value would travel back to Hardcover through BookOrbit's own sync and replace yours.

### Turn off BookOrbit's "sync on rating change"
In BookOrbit, changing a rating makes BookOrbit sync that book to Hardcover. That sync sends BookOrbit's status,
start and finish dates and edition too, so any difference would overwrite what Hardcover has.

While that setting is on, Heliograph only copies a rating when BookOrbit's status, dates and edition already match
Hardcover's. It logs the others once and retries them every hour.

**Recommended:** turn off **sync on rating change** in BookOrbit's Hardcover settings. With Hardcover as the source of
ratings it has nothing left to do, and then every rating is copied. Keep BookOrbit's status and progress sync on:
that's how your reading reaches Hardcover.

## Letting BookOrbit lead (0.9.0+)
With BookOrbit 3.12.0 or newer you can rate and review in BookOrbit instead of on Hardcover. BookOrbit's own
Hardcover sync sends your ratings, half stars included, but not reviews; Heliograph carries the reviews.

1. In BookOrbit's Hardcover settings, turn **sync on rating change** on, so a new rating reaches Hardcover right away.
2. In Heliograph's Settings → BookOrbit, turn **Copy your Hardcover star ratings and reviews into BookOrbit** off.
3. Turn **Copy your BookOrbit Personal Reviews to Hardcover** on.

How the review copy works:
- It runs every hour. BookOrbit's book list doesn't include reviews, so each book linked to Hardcover is read.
- A Personal Review you wrote or changed is copied to the Hardcover book linked to it. From Hardcover it goes to your
  other services like any Hardcover review.
- A different Hardcover review that Heliograph didn't write is kept, unless **…even replacing a different review you
  wrote on a service yourself** is on.
- Clearing a Personal Review doesn't delete the Hardcover review.
- While it's on, Hardcover reviews are never copied back into BookOrbit, even if the setting in step 2 is on.

### CAWPILE scores in your reviews (0.13.0+)
BookOrbit 3.13.0 and newer can rate a book with CAWPILE: seven scores from 1 to 10 that set the stars. The stars reach
Hardcover like any BookOrbit rating. To share the scores as well, turn on **Add your CAWPILE scores to those reviews**,
which shows under step 3. It's off by default, because anyone who can see the review sees the scores.

- The scores are the review's last line: *CAWPILE 8.4/10: Characters 9, Atmosphere 8, …*
- A book you scored but didn't review gets just that line, unless you have a review of it on Hardcover: that's left as
  it is.
- Change the scores in BookOrbit and the line follows within the hour.
- Turning the option off, or removing a book's scores, takes the line off reviews you wrote in BookOrbit. Where the line
  is the whole review it stays; delete it on Hardcover.

What doesn't flow:
- Removing a rating in BookOrbit doesn't remove it on Hardcover: BookOrbit only sends ratings, not removals. Remove it
  on Hardcover too.
- A rating or review you make on Hardcover itself no longer reaches BookOrbit.

## Things to know
- **Don't run two StoryGraph syncs.** BookOrbit can sync to StoryGraph itself. If Heliograph handles StoryGraph,
  keep that off in BookOrbit.
- **BookOrbit dates.** If you moved an existing library into BookOrbit, some books may carry the move's date as their
  read date. BookOrbit's sync sends its dates to Hardcover, so fix those in BookOrbit. Heliograph's log lists them:
  look for ratings *not copied* because of a date difference.

### Progress stuck on Hardcover

*0.9.0+.* Sometimes BookOrbit keeps saying it sent your progress to Hardcover, but Hardcover doesn't change. This is
BookOrbit bug [#2362](https://github.com/bookorbit/bookorbit/issues/2362).

**Why it happens.** BookOrbit remembers which Hardcover read (the record holding your progress) belongs to each book.
If that read is deleted, BookOrbit keeps writing to it anyway. Reads get deleted when Hardcover removes a duplicate
read that BookOrbit made, or when you delete one yourself. Hardcover accepts the write without an error and changes
nothing, so BookOrbit logs every sync as successful.

**How Heliograph spots it.** Once an hour, Heliograph checks the books you're reading in BookOrbit. A book is flagged
when all of these are true:

- BookOrbit's last sync came after your latest reading position;
- Hardcover is still 2 or more percentage points behind BookOrbit.

Flagged books get a warning on Home and a line in the log. Audiobooks (a book whose main file is audio) aren't
checked, because BookOrbit doesn't show their listening position.

**Fixing it.** BookOrbit has no button or API for this; the fix is in BookOrbit's database. Point the book at the read
that still exists, then sync it. If you run BookOrbit with Docker and its database container is `bookorbit-db`:

1. Find the book's live read on Hardcover: your read of the book, with the right start date.
2. Run this, with the book's BookOrbit id and that read's id:

   ```sql
   update reading_attempts set external_id = '<read id>'
     where book_id = <book id> and external_provider = 'hardcover' and deleted_at is null and ended_on is null;
   update hardcover_book_state set hardcover_read_id = <read id> where book_id = <book id>;
   ```

3. In BookOrbit, sync the book to Hardcover again.

Back up the two tables first: `pg_dump -t hardcover_book_state -t reading_attempts --data-only`.

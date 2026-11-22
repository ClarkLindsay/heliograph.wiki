Before Heliograph can update a book on a service, it needs to know which book on that service is *yours*. It finds
the match once, remembers the link, and uses it from then on.

## How automatic matching works
1. **ISBN first.** If the Hardcover edition has an ISBN, Heliograph looks it up on the service. Pagebound has no ISBN
   lookup, so it goes straight to step 2.
2. **Then title and author.** It searches the service and scores each result with the same similarity rules ShelfSync
   uses:
   - the **title** must be very close, ignoring case, punctuation and a leading "The", "A" or "An";
   - the **author** must agree. **(0.2.0+)** A service that lists only the main author of a co-written book still
     matches;
   - **(0.2.0+)** if Hardcover's title has a subtitle the service leaves off, such as
     *"The Hobbit, or There and Back Again"* vs *"The Hobbit"*, it still matches, but only when the author agrees too;
   - a bare title never matches one volume of a series: *"Vampire"* won't match *"Vampire: … Vol. 1"*;
   - with no author on either side, the title has to be a near-exact match.
3. **No confident match? It leaves the book alone.** Heliograph doesn't guess, because a wrong link would push your
   status to someone else's book. The book is flagged **⚑ no match**, and matching is retried every 6 hours.

## Fixing a book with no match
1. Open **Books** and set the filter to **Flagged: no match**, or open the **Unmatched** list on the Import tab.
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
| Fable | Use the search; Fable book links can't be pasted |

## Other options per book
- **Unlink** forgets the link. The next sync matches the book again.
- **Skip** never syncs this book to this service. That's useful for editions you track differently there.
- **Push to all services** (top of the book) sends the current status, progress and rating everywhere at once.

## Service-specific behaviour
- **StoryGraph** follows to the edition you already have a status on, and refuses audiobook editions.
- **Progress** is mapped to the linked edition's page count. Page 100 of a 400-page Hardcover edition becomes page 125
  on a 500-page edition.
- Audiobook-only progress (time listened) isn't synced, only pages.

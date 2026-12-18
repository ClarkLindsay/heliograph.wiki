StoryGraph has no public API. Heliograph replays two **session cookies** from your browser and uses the website's own
forms, so it can break when StoryGraph changes its site.

## What syncs
| Hardcover | StoryGraph |
|---|---|
| Want to Read / Currently Reading / Read | to-read / currently-reading / read |
| Paused / DNF (off by default) | paused / did-not-finish |
| Progress | pages or % |
| Rating | quarter stars, through the review form (your other review fields are left as they are). A rating taken off on Hardcover is cleared here **(0.10.0+)** |
| Lists you pick | tags. A book's other tags stay **(0.12.0+)** |
| Public notes and quotes (off by default) | your journal, for a book you're reading there **(0.12.0+)** |
| Start and finish dates | Hardcover's dates for the read **(0.10.0+)** |

## Read dates (0.10.0+)
When a book is marked Read, StoryGraph dates the read with that day. Heliograph then opens the read's own **edit read
dates** form and sets Hardcover's start and finish dates.

- Heliograph only edits a read that's already there. It never adds one.
- If you've read the book more than once, only the read Heliograph dated before is changed. A read it can't place is left
  alone, and the book's history says so **(0.12.0+)**.
- A book with no finish date on Hardcover keeps whatever StoryGraph has.
- Dates you change on Hardcover after the book was marked Read are sent too, within about an hour.
- A book you're reading gets the start date of your read in progress on Hardcover, instead of the day it reached StoryGraph.
- If StoryGraph won't take the dates, the book is still marked Read and the log has a warning.
- To fill in books that are already on StoryGraph, see
  [What can be compared before writing](First-Sync#what-can-be-compared-before-writing).

## Credentials
1. Log in at [thestorygraph.com](https://app.thestorygraph.com).
2. Open Developer Tools → **Application** (Chrome/Edge) or **Storage** (Firefox) → **Cookies**.
3. Copy these two values into Settings:
   - `_storygraph_session` → **_storygraph_session**
   - `remember_user_token` → **remember_user_token**

These are session tokens, not your password. When StoryGraph signs you out (you'll see auth errors), copy fresh ones.

## Editions
- If you already have a status on an edition of the book, Heliograph follows to **that** edition.
- Audiobook editions are linked only for books that are audiobooks in Hardcover (0.3.0+). Their progress is sent as a
  percentage (0.4.2+).

## Linking by hand
Paste the book's URL (`https://app.thestorygraph.com/books/<uuid>`) into **Find edition…**.

## Books StoryGraph doesn't have (0.14.0+)
When StoryGraph has no match, its row on the book has an **Add to StoryGraph** button. Heliograph fills in
StoryGraph's own **Add a book** form from your Hardcover edition and sends it, as the form's **Add book** button does:
title, authors, ISBN, format, pages (or an audiobook's length), publication date and year, language, publisher and
cover. The new book is linked straight away. If StoryGraph already has the book under its ISBN, that one is linked and
nothing is added.

- Authors and the publisher are StoryGraph's existing entries with the same name. An author it doesn't have yet is
  added, as the form's **Add author** does. A publisher it doesn't have is left blank.
- If Hardcover lists no author for the book, the button asks which name to use, filled in with the book's other
  credits on Hardcover.
- Check the edition on Hardcover is right before you add it: what it says is what StoryGraph gets.

## Environment variables
`HELIOGRAPH__storygraph__enabled`, `__session_cookie`, `__remember_user_token`, `__home_url`.

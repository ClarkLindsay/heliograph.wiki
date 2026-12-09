StoryGraph has no public API. Heliograph replays two **session cookies** from your browser and uses the website's own
forms, so it can break when StoryGraph changes its site.

## What syncs
| Hardcover | StoryGraph |
|---|---|
| Want to Read / Currently Reading / Read | to-read / currently-reading / read |
| Paused / DNF (off by default) | paused / did-not-finish |
| Progress | pages or % |
| Rating | quarter stars, through the review form (your other review fields are left as they are). A rating taken off on Hardcover is cleared here **(after 0.9.0)** |
| Start and finish dates | Hardcover's dates for the read **(after 0.9.0)** |

## Read dates (after 0.9.0)
When a book is marked Read, StoryGraph dates the read with that day. Heliograph then opens the read's own **edit read
dates** form and sets Hardcover's start and finish dates.

- Heliograph only edits a read that's already there. It never adds one.
- If you've read the book more than once, the read finished on Hardcover's finish date is the one changed; if none
  matches, the newest.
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

## Environment variables
`HELIOGRAPH__storygraph__enabled`, `__session_cookie`, `__remember_user_token`, `__home_url`.

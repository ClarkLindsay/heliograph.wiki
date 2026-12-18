Fable is synced through its **official API**, signed in with your email and password. Heliograph keeps the password so
it can sign in again when the session expires.

## What syncs
| Hardcover | Fable |
|---|---|
| Want to Read / Currently Reading / Read | Want to Read / Currently Reading / Finished |
| DNF (off by default) | Did Not Finish (Fable has no Paused list) |
| Progress | pages or % |
| Rating | as-is. A rating taken off on Hardcover can't be removed on Fable from here: the log asks you to **(0.10.0+)** |
| Start and finish dates | Hardcover's dates for the read **(0.10.0+)** |
| Your other lists, if you send them **(0.13.0+)** | your own Fable list of the same name, made the first time. Like Fable's other lists, it's public. See [`lists`](Settings-Reference#sync-behaviour-common) |

## Read dates (0.10.0+)
A book marked Read is sent with Hardcover's start and finish dates, the way Fable's own **Edit read dates** sends
them. Up to 0.9.0, Fable only had the day the book reached its Finished list and no start date, so its year chart
could put a book in the wrong month or leave it out.

- Fable's year chart counts a book's finish date even after the book is back on Currently Reading. When a book
  returns to Reading and Hardcover has no finished read of it, Heliograph clears that date on Fable.
- To fill in books that are already on Fable, see
  [What can be compared before writing](First-Sync#what-can-be-compared-before-writing).
- Dates you change on Hardcover after the book was marked Read are sent too, within about an hour.
- A book you're reading gets the start date of your read in progress on Hardcover, instead of the day it reached Fable.
- If Fable won't take the dates, the book is still moved to Finished and the log has a warning.

## Credentials
Enter your Fable **email** and **password** in Settings.

**Signed up with Google or Apple?** Set a password on your Fable account first. Heliograph can only sign in with an
email and password.

Changing the email or password in Settings clears the stored login tokens, which forces a fresh sign-in.

## Linking by hand
Use **Find edition…** and search, or paste the book's fable.co link (0.7.0+). Links end in the book's ISBN, or for
books without one in a Fable code (like `…-by-brandon-sanderson-wPSzpunzYm`); both work.
Fable's search is missing some books its site has, so they never match on their own; pasting their link works
anyway **(0.8.1+)**: Heliograph reads the book's id from its fable.co page.

## Books Fable doesn't have (0.14.0+)
When Fable has no match, its row on the book has an **Add to Fable** button. Fable makes the book from your
Hardcover edition's ISBN, title, author and cover, as its browser extension does, and puts it on the list for its
status; it's linked within seconds. If your edition has no ISBN, the button says so and links Fable's book request
form instead. Fable also needs an author: if Hardcover lists none (some books only credit a publisher, as a
"Brand"), the button asks for the name to use, filled in with the book's other credits on Hardcover. Adding the
author on Hardcover is better when you can find it.

Heliograph also uses Fable's lookup by ISBN when matching, so it finds books Fable's search misses.

## Opening a book on Fable (0.7.0+)
**open ↗** on the book view and in *Find edition…* opens the book's Fable page. Fable's page address can't be worked
out from its id, so Heliograph looks it up the first time you click and remembers it. On a phone, the link opens the
book in the Fable app (without the app, it goes to the App Store).

If **open ↗** says Fable doesn't have the book any more, Fable has replaced that entry with a new one (it moves your
shelf to the new entry). Use **Find edition…** to link the book again.

## Environment variables
`HELIOGRAPH__fable__enabled`, `__email`, `__password` (or `__password_FILE`), `__home_url`.

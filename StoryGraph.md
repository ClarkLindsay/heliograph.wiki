StoryGraph has no public API. Heliograph replays two **session cookies** from your browser and uses the website's own
forms, so it can break when StoryGraph changes its site.

## What syncs
| Hardcover | StoryGraph |
|---|---|
| Want to Read / Currently Reading / Read | to-read / currently-reading / read |
| Paused / DNF (off by default) | paused / did-not-finish |
| Progress | pages or % |
| Rating | quarter stars, through the review form (your other review fields are left as they are) |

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

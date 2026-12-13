LibraryThing has no reading status or progress. A "status" there is **which collection a copy is in**, plus its
reading dates. It uses an unofficial app sign-in endpoint and website pages.

## What syncs
| Hardcover | LibraryThing |
|---|---|
| Want to Read | "To read" collection |
| Currently Reading | "Currently reading" collection + start date |
| Read | your read collection + finish date (Hardcover's) |
| Rating | half stars (rounded down) |
| Progress, Paused, DNF | not sent |
| Your other lists, if you send them **(0.13.0+)** | the collection of the same name, such as *Wishlist* or one you made. Heliograph doesn't make collections: make it on LibraryThing first, and the log tells you if one is missing. See [`lists`](Settings-Reference#sync-behaviour-common) |

Books not yet in your library are added.

## Which collection counts as "read"
**Read collection id** defaults to `0` ("Your library"). Set it to `5` for "Read but unowned", or to the ID of
another collection you use.

## Credentials: two options
1. **Username and password.** Sessions are renewed automatically.
   Note that LibraryThing's sign-in sends **the password in the URL** (over HTTPS), and URLs like that may be
   recorded in server logs.
2. **Session cookies** (avoids sending your password). From your browser's cookies for librarything.com, paste
   `cookie_userid`, `cookie_usernum` and `cookie_userchecksum` into **Session cookies (alternative)**.

## Cloudflare checks
Cloudflare sometimes shows a browser check that Heliograph can't complete. Syncing fails with a Cloudflare error until
it clears. Wait and retry, or set **User-Agent override**.

## Linking by hand
Paste `https://www.librarything.com/work/12345`, or just `12345`, into **Find edition…**.

## Environment variables
`HELIOGRAPH__librarything__enabled`, `__username`, `__password`, `__session_cookie`, `__read_collection_id`,
`__user_agent`, `__home_url`.

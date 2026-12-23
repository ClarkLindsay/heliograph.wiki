Goodreads has no public API. Heliograph replays your logged-in **browser session cookie** and uses the same website
pages you would, so this integration is the most fragile one. It can break whenever Goodreads changes its site.

## What syncs
| Hardcover | Goodreads |
|---|---|
| Want to Read / Currently Reading / Read | to-read / currently-reading / read shelves |
| Paused / DNF (off by default) | paused / did-not-finish shelves (written, not reliably read back) |
| Progress | page or % status update (always pushed forward; Goodreads' current page can't be read back) |
| Rating | quarter stars. A rating taken off on Hardcover is cleared here **(0.10.0+)** |
| Finish date | the "date read" in the review editor |

## Credentials: two options
### Option 1: the cookie refresher (recommended)
A Goodreads cookie you paste stops working sooner or later, and then you have to paste a new one. The companion project
[goodreads-cookie-refresher](https://github.com/Lyfts/goodreads-cookie-refresher) does that for you: it keeps a real
browser signed in to Goodreads in its own container, and Heliograph gets a fresh cookie from it whenever it needs one.
You set it up once, with Docker, and sign in to Goodreads again only if Goodreads signs that browser out.

It doesn't clear every bot check. Goodreads sometimes wants a person to open a page first: see
[When Goodreads wants a browser check](#when-goodreads-wants-a-browser-check-0130).

**1. Start the refresher.** On the computer that runs Heliograph:

```sh
git clone https://github.com/Lyfts/goodreads-cookie-refresher
cd goodreads-cookie-refresher
cp .env.example .env
```

Open `.env` and set `VNC_PASSWORD` to a password of your own: anyone who has it can use the signed-in browser. Then:

```sh
docker compose pull && docker compose up -d
```

**2. Sign in to Goodreads in its browser.** Open `http://<that computer's address>:7900`, enter the `VNC_PASSWORD`, and
sign in to Goodreads in the Chrome window you see. You can close the tab afterwards; the browser keeps running.

**3. Tell Heliograph where it is.** In **Settings → Goodreads**:
   - **Cookie Auto-Refresh URL**: `http://host.docker.internal:5080`. If the refresher runs on another computer, use
     `http://<that computer's address>:5080`. Leave off `/cookie` and `/refresh`: Heliograph adds them.
   - **Cookie Auto-Refresh Token**: only if you set `REFRESHER_AUTH_TOKEN` in the refresher's `.env`; the same value.

**4. Save, then press Test login** next to Goodreads.

If it doesn't work:
- **Port already in use:** change `VNC_PORT` or `REFRESHER_PORT` in `.env`, run `docker compose up -d` again, and use the
  new port in the address.
- **HTTP 503:** the browser isn't signed in. Repeat step 2.
- **Its log often says *navigation failed … recreating session*:** the browser may be short of memory. If you've
  set a memory limit for the refresher's `selenium` container, give it at least `2G` and run `docker compose up -d`.

Keep both ports on your home network. Don't open them to the internet.

Heliograph calls `GET /cookie` when it has no cookie. When it hits a signed-out page, it calls `POST /refresh` (up
to 3 tries, 10 s apart, 75 s timeout each), saves the new cookie and retries the request. For a WAF challenge the
refresher is only the last resort (see below).

### Several people on one refresher (0.4.0+)
The refresher can keep several Goodreads logins. Set `ACCOUNTS=default,sam,alex` in its `.env` and restart it, then log
each account in to Goodreads in its own Chrome window on the refresher's noVNC page. The window titles show
`[ShelfSync: <name>]`; switch between them with Alt+Tab.

- **Your own refresher:** set **Cookie refresher account** (Settings → Goodreads) to your name from `ACCOUNTS`. Leave it
  blank for `default`. Heliograph then uses `/accounts/<name>/cookie` and `/accounts/<name>/refresh`.
- **Sharing the admin's refresher:**
  - Heliograph users who don't run a refresher of their own get cookies from the admin's.
  - The admin assigns each of them their account name in **Users → Refresher account**. Each user gets a different one,
    never the admin's.
  - Users can't choose it themselves: the refresher gives any account to anyone with its token, so a free choice would
    let one person read another's Goodreads session. The admin's token is never shown to other users.
- **Test login** next to Goodreads (on Home or in Settings → Services) shows whether that refresher account is logged in, and which noVNC window
  to use if it isn't.

### Option 2: paste your cookie
Fine for trying Heliograph out, or if you can't run another container.

1. Log in at goodreads.com in your browser.
2. Open Developer Tools → **Network**, reload the page, and click a `www.goodreads.com` request.
3. Under *Request Headers*, copy the whole **Cookie** value into **Goodreads cookie (fallback)**.

You'll have to do this again whenever the cookie expires.

## Avoiding WAF challenges
A WAF challenge is Goodreads (Amazon's AWS WAF) asking "are you a bot?", as an HTTP 202 with no page. It
usually challenges **single requests** once traffic has run steadily for a minute or so, and the next request a few
seconds later goes through **with the same cookie**. It isn't a block on your cookie or your address. Asking the
cookie refresher doesn't help with it: the refresher hands back the same bot-check token.

**(0.8.0+)** So Heliograph:

- **Uses addresses the bot check leaves alone.** Book pages load from `/book/show/<id>.xml`, which serves the same
  page but is rarely challenged. A book's first search and ISBN lookups go to Goodreads' autocomplete (what its search
  box asks as you type), for the same reason. An ISBN hit there counts only if the book page shows that ISBN. Later searches for a book, and
  **Find edition…**, still use the search page, which lists more results. If Goodreads ever stops serving the `.xml`
  page, Heliograph goes back to the plain one by itself.
- **Waits and retries.** A challenged request is sent again after 10 s, 30 s, then 60 s, with its search terms or
  form data intact.
- **Slows down for a while.** Each challenge doubles the gap between Goodreads requests (up to 20 s); it eases back
  as requests get through.
- **Backs off as a last resort.** Only if the request is still challenged after all that does it ask the refresher,
  and then leave Goodreads alone for **Pause after a WAF challenge** minutes (default **15**). Other services keep
  syncing in the meantime.

### When Goodreads wants a browser check (0.13.0+)
If the same page is still blocked after a pause, the next pauses are longer: 15 minutes, then 1 hour, then 4. Waiting
can't always clear it, because the check needs a real browser. Your login is fine. To clear it:
1. Open the cookie refresher's browser window (its noVNC page, usually port 7900).
2. Click **My Books** and wait for your shelves to load.
3. Within a few minutes, press **Settings → Goodreads → Test login** in Heliograph. Goodreads only accepts the check for
   that long. It tries at once, without waiting for the pause to end.

Once that works, Heliograph rarely needs My Books again until you're signed out. While only My Books is blocked,
everything that doesn't need it keeps syncing. The same goes for Goodreads' search page **(0.14.0+)**: most books are
found without it, and one that needs it waits until the page opens again.

If you paste your cookie instead, open **My Books** in your own browser and copy the cookie again. Heliograph also ends
a pause by itself when it sees a new cookie.

### Pacing
It also keeps a steady minimum gap between requests, **Seconds between Goodreads requests** (default **3**), and
opens as few pages as it can. Every change needs a form token from My Books, the page Goodreads blocks most.
Heliograph keeps that token for as long as your Goodreads session lasts **(0.13.0+)**, so it opens My Books when you've
signed in again, when you press **Test login**, and to read your whole library (an import, or a check of your dates), not
before each update. Before 0.13.0 it kept the token for 15 minutes.

Habits that help too:
- Import Goodreads **on its own**, and only when you need to.
- Normal syncing is light: only books that changed are touched, every few minutes.
- Leave **User-Agent override** blank unless you know you need it.

> Automated access may go against Goodreads' terms of use, and there is always some risk to the account. You're
> responsible for how you use it.

## While Goodreads is busy
**(0.2.0+)** Each service has its own lock, so a Goodreads challenge (which can take minutes while the refresher works)
doesn't freeze the rest of the app. A Goodreads action you start meanwhile says that Goodreads is busy and why. Edition
searches, links and pushes on the other services work normally.

## Linking by hand
Paste `https://www.goodreads.com/book/show/12345-title`, or just `12345`, into **Find edition…**. See
[Linking and matching](Linking-and-Matching).

## Environment variables
`HELIOGRAPH__goodreads__enabled`, `__cookie`, `__cookie_refresh_url`, `__cookie_refresh_token`, `__cookie_refresh_account`, `__user_agent`,
`__request_delay_seconds`, `__waf_cooldown_minutes`, `__home_url`. See the [Settings reference](Settings-Reference).

Start with the log. It usually says what's wrong:
```sh
docker compose logs -f heliograph
```
Turn on **Verbose logging** in **Tools → Log** to see every book checked on every cycle. To test all your logins at once:
```sh
docker compose run --rm heliograph python -m heliograph --check
```

## Starting up
| Symptom | Fix |
|---|---|
| `port is already allocated` / `Only one usage of each socket address` | Another program uses port 8080. Set `HELIOGRAPH_PORT=8090` (or another free port) in `.env` and run `docker compose up -d`. |
| `Is a directory: '/run/secrets/heliograph_key'` | Docker made a **folder** because the key file didn't exist. Delete the `secrets/heliograph.key` folder, [create the key file](Security#encrypting-stored-credentials), then run `docker compose up -d`. |
| *"Can't decrypt"* / *"no key is available"* | The key is missing or different from the one used to encrypt. Restore `secrets/heliograph.key`, or enter the secrets again. If you just moved or renamed the folder, run `docker compose up -d` from the new folder. |
| Container shows **unhealthy** | The health check passes only when a sync cycle completed recently. Check the log for the reason, often the Hardcover token or the key above. |
| Service icons disappeared after moving the folder | The container still points at the old folder. Run `docker compose up -d` from the new one. |

## Hardcover
| Symptom | Fix |
|---|---|
| *"Hardcover's daily limit of 5000 requests is used up; it resets in …"* **(0.6.0+)** | Hardcover allows 5,000 API requests a day per account (and about 60 a minute). Big jobs such as a first BookOrbit scan or **Refresh library** on a large library use a lot of them. Syncing and scans pause and carry on after the reset. Nothing is lost. |
| *"Hardcover rate limit; try again later"* | The per-minute limit, after a few retries. It clears on its own; the change is retried next cycle. |

## Web UI
| Symptom | Fix |
|---|---|
| Can't create the first account (*"Enter the setup code…"*) | Copy the setup code from `docker logs heliograph` (the line with "Setup code"). It changes at every restart, so use the newest one. Your pre-0.4 web password works too. |
| Someone needs an account | As admin: **Users → Create invite code**, and give them the code (it works once, for 7 days). |
| Forgot a password | `docker compose exec -it heliograph python -m heliograph --reset-password NAME`, then `docker compose restart`. |
| Goodreads refresher: *"several accounts"* (HTTP 400) or *"unknown account"* (404) | Set **Cookie refresher account** to a name from the refresher's `ACCOUNTS`, or have the admin assign you one under **Users**. |
| Can't reach it from another device | It only listens on `127.0.0.1` by default. See [Using the web UI from other devices](Security#using-the-web-ui-from-other-devices). |
| *"<Service> is busy with …"* **(0.2.0+)** | That service is in use by an import or a sync, or waiting on the Goodreads cookie refresher. Wait a moment. Other services aren't affected. |
| Pages are slow to appear on a computer | Turn on the browser's **Use graphics acceleration when available** (in Chrome-based browsers: Settings → System) and relaunch it. Without it, the desktop layout is drawn in software. Requests slower than half a second are logged (`docker logs heliograph`, *"Slow request"*), which shows whether the server is the slow part. |
| Old favicon still showing | Browsers cache favicons. Hard-refresh with Ctrl+F5. |

## Services
| Symptom | Fix |
|---|---|
| Goodreads: *WAF challenge* / *signed out* | Refresh the cookie, or set up the [cookie refresher](Goodreads#option-1-the-cookie-refresher-recommended). |
| Goodreads: *bot check (WAF challenge) … retrying* **(0.8.0+)** | Normal now and then: Heliograph waits, retries the same request and slows down by itself. If the lines keep coming, raise **Seconds between Goodreads requests**. See [Avoiding WAF challenges](Goodreads#avoiding-waf-challenges). |
| Goodreads: *pausing after a WAF challenge* **(0.2.0+)** | Rare from 0.8.0: it means three spaced-out retries and the refresher all failed. Heliograph backs off for the cool-down period, then tries again. If it keeps happening, [open My Books yourself](Goodreads#when-goodreads-wants-a-browser-check-0130). |
| Goodreads refresher: HTTP 401 / 404 / 503 | 401: the token doesn't match `REFRESHER_AUTH_TOKEN`. 404: check the URL. 503: the refresher's browser isn't logged in (log in through its noVNC page). |
| StoryGraph: auth errors | Copy fresh `_storygraph_session` and `remember_user_token` cookies. |
| StoryGraph: an import re-sends every Read book, or *didn't confirm the edition switch* on a Read book | StoryGraph changed the status button on its book pages, and 0.9.0 and older no longer recognize **Read** there. Fixed in 0.10.0: update. |
| StoryGraph / Fable: *read dates for '…' not saved* **(0.10.0+)** | The book was marked Read, but the service didn't take its dates. Run an [import](First-Sync#what-can-be-compared-before-writing) for that service later to send them again. If it keeps happening on StoryGraph, its dates form has probably changed. |
| *…has no rating on Hardcover any more, but its rating on … couldn't be removed from here* **(0.10.0+)** | You took the rating off on Hardcover and the service kept its copy. Always the case on Fable; on Pagebound it means the review has text, which Heliograph won't delete. Remove the rating on that service yourself. The line appears once per book. |
| Fable / Pagebound: can't log in | Accounts made with Google or Apple sign-in need a password set on that service first. |
| LibraryThing: Cloudflare errors | Wait and retry, or set **User-Agent override**. |

## Books
| Symptom | Fix |
|---|---|
| A book marked Read takes 10 minutes to reach your services **(0.10.0+)** | That's the wait for slips (Settings → *Wait before sending a book marked Read*; `0` sends it at once). **Push to all services** sends it now. |
| A book shows ⚑ **no match** | Open it in Books, then **Find edition…** and **Use this**, then **Push current status now**. See [Linking and matching](Linking-and-Matching). |
| Search finds nothing, but works without the author | Fixed in **0.2.0** for Pagebound. On older versions, remove the author from the search box. |
| A change didn't reach a service | Look at the book's chip for that service. An error is shown there. Failed pushes are retried every cycle for up to 7 days. |
| Linked the wrong edition | Open the book, **Unlink**, then link the right one. To find all of them at once (wrong language or audiobook), use **Tools → Linked editions → Check editions** (on the Import tab before 0.6.1). |
| Audiobook or translation on a service | Set **Preferred edition language** and **Avoid audiobook editions** in Settings, then **Check editions** and **Fix them** (0.3.0+). |
| Hardcover itself has a translation you never read | **Hardcover → Hardcover editions → Find non-English editions**, then **Apply** (0.3.0+; on the Import tab before 0.5.0). |
| Hardcover is missing your start dates (after a Goodreads import) | **Hardcover → Reading dates from Goodreads → Scan Goodreads**, then **Apply** (0.5.0+). |
| *"N books are no longer in your Hardcover library at once"* | Removal held them back as a safety measure. Check the **Removed from Hardcover** card in Tools → Import, then **Remove from services** or **Just forget them**. |
| A book shows ↩ / Home says progress went backwards | Hardcover says you're further back than your services were sent, so it's held (0.6.4+). Open the book: **Yes, send it** if that's right, **No, keep my services' progress** if an app reset it. See [FAQ](FAQ#my-progress-went-backwards-on-a-service). |
| A book isn't marked owned on a service | It has to be on your Hardcover **Owned** list and linked on that service (0.6.4+). Fable can't mark books owned. Errors are in the log, and failed ones are retried every cycle. |
| *"already on your Pagebound shelves as …"* | You have the book there as another entry, so a second copy wasn't added (0.6.6+). Open the book and **Use this** to link your entry, or **Push current status now** to add it anyway. See [Pagebound](Pagebound#already-on-your-shelves-as-another-entry-066). |
| Finished books on Pagebound have no start date | Before 0.6.6 only the finish date was sent. On 0.6.6+, **Push current status now** on a book sends both. |
| Nothing is sent after setup | The first run is a **baseline** by default: it records your library and only sends *later* changes. See [Your first sync](First-Sync). |

Still stuck? [Open an issue](https://github.com/ClarkLindsay/heliograph/issues) with the relevant log lines. **Remove
any cookies, tokens or passwords first.**

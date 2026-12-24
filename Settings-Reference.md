Every setting can be changed on the web UI's **Settings** page. You can also set any of them in `docker-compose.yml` as
an environment variable named **`HELIOGRAPH__<section>__<key>`**. A value set that way:
- wins over the Settings page, which shows it as locked;
- is never written back to `config.json`;
- can be read from a file instead: add `_FILE` to the name, e.g. `HELIOGRAPH__fable__password_FILE: /run/secrets/fable_password`;
- can be an encrypted `enc:v1:...` token (see [Security](Security)).

Booleans are `"true"` / `"false"`. Put values in quotes in YAML.

## Sync behaviour (`common`)
| Key | Default | What it does |
|---|---|---|
| `poll_interval_minutes` | `5` | How often Hardcover is checked for changes (minimum 1). |
| `initial_sync` | `baseline` | What a service you turn on gets first: `baseline` records your library and sends nothing, `import_all` sends everything. At the bottom of **Settings → Services**, as **When you turn on a service**. See [Your first sync](First-Sync). |
| `sync_want_to_read` | `true` | Send Want to Read books. |
| `sync_paused_dnf` | `false` | Send Paused and Did Not Finish (only to services that support them). |
| `sync_ratings` | `true` | Send your rating when a book is marked Read, and when it changes later. |
| `ask_rating` **(0.14.0+)** | `true` | On Home, show stars for a book you finished in the last two weeks without a rating. Tapping them rates it on Hardcover. |
| `read_wait_minutes` **(0.10.0+)** | `10` | A book marked Read waits this long before it goes out, with its rating and dates. Put back to Reading in that time (a slip), it never reaches your services. `0` sends it at once. **Push to all services** and Import don't wait. |
| `sync_reviews` **(0.6.0+)** | `false` | Send your Hardcover review (and spoiler flag) to Goodreads, StoryGraph, Fable and Pagebound when you write or edit it. A review a service already has isn't sent again; deleting one on Hardcover deletes nothing elsewhere. The first cycle after you turn it on also sends the reviews you wrote earlier. |
| `sync_owned` **(0.6.4+)** | `true` | Books on your Hardcover **Owned** list are marked as owned on Goodreads, StoryGraph and Pagebound. Taking one off the list unmarks it only where Heliograph marked it. |
| `sync_favorites` **(0.6.5+)** | `true` | Books on your Hardcover **Favorites** list go to StoryGraph's favorites, your Fable **Favorites** list, and a **favorites** shelf on Goodreads and Pagebound. Taking one off the list takes it off only where Heliograph added it. |
| `lists` **(0.12.0+)** | *(empty)* | Your other Hardcover lists to send on: each becomes a shelf on Goodreads, a tag on StoryGraph, and **(0.13.0+)** a shelf on Pagebound, a list on Fable and a collection on LibraryThing (one you've made there). Tick them under **Settings → Sync**, or tick **All my lists** (`*`) to send every list, including ones you make later **(0.13.0+)**. Taking a book off the list takes it off only where Heliograph put it. A list named like a reading status, such as *Paused* or *Read*, isn't sent: its books already go to each service's shelf for that status **(0.13.0+)**. On Pagebound, a list called **TBR** or **To Be Read** moves its Want to Read books from *Interested* to Pagebound's own *TBR* shelf **(0.13.0+)**. |
| `sync_notes` **(0.12.0+)** | `false` | Send the notes and quotes you write on Hardcover to your StoryGraph journal: only public ones, and only those written after you turn it on. |
| `backup` **(0.12.0+)** | `true` | A daily [backup of your Hardcover library](Using-Heliograph#backup-0120). Turned on and off in **Tools → Backup** **(0.13.0+)**. |
| `overwrite_reviews` **(0.6.0+)** | `false` | Also replace a *different* review you wrote on a service yourself (and BookOrbit's Personal Review). Off: those are left alone and logged. |
| `progress_mode` | `pages` | Send progress as `pages` (mapped to the linked edition's page count) or `percent`. Audiobooks tracked by time listened are always sent as `percent` (0.4.2+). |
| `progress_step_pages` | `1` | In pages mode, only send progress after moving at least this many pages. |
| *(progress going back)* **(0.6.4+)** | — | Not a setting: progress that moves back by at least the step on a book you're still reading is held until you confirm it on the Books tab. See [FAQ](FAQ#my-progress-went-backwards-on-a-service). |
| `progress_step_percent` | `1` | In percent mode, only send progress after moving at least this many percent. |
| `min_update_interval_seconds` | `60` | Minimum time between progress updates for the same book. |
| `link_by_isbn` | `true` | Match books automatically by ISBN. |
| `link_by_title` | `true` | Match books automatically by title and author. |
| `preferred_language` **(0.3.0+)** | `English` | Only link editions in this language where the service says (StoryGraph, Goodreads, Fable). Blank = any. Also used by the Hardcover editions cleanup. |
| `avoid_audiobooks` **(0.3.0+)** | `true` | For books you *read* in Hardcover, never link an audiobook edition. Books you *listened* to get audiobook editions regardless. |
| `remove_from_services` **(0.3.0+)** | `off` | When you remove a book from your Hardcover library: `off` does nothing; `want` removes it from your services if it was on Want to Read; `all` removes it whatever its status, including ratings and reviews there. See [FAQ](FAQ#if-i-remove-a-book-from-hardcover-is-it-removed-from-my-other-services). |
| `verbose_logging` | `false` | Log every book checked on every cycle (very chatty). Turned on and off in **Tools → Log** **(0.13.0+)**. |

## Hardcover (`hardcover`)
| Key | Default | What it does |
|---|---|---|
| *(sign-in)* **(0.12.0+)** | — | **Sign in with Hardcover**: approve a code on Hardcover, and it renews itself. End it with **Sign out**, or under Authorized Apps on Hardcover. |
| `client_id` **(0.12.0+)** | *(empty)* | Only for forks: your own Hardcover developer app, instead of Heliograph's. |
| `token` | *(empty)* | Needed only if you don't sign in. API key from <https://hardcover.app/account/api>, without `Bearer `. The link in **Settings → Hardcover** opens that page with the needed permissions ticked **(0.12.0+)**. |
| `home_url` | *(empty)* | **Dashboard icon link.** Blank = automatic (0.4.1+): your profile on that service, else its homepage. |

## Goodreads (`goodreads`)
| Key | Default | What it does |
|---|---|---|
| `enabled` | `false` | Sync to Goodreads. |
| `cookie_refresh_url` | *(empty)* | Base URL of the [cookie refresher](Goodreads#option-1-the-cookie-refresher-recommended), e.g. `http://host.docker.internal:5080`. |
| `cookie_refresh_token` | *(empty)* | The refresher's `REFRESHER_AUTH_TOKEN`, if set. |
| `cookie_refresh_account` **(0.4.0+)** | *(empty)* | Your account name on a multi-account refresher (its `ACCOUNTS` list). Blank = `default`. |
| `cookie` | *(empty)* | Your browser's full Cookie header (fallback when no refresher is used). |
| `user_agent` | *(empty)* | Override the browser User-Agent sent to Goodreads. |
| `request_delay_seconds` **(0.2.0+)** | `3` | Minimum gap between Goodreads requests. Raise it to reduce WAF challenges. |
| `waf_cooldown_minutes` **(0.2.0+)** | `15` | After a challenge that waiting and retrying (and then the refresher) can't clear, leave Goodreads alone this long. While the same page stays blocked, the next pauses are 4 and then 16 times as long **(0.13.0+)**. `0` turns it off. |
| `favorites_shelf` **(0.6.5+)** | `favorites` | The shelf your Hardcover Favorites go on (Goodreads has no favorites of its own). Goodreads makes it the first time a book goes on it. |

## StoryGraph (`storygraph`)
| Key | Default | What it does |
|---|---|---|
| `enabled` | `false` | Sync to StoryGraph. |
| `session_cookie` | *(empty)* | The `_storygraph_session` cookie. |
| `remember_user_token` | *(empty)* | The `remember_user_token` cookie. |

## Fable (`fable`) and Pagebound (`pagebound`)
| Key | Default | What it does |
|---|---|---|
| `enabled` | `false` | Sync to that service. |
| `email` | *(empty)* | Account email. |
| `password` | *(empty)* | Account password (kept so Heliograph can sign in again). |

## LibraryThing (`librarything`)
| Key | Default | What it does |
|---|---|---|
| `enabled` | `false` | Sync to LibraryThing. |
| `username`, `password` | *(empty)* | Sign-in details. |
| `session_cookie` | *(empty)* | Alternative to a password: the three session cookies. |
| `read_collection_id` | `0` | Collection for Read books: `0` = "Your library", `5` = "Read but unowned". |
| `user_agent` | *(empty)* | Override the User-Agent (can help with Cloudflare checks). |

Every service section also has `home_url`, the **Dashboard icon link**. From 0.4.1, leaving it blank makes it
automatic: Heliograph looks up your own profile page from the session it already has, about once a week and right
after **Test**, and shows it in the box marked *automatic*. Saving the box unchanged keeps it automatic; typing your
own link overrides it. Your custom icons in `icons/` are not affected.

## BookOrbit (`bookorbit`, 0.6.0+)
See [BookOrbit](BookOrbit).

| Key | Default | What it does |
|---|---|---|
| `url` | *(empty)* | How Heliograph reaches BookOrbit, e.g. `http://host.docker.internal:3000`. |
| `api_key` | *(empty)* | A BookOrbit API key (BookOrbit → Settings → API keys). Stored encrypted. |
| `web_url` | *(empty)* | Where you open BookOrbit in your browser, for the **BookOrbit ↗** links. Blank = worked out from `url`. |
| `auto_ebook` | `true` | Every 6 hours, move audiobooks you haven't read yet, and have since added an ebook to, to the ebook edition. |
| `from_hardcover` | `true` | Copy your Hardcover star ratings (half stars on BookOrbit 3.12.0+, whole stars before) and reviews into BookOrbit. |
| `reviews_to_hardcover` **(0.9.0+)** | `false` | Every hour, copy BookOrbit Personal Reviews you wrote or changed to Hardcover, and from there to your services. While on, Hardcover reviews aren't copied into BookOrbit. See [BookOrbit](BookOrbit#letting-bookorbit-lead-090). |
| `cawpile_in_reviews` **(0.13.0+)** | `false` | With `reviews_to_hardcover` on, add your CAWPILE scores (BookOrbit 3.13.0+) as the last line of the review. See [BookOrbit](BookOrbit#cawpile-scores-in-your-reviews-0130). |
| `want_to_read` **(0.14.0+)** | `false` | Put BookOrbit books that aren't in your Hardcover library on your Want to Read there, two at each sync. See [Books that aren't on Hardcover yet](BookOrbit#books-that-arent-on-hardcover-yet-0140). |
| `mark_owned` **(0.6.4+)** | `false` | Every 6 hours, add BookOrbit books that are in your Hardcover library to your Hardcover Owned list, and mark them as owned on your services. |
| `libraries_off` **(0.15.0+)** | *(empty)* | The ids of the BookOrbit libraries Heliograph leaves alone, comma-separated. A library made after you last chose is left alone too, until ticked. Set in **Settings → BookOrbit → Your libraries**. See [Your libraries](BookOrbit#your-libraries-0150). |
| `shelves` **(0.13.0+)** | *(empty)* | Your BookOrbit shelves and smart shelves to send to Hardcover as lists of the same name: their ids (`s:` and the id for a smart shelf), comma-separated, or `*` for all of them. Ticked in **Settings → BookOrbit → Your shelves**. See [Your shelves as Hardcover lists](BookOrbit#your-shelves-as-hardcover-lists-0130). |

## Smart matching
**Settings → Smart matching** (0.6.0+) shows how many of your picks it has learned from and which weights moved.
**Reset** puts it back to its defaults. It isn't a config key: it's kept in each account's `state.db`.

## Appearance (0.7.0+)
In the web UI under **Settings → Appearance**. These aren't config keys.

| Choice | Default | What it does |
|---|---|---|
| Theme | System | Light, dark, or follow your device. Kept in this browser. |
| Book covers | On | Covers on the Books tab and in Tools → BookOrbit. Kept in this browser. |
| App icon | Default | **Default** is Heliograph's icon, Flash (or your own `icons/heliograph.png`). Or pick one of seven others (Pride, the same icon with a rainbow beam; Classic, the icon before 0.7.0, plus Morse corona, Sync sun, Rising page, Signal H, Beacon) for the header, the browser tab and the home screen. Saved with your account, so all your devices match. A phone keeps the home-screen icon it had when Heliograph was added there: to change it, add Heliograph again, then remove the old icon. |

Your **profile picture** is set under **Account** (JPEG, PNG or WebP; cropped to a square and shrunk before upload).

## About (0.9.0+)
The last card in Settings shows which Heliograph version is running and the latest one on GitHub. If Goodreads uses a
cookie refresher (yours or the admin's), it shows that too. The refresher's running version appears only once the
refresher reports it in `/health` (goodreads-cookie-refresher 1.1.1 doesn't yet), so until then the card shows its
latest release. To see the version you're running, use
`docker inspect <refresher container> --format '{{index .Config.Labels "org.opencontainers.image.version"}}'`.
GitHub is checked at most every 6 hours, and only while the card is open.

## Alerts (`alerts`, 0.11.0+)
How to set each one up: [Alerts](Alerts).

| Key | Default | What it does |
|---|---|---|
| `push_for` | `alerts` | What notifications on your devices carry: `all`, `alerts`, `digest` or `off`. The devices themselves are turned on in **Settings → Alerts**. |
| `ntfy_url` | | An ntfy topic URL, e.g. `https://ntfy.sh/<topic>`, for phone notifications. |
| `ntfy_token` | | An ntfy access token, if the topic needs one. Stored encrypted. |
| `webhook_url` | | Gets each alert as JSON; Slack and Discord webhook URLs work as they are. Stored encrypted. |
| `email_to` | | Where email alerts go (needs `smtp_host`). |
| `smtp_host`, `smtp_port`, `smtp_security` | `587`, `starttls` | Your mail provider's SMTP server. `smtp_security` is `starttls`, `ssl` or `none`. |
| `smtp_user`, `smtp_password`, `smtp_from` | | The SMTP login (password stored encrypted) and the From address (blank: the username). |
| `after_minutes` | `15` | A problem alerts once it has lasted this long, so a blip never does. `0` = at once. |
| `failing_books` | `true` | Also alert when books keep failing on a service, not only for logins and Hardcover. |
| `weekly_digest` | `false` | Send your week in books once a week, by the same channels. |
| `digest_day` | `sunday` | The day it goes, at the first sync after 6 pm (`monday` … `sunday`). |

## Web UI (`web`)
| Key | Default | What it does |
|---|---|---|
| `enabled` | `true` | Run the web UI. |
| `port` | `8080` | Port **inside** the container. To change the port on your computer, use `HELIOGRAPH_PORT` in `.env` instead. |
| `password` | *(empty)* | 0.4.0+: a `pbkdf2:...` hash from `--hash-password`, accepted as the **setup code** for creating the first account, besides the one printed in the log. (Before 0.4 it was the web UI's Basic-auth password.) |
| `allowed_hosts` | *(empty)* | No longer used (0.9.0+). Before, host names treated like `localhost` when creating the first account. |

`web` settings are server-wide: set them as environment variables.

## Compose-level variables (in `.env`)
| Variable | Default | What it does |
|---|---|---|
| `HELIOGRAPH_PORT` | `8080` | Port on your computer for the web UI. |
| `HELIOGRAPH_VERSION` | `latest` | Image tag to run: `latest`, a version such as `0.1.0`, or `edge` (newest `main` build). |
| `TZ` (in compose) | `Etc/UTC` | Time zone used for finish dates. |

## Command line
Run with `docker compose run --rm heliograph python -m heliograph <flag>`:

| Flag | What it does |
|---|---|
| `--check` | Test the Hardcover token and every enabled service, then exit. |
| `--once` | Run one sync cycle and exit. Add `--dry-run` to log what would be sent without changing anything. |
| `--inspect` | Show raw Hardcover progress data for your Currently Reading books. |
| `--init` | Write a default `config.json` and exit. |
| `--gen-key` | Print a new encryption key. |
| `--encrypt` | Prompt for a value (hidden) and print an `enc:v1:...` token. |
| `--hash-password` | Prompt for a password (hidden) and print its hash, for `HELIOGRAPH__web__password`. |
| `--user NAME` (0.4.0+) | With `--check`, `--once` or `--inspect`: which account (default: the admin). |
| `--reset-password NAME` (0.4.0+) | Set a new sign-in password for an account (prompted). Restart afterwards. |
| `--healthcheck` | Exit 0 if a sync cycle completed recently (used by Docker's health check). |

## Where things are stored
Everything is in the `/data` volume. From 0.4.0, each account has a folder `users/<name>/` with its own `config.json`,
`state.db` (SQLite), `heliograph.log` and `imports/`. Accounts and sessions are in `users.json`. Before 0.4 these
files were directly in `/data`.
Cookies and tokens that services refresh are written back to `config.json`.

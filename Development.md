## Stack
- Python 3.12, using the standard-library HTTP server with a JSON API, and a single-file HTML/JS UI
  (`heliograph/web_index.html`).
- SQLite for state.
- Dependencies: `requests`, `beautifulsoup4`, `cryptography` and `Pillow` (pictures).

| Path | What's in it |
|---|---|
| `heliograph/engine.py` | Poll cycle, per-service locking, imports, retries |
| `heliograph/hardcover.py` | Hardcover GraphQL client. Syncing only reads; the few writes (Want to Read, Owned, reviews, ratings, editions, read dates, putting back from a backup) happen only from a button or an option that says so |
| `heliograph/hardcover_login.py` | Signing in to Hardcover (OAuth device flow), and which token each request uses |
| `heliograph/backup.py`, `restore.py` | Daily backup; what changed since a backup, and putting it back |
| `heliograph/checkup.py`, `notes.py`, `pace.py`, `nextread.py`, `wantlist.py` | Library checkup, notes and quotes, finish estimates, what to read next, BookOrbit books for Want to Read |
| `heliograph/matching.py` | Title/author similarity scoring (ported from ShelfSync, extended) |
| `heliograph/providers/` | One module per service, all subclasses of `Provider` in `base.py` |
| `heliograph/web.py` | JSON API, settings form spec (`SPEC`), static UI |
| `heliograph/config.py` | Defaults, env overrides, encrypted secrets |
| `tests/` | Mocked-HTTP tests; no accounts needed |

## Running the tests
The easiest way is in the same image the app uses:
```sh
docker run --rm -v "$PWD:/src:ro" python:3.12-slim sh -c \
  'cp -r /src /w && cd /w && pip install -q -r requirements.txt && for t in tests/test_*.py; do python "$t" || exit 1; done && echo ALL OK'
```
Or locally with Python 3.12:
```sh
pip install -r requirements.txt
for t in tests/test_*.py; do python "$t" || break; done
```
The **Tests** GitHub Action (`.github/workflows/tests.yml`) runs the style check and every test file on a push to any
branch, and **Build and publish** runs it on `main`, tags and pull requests before building the image. Each run's
summary page lists every test file as passed or failed. To run it by hand: **Actions → Tests → Run workflow**.

## Code style
Code follows [PEP 8](https://peps.python.org/pep-0008/), with lines up to 120 characters (PEP 8 allows a team to
agree on more than 79). Wrap long lines inside brackets, never with a backslash, and break before `and`, `or`, `+`
and `else`. `python tools/style_check.py` checks it, with only the standard library: line length, whitespace,
blank lines, imports one per line, `== None` and bare `except:`, `l` as a name, unused imports, undefined names and
mutable default arguments. Add `# noqa` to a line it gets wrong. The GitHub Action runs it before the tests.

## Adding a service
1. Copy the closest existing provider (`providers/librarything.py` is a small one) and subclass `Provider`.
   - Implement `check_auth`, `search` and/or `lookup_isbn`, `set_status`, `set_progress` and `set_rating`.
     Set `tracks_progress = False` to skip progress.
   - List the statuses you accept in `SUPPORTED`.
   - Optional:
     - `read_state` lets imports skip books that are already up to date;
     - `parse_ref` and `book_url` allow pasting links;
     - `search_book` helps if the service's search does badly with "title author" queries;
     - `check_edition` (with `CHECKS_EDITIONS = True`) reports an edition's language and format;
     - `remove_book` (with `CAN_REMOVE = True`) supports removal;
     - `switch_edition` moves an existing entry between editions.
   - In `finalize()`, return `None` for an edition that `self.edition_problem(language, format, cand.get("want_audio"))`
     refuses.
   - `find()` already tries ISBN first, then scored title matching.
2. Add its defaults (with `enabled: False`) to `config.DEFAULTS`, the class to `providers/__init__.py` (`ALL`), and its
   settings form to `SPEC` in `web.py`. Add any secret fields to `SECRET_FIELDS`.
3. Providers get:
   - `self.cfg`, their config section, saved with `self.config.save()`;
   - `self.log`;
   - `self.state`, a small key-value store (`.get(key)` / `.set(key, value)`).

   `HELIOGRAPH__<section>__<key>` environment variables work for the new section automatically.
4. Each service has its own lock, so your provider never runs on two threads at once. It doesn't need its own locking.
5. Add a mocked-HTTP test like `tests/test_librarything.py`.

Pull requests are welcome.

## Releasing
Images are built by GitHub Actions ([`.github/workflows/docker.yml`](https://github.com/ClarkLindsay/heliograph/blob/main/.github/workflows/docker.yml))
and published to `ghcr.io/clarklindsay/heliograph`.

| Event | What's published |
|---|---|
| Push to `main` | `edge`, `sha-<commit>` |
| Push a tag `vX.Y.Z` | `X.Y.Z`, `X.Y`, `X` (from 1.0), `latest`, plus a GitHub Release with `docker-compose.yml` and `env.example` attached |
| Pull request | Tests and a test build only |

Every change worth telling users about gets a line under **Unreleased** in
[`CHANGELOG.md`](https://github.com/ClarkLindsay/heliograph/blob/main/CHANGELOG.md), in the commit that makes it.

To cut a release:
1. Set `__version__` in `heliograph/__init__.py`. The workflow fails if it doesn't match the tag.
2. In `CHANGELOG.md`, rename `## Unreleased` to `## X.Y.Z (date)` and start a fresh `## Unreleased` above it. The
   workflow fails if the tag has no section, and that section becomes the release notes.
3. Commit and push.
4. Tag and push the tag:
   ```sh
   git tag v0.2.0
   git push origin v0.2.0
   ```

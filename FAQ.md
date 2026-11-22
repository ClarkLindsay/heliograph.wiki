### Does Heliograph change anything on Hardcover?
No. It only reads Hardcover, through the official API, and never writes to it. Sync is one way: Hardcover → your
other services.

### Will it overwrite my existing history on Goodreads, StoryGraph and the rest?
Not by default. The first run is a **baseline**: it records your library and sends nothing. After that, only changes
you make in Hardcover are sent. If you use the Import tab, keep **Skip books that are already up to date** ticked and
preview first. See [Your first sync](First-Sync).

### If I change something on Goodreads, does it come back to Hardcover?
No. Changes made on the other services aren't read or copied anywhere. Make changes in Hardcover.

### How quickly do changes show up?
Within one poll interval, which is 5 minutes by default. Click **Sync now** on the Dashboard to check right away.

### Do I need KOReader?
No. Heliograph started as a port of the KOReader plugin [ShelfSync](https://github.com/Lyfts/ShelfSync), but it works
with anything that updates your Hardcover library: the Hardcover app, the website, or a reading app that syncs to it.

### Is it safe for my accounts?
Fable uses an official API, and Pagebound uses the same API as its own website. Goodreads, StoryGraph and LibraryThing
are **unofficial**: Heliograph replays your logged-in session the way your browser would. That may go against those
services' terms of use, and there is always some risk to the account. Heliograph acts only on your own account, at a
modest pace. See [Goodreads → Avoiding WAF challenges](Goodreads#avoiding-waf-challenges).

### Where are my passwords stored?
In `config.json` in the Docker volume, in plain text **unless you set up encryption**. See [Security](Security).

### Can I run it on a Raspberry Pi or a NAS?
Yes. The image is built for linux/amd64 and linux/arm64. Any device that runs Docker Compose v2 works.

### Can I use it for more than one person?
Each Heliograph instance syncs one Hardcover account. For another person, run a second copy in its own folder, and in
that copy's `docker-compose.yml` change:
- `name: heliograph` to something else, e.g. `heliograph-sam`. This also gives it its own data volume;
- `container_name: heliograph` to match;
- the port, using `HELIOGRAPH_PORT` in its `.env`.

### How do I add real service logos?
Put files named like `goodreads.png` (`.svg`, `.png`, `.webp` or `.jpg` also work) in the `icons/` folder next to
`docker-compose.yml`. The keys are `hardcover`, `goodreads`, `storygraph`, `fable`, `pagebound` and `librarything`. To
replace the app's own icon, add `icons/heliograph.png`. Logos are other companies' trademarks, so they're never
included in the repo.

### How do I uninstall it?
```sh
docker compose down -v      # -v also deletes the data volume (settings, links, history)
```
Then delete the folder. Leave out `-v` to keep your data.

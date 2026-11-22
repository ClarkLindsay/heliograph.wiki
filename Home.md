**Heliograph** is a self-hosted, one-way reading sync for [Hardcover](https://hardcover.app) users. Hardcover is the
source of truth. When you start, finish, rate or make progress on a book there, Heliograph pushes the change to
**Goodreads, StoryGraph, Fable, Pagebound and LibraryThing**.

> Heliograph is an unofficial, independent hobby project. It isn't affiliated with or endorsed by Hardcover or any of
> the services it syncs to. Please don't contact those services for help with it.

## Start here
1. **[Installation](Installation)**: run the prebuilt Docker image in a few minutes.
2. **[Your first sync](First-Sync)**: choose between *baseline* and *import*, and preview before anything is sent.
3. **Set up your services**: [Goodreads](Goodreads) · [StoryGraph](StoryGraph) · [Fable](Fable) ·
   [Pagebound](Pagebound) · [LibraryThing](LibraryThing)

## Guides
- **[Linking and matching](Linking-and-Matching)**: how books are matched, and how to fix the ones that aren't.
- **[Settings reference](Settings-Reference)**: every setting, its default and its environment variable.
- **[Security and accounts](Security)**: accounts and sign-in, inviting others, and encrypting stored credentials.
- **[Updating](Updating)**: get new versions, pin a version, or build from source.
- **[Troubleshooting](Troubleshooting)** and **[FAQ](FAQ)**
- **[Development](Development)**: tests, adding a service and cutting a release.

## How it works, in one paragraph
Every few minutes (5 by default) Heliograph asks Hardcover's official API what changed. For each changed book, and each
service you've turned on, it finds the matching book on that service: by ISBN, then by title and author. It remembers
that link and sends only what changed: shelf, page progress, rating and finish date. Syncing never writes to Hardcover.
Everything is stored in one Docker volume, and a small web UI shows what's linked, what isn't and what failed.

## Links
- [README](https://github.com/ClarkLindsay/heliograph#readme) · [Releases](https://github.com/ClarkLindsay/heliograph/releases) ·
  [Issues](https://github.com/ClarkLindsay/heliograph/issues)
- Based on the request logic of [ShelfSync](https://github.com/Lyfts/ShelfSync) (MIT), a KOReader plugin.

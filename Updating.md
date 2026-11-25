## Updating to a new version
```sh
docker compose pull
docker compose up -d
```
Your settings, links and history live in the data volume and are kept.

To hear about new versions, open the [GitHub repo](https://github.com/ClarkLindsay/heliograph) and choose
**Watch → Custom → Releases**. Each [release](https://github.com/ClarkLindsay/heliograph/releases) lists what changed. The
[changelog](https://github.com/ClarkLindsay/heliograph/blob/main/CHANGELOG.md) has every release in one place, plus what's on `main` but not released yet.

## Image tags
| Tag | What it is |
|---|---|
| `latest` | The newest release. This is the default. |
| `0.1.0`, `0.1`, … | A specific release, or the newest patch of a minor version. From 1.0 on, a major-only tag such as `1` is published too. |
| `edge` | The newest build of the `main` branch. It passed the tests but hasn't been released yet. |
| `sha-<commit>` | One exact build. |

## Staying on a version
Set the version in `.env`:
```
HELIOGRAPH_VERSION=0.1.0
```
then run `docker compose up -d`. To upgrade later, change the number, then `docker compose pull` and `docker compose up -d`.

## Going back to an earlier version
Set `HELIOGRAPH_VERSION` to the older version and run `docker compose up -d`. Releases don't change the data format
without saying so in the release notes.

## Building from source
1. Clone the repo:
   ```sh
   git clone https://github.com/ClarkLindsay/heliograph.git
   cd heliograph
   ```
2. Add `build: .` under `services: heliograph:`, either in `docker-compose.yml` or in a gitignored
   `docker-compose.override.yml`:
   ```yaml
   services:
     heliograph:
       build: .
   ```
3. Build and start:
   ```sh
   docker compose up -d --build
   ```

Compose builds the image locally and gives it the same name, so nothing is pulled. To update, run `git pull` and then
`docker compose up -d --build`.

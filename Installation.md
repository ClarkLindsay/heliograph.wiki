Heliograph is one small container. You need **Docker with Compose v2**: Docker Desktop on Windows or macOS, or Docker
Engine on Linux. The image runs on **linux/amd64 and linux/arm64**, which covers ordinary PCs, Raspberry Pi 4/5,
Apple Silicon and most NAS boxes.

## 1. Get the compose file
Pick one:

**Download it (no git needed).** Make an empty folder, then save these two files from the
[latest release](https://github.com/ClarkLindsay/heliograph/releases/latest) into it:
- `docker-compose.yml`
- `env.example`, saved as **`.env`** (optional; used to change the port or pin a version)

**Or clone the repo** (needed only if you want to [build from source](Updating#building-from-source)):
```sh
git clone https://github.com/ClarkLindsay/heliograph.git
cd heliograph
```

## 2. Set your time zone
In `docker-compose.yml`, change `TZ: Etc/UTC` to your zone, e.g. `America/New_York` or `Europe/London`. Finish dates
are calculated in this time zone.

## 3. (Optional) Choose a different port
The web UI uses port **8080**. If that's taken, put `HELIOGRAPH_PORT=8090` (or any free port) in `.env`.

<details><summary>How to tell whether a port is free</summary>

- Windows (PowerShell): `Get-NetTCPConnection -LocalPort 8080 -State Listen`. No output means it's free.
- macOS / Linux: `lsof -i :8080` or `ss -ltnp | grep 8080`.

Don't change `HELIOGRAPH__web__port`. That's the port *inside* the container.
</details>

## 4. (Recommended) Turn on encryption first
Credentials you save are stored in plain text unless you add a key. It's easiest to set this up before the first start.
See [Security](Security#encrypting-stored-credentials).

## 5. Start it
```sh
docker compose up -d
docker compose logs -f heliograph
```
This pulls `ghcr.io/clarklindsay/heliograph:latest`. Press Ctrl+C to stop following the log. The container keeps
running and starts again with Docker.

## 6. Connect your accounts
1. Open <http://localhost:8080> (or your port) and **create your account**. The first one is the admin, and
   creating it needs the **setup code** from the log (`docker compose logs heliograph`). See [Accounts and sign-in](Security#accounts-and-sign-in-040).
2. Go to **Settings → Hardcover** and press **Sign in with Hardcover (0.12.0+)**, then approve the code on Hardcover.
   Or paste an **API key** from <https://hardcover.app/account/api>, without the `Bearer ` prefix if one is shown.
3. Turn on the services you use and fill in their credentials. Each service page explains how to get them:
   [Goodreads](Goodreads), [StoryGraph](StoryGraph), [Fable](Fable), [Pagebound](Pagebound), [LibraryThing](LibraryThing).
4. Press **Test login** next to each service.

**Every service starts off.** Nothing is sent anywhere until you turn a service on.

## 7. Decide how the first sync behaves
Read **[Your first sync](First-Sync)** before turning services on if your accounts already hold your reading history.

## Running on a NAS or another machine
- The web UI only listens on `127.0.0.1` by default. To reach it from other devices, see
  [Security → Using the web UI from other devices](Security#using-the-web-ui-from-other-devices).
- Keep the data in the **named volume** the compose file creates. Don't bind-mount a Windows path like `C:\...`:
  SQLite locking and file permissions are unreliable there.

## Moving or renaming the folder
The project name is pinned (`name: heliograph`), so your data volume is the same whatever the folder is called. After a
move or rename, run `docker compose up -d` **from the new folder**. Otherwise the container keeps pointing at the old
path for `icons/` and `secrets/`: icons disappear and the health check fails with *"no key is available"*.

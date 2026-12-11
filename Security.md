Heliograph holds credentials for your reading accounts and can change them, so it's worth spending five minutes here.

## What's stored, and where
- Cookies, tokens and passwords are stored in `config.json` in the data volume.
- **Without an encryption key they are plain text.** That includes everything you save from the web UI.
- Each credential is only ever sent to the service it belongs to.
- Values written directly into `docker-compose.yml` are always plain text, and they show up in `docker inspect`.

## Encrypting stored credentials
Passwords and cookies can't be *hashed*, because the real value has to be sent to each service. They can be
**encrypted** with a key kept outside the data volume.

**1. Create the key.** Run this in the folder that holds `docker-compose.yml`.

PowerShell:
```powershell
mkdir secrets
docker run --rm python:3.12-slim python -c "import os,base64;print(base64.urlsafe_b64encode(os.urandom(32)).decode(),end='')" | Out-File -Encoding ascii -NoNewline secrets\heliograph.key
```
macOS / Linux:
```sh
mkdir -p secrets
docker run --rm python:3.12-slim python -c "import os,base64;print(base64.urlsafe_b64encode(os.urandom(32)).decode(),end='')" > secrets/heliograph.key
```
Check that `secrets/heliograph.key` is a **file** holding one line of about 44 characters.

**2. Turn it on.** Uncomment both `secrets:` blocks in `docker-compose.yml` (the one under the service and the
top-level one), or put them in a `docker-compose.override.yml` (below). Then run `docker compose up -d`.

> Create the key file **before** starting the container. If it doesn't exist, Docker creates a *folder* with that name,
> and the app stops with *"Is a directory: '/run/secrets/heliograph_key'"*.

What happens next:
- existing secrets in `config.json` are encrypted on startup, and the log says so;
- everything saved from the web UI is stored encrypted;
- the Settings page shows that encryption is on.

**3. Back up the key.** Without `secrets/heliograph.key`, encrypted values can't be read and you'd have to enter them
again. Keep it out of version control and out of the data volume.

**What encryption protects against:** a leaked compose file, `config.json` or volume backup. It doesn't protect against
someone who can run commands inside the container, because the key is there too.

### Keeping secrets out of the compose file
To set a credential as an environment variable without writing it in plain text:
```sh
docker compose run --rm heliograph python -m heliograph --encrypt
```
Type the value (it's hidden) and paste the printed `enc:v1:...` token as the variable's value. Or read it from a file
with the `_FILE` suffix: `HELIOGRAPH__fable__password_FILE: /run/secrets/fable_password`.

## Accounts and sign-in (0.4.0+)
Heliograph has a sign-in page and per-person accounts. Each account has its own:
- Hardcover token, services and credentials;
- settings and library;
- links, logs and sync.

Nobody sees anyone else's.

- **The first account is the admin.** Creating it needs the **setup code** Heliograph prints in its log while it has
  no accounts: run `docker logs heliograph` and look for "Setup code". There's a new one at every start, and it works
  once. Only someone who can read the server's log can claim the install, so nobody who finds your address first can.
  If you set `HELIOGRAPH__web__password` before 0.4, that password works as the setup code too. (Before 0.9.0, opening
  Heliograph as `localhost` was enough. That trusted the request's Host header, which anyone can fake.)
- **Upgrading from 0.3 or earlier:** your settings, library and links are handed to the first account you create. A copy
  of the old files stays in the data volume under `backup-before-0.4/`.
- **Inviting people:** as admin, open **Users → Create invite code**. Each code is shown once, works once and expires
  after 7 days. The person registers on the sign-in page with it.
- **Users tab (admin):** lists accounts, deletes them (the user's data folder is set aside on the server, not
  destroyed), revokes unused codes, and assigns [cookie refresher](Goodreads#several-people-on-one-refresher-040)
  accounts.
- **Account tab:** anyone can change their password there, which signs out their other devices.
- **Forgot the admin password:** run `docker compose exec -it heliograph python -m heliograph --reset-password NAME`,
  then `docker compose restart`.

How sign-in is protected:
- Sign-in uses a session cookie (`HttpOnly`, `SameSite=Lax`, and `Secure` behind HTTPS) that lasts 30 days.
- Repeated wrong passwords for an account are slowed down.
- Passwords are stored as salted PBKDF2 hashes. Session tokens and invite codes are stored only as hashes.

Everyone's stored secrets are encrypted with the server's one key, so whoever runs the server can read them, as with any
self-hosted app. `HELIOGRAPH__…` environment variables apply to the admin's settings only.

## Using the web UI from other devices
By default the UI is only reachable at `127.0.0.1` on the machine running Docker. To open it to your network, remove
`127.0.0.1:` from the `ports:` line in `docker-compose.yml`, then run `docker compose up -d`. Everyone signs in with
their own account.

The UI is **plain HTTP**. Use it on your home network only, or put it behind a reverse proxy or tunnel with TLS
(Cloudflare Tunnel, Caddy, Traefik). Never expose plain HTTP directly to the internet.

The app icons (`/apple-touch-icon.png`, `/icon-512.png`, `/manifest.webmanifest`, `/icons/…`, and from 0.7.0 the
built-in logos under `/logos/…`) are served without
sign-in, so Home Screen shortcuts get their icon. If your proxy adds its own sign-in (Cloudflare Access, for example), let those paths through without it.

`/sw.js`, the script behind offline use and notifications, is also served without sign-in and holds nothing private.
Opened over https, Heliograph keeps the pages and book data it last loaded on that device, so it can open without a
connection. Signing out there deletes them. If you lose a device, change your password to sign it out, and turn it off
under **Settings → Alerts** to stop its notifications.

## Keeping personal settings out of git
If you cloned the repo, put personal values in a **`docker-compose.override.yml`** next to `docker-compose.yml`. Compose
merges it automatically, and it's already gitignored, as are `.env`, `secrets/`, `*.key` and `icons/`.

```yaml
# docker-compose.override.yml  (gitignored)
services:
  heliograph:
    secrets:
      - heliograph_key
    environment:
      TZ: America/New_York
      HELIOGRAPH__web__password: "pbkdf2:..."   # optional (pre-0.4 installs): also works as the setup code
secrets:
  heliograph_key:
    file: ./secrets/heliograph.key
```

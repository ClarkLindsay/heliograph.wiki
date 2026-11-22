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

## Using the web UI from other devices
By default the UI is only reachable at `127.0.0.1` on the machine running Docker. To open it to your network:

1. **Set a password first.** Create a hash:
   ```sh
   docker compose run --rm heliograph python -m heliograph --hash-password
   ```
   and set `HELIOGRAPH__web__password` to the `pbkdf2:...` output. That turns on HTTP Basic auth, and any username works.
2. In `docker-compose.yml`, remove `127.0.0.1:` from the `ports:` line.
3. Run `docker compose up -d`.

The UI is **plain HTTP**. Use it on your home network only, or put it behind a reverse proxy with TLS. Never expose it
directly to the internet.

Without a password, requests with an unexpected `Host` header are refused, which protects against DNS rebinding. To
allow other host names, add them to `HELIOGRAPH__web__allowed_hosts`.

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
      HELIOGRAPH__web__password: "pbkdf2:..."
secrets:
  heliograph_key:
    file: ./secrets/heliograph.key
```

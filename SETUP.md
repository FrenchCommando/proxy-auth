# SETUP.md — Stand up the auth layer on a bare Raspberry Pi

This is the from-zero runbook. The Pi is **derived, disposable state**: if the
SD card dies, you rebuild by following this file from the top. Nothing is ever
pushed back from the Pi to the repo. Secrets are **generated on the Pi**, never
stored in git.

Request path once running:

```
browser → edge nginx (native on Pi, terminates TLS)   ← host-side, by hand, OUT OF SCOPE
        → docker nginx (auth_request + Remote-* headers)
        → app container
```

Fill every `<FILL:...>` token before bringing a stack up. See "Token reference"
at the bottom.

---

## 0. Prerequisites on the Pi

### Host packages

1. **Docker Engine + compose plugin** (arm64):
   ```sh
   curl -fsSL https://get.docker.com | sh
   sudo usermod -aG docker $USER     # run docker without sudo — then log out and back in
   ```
   Verify after re-login: `docker --version` and `docker compose version` both
   succeed. (If you skip the group step, prefix every `docker` command below with
   `sudo`.)
2. **certbot** — for the edge TLS certs (host-side, used in §6):
   `sudo apt-get update && sudo apt-get install -y certbot`.
3. **Edge nginx** — the native reverse proxy is assumed already installed and
   serving on the host. This is the one explicit OUT-OF-SCOPE seam (see §6); its
   config is hand-authored, not produced by this repo. On a truly bare Pi:
   `sudo apt-get install -y nginx`.

### Clock (TOTP depends on it)

4. **Clock sync ON** — TOTP is time-based and the Pi has no RTC (invariant 8):
   - `timedatectl` must show `System clock synchronized: yes`.
   - If not: `sudo timedatectl set-ntp true` (systemd-timesyncd), or install
     `chrony`. Re-check before enrolling TOTP.

### Network — reachability for certs and browsing

5. **DNS** — point *every* public host (the portal **and** each app, e.g.
   `auth.example.com` and `app.example.com`) at the Pi's public IP. Required
   before issuing certs (§6) or browsing (§7).
6. **Router / firewall** — forward TCP **80 and 443** from the internet to the
   Pi. Port 80 must stay open permanently (HTTP-01 re-validates ~every 60 days).

### Access

7. **SSH access** from your LAN desktop: `ssh <FILL:PI_SSH>`.

---

## 1. Land the config tree on the Pi

Transport is your choice — just get this tree onto the Pi. Nothing is pushed
back afterward. Example:

```sh
rsync -avz --delete ./ <FILL:PI_SSH>:~/homelab-auth/
# or: scp -r ./ <FILL:PI_SSH>:~/homelab-auth/
# or: a one-time git clone on the Pi
```

The rest of this runbook runs **on the Pi** (`ssh <FILL:PI_SSH>`, then
`cd ~/homelab-auth`).

---

## 2. Fill in the values

Edit on the Pi (or before transfer):

- `auth/authelia/configuration.yml` — `totp.issuer`, the two `access_control`
  domains (portal `bypass` + app `two_factor`), and the `session.cookies` entry
  (`domain` = parent domain, `authelia_url` = portal URL).
- `auth/authelia/users_database.yml` — username, displayname, email. The
  `password` hash is generated in step 3.
- `auth/compose.yml` — `TZ`.
- `auth/nginx/conf.d/auth-portal.conf` — `server_name` = portal host.
- `auth/nginx/conf.d/sample-app.conf` — `server_name` = app host, `APP_PORT`.
- `sample-app/app/Dockerfile` — `BASE_IMAGE`, build/run steps, `EXPOSE` port.
- `sample-app/compose.yml` — `APP_PORT`, db `DB_NAME` / `DB_USER` (image is built,
  not pulled).

---

## 3. Generate secrets + the password hash — ON THE PI

Created where they are used; never crossing the LAN, never entering the repo.

```sh
mkdir -p auth/authelia/secrets

# Three random secrets (jwt, session, storage encryption key):
for f in jwt session storage; do openssl rand -hex 32 > auth/authelia/secrets/$f; done
chmod 600 auth/authelia/secrets/*

# argon2id password hash, straight from the Authelia image (enter your password
# at the prompt so plaintext never lands in shell history):
docker run --rm -it authelia/authelia:4 authelia crypto hash generate argon2
```

Paste the full `$argon2id$...` output into `auth/authelia/users_database.yml`
at `<FILL:ARGON2_HASH>`.

`auth/authelia/secrets/` is gitignored — these three files exist only on the Pi.

---

## 4. Bring up the auth stack (owns the `proxy` network)

```sh
cd auth
docker compose up -d
cd ..
```

---

## 5. Bring up the sample app (joins `proxy` as external)

The sample app includes a private Postgres db on the `internal` net (invariant 2).
Its password follows the same `_FILE` rule as Authelia — generated on the Pi,
never committed:

```sh
cd sample-app
mkdir -p secrets
openssl rand -hex 24 > secrets/db_password
chmod 600 secrets/db_password

# The app is built from sample-app/app/ (its Dockerfile) — not pulled. Building
# on the Pi gives a native arm64 image automatically.
docker compose up -d --build
cd ..
```

`sample-app/secrets/` is gitignored. If your app also talks to the db, point it
at `/run/secrets/db_password` (see the commented `environment:`/`secrets:` in
`sample-app/compose.yml`) so the value never lives in the repo.

---

## 6. Configure the native edge nginx — host-side, by hand (OUT OF SCOPE for this repo)

The edge terminates TLS and is a dumb forwarder to the docker nginx on
`127.0.0.1:8080`. For each public host:

### TLS via certbot (host-side; not in Docker)

- Per-host certs, HTTP-01 + webroot (no wildcard, no DNS-01):

  ```sh
  sudo certbot certonly --webroot -w <webroot> -d <FILL:APP_HOST> \
       --email <FILL:CERTBOT_EMAIL> --agree-tos
  ```
- `--webroot` so certbot does **not** rewrite nginx config (edge blocks are
  hand-authored, referencing `/etc/letsencrypt/live/<FILL:APP_HOST>/` directly).
- Keep **port 80 open to the internet permanently** — HTTP-01 re-validates at
  renewal (~every 60 days), not just at issuance.

### Edge server block (sketch — one per public host)

```nginx
server {
    listen 80;
    server_name <FILL:APP_HOST>;

    # ACME challenge MUST be served from the edge, ABOVE the proxy_pass —
    # otherwise the challenge is forwarded into Docker and validation fails.
    location /.well-known/acme-challenge/ {
        root <webroot>;
    }

    location / { return 301 https://$host$request_uri; }
}

server {
    listen 443 ssl;
    server_name <FILL:APP_HOST>;

    ssl_certificate     /etc/letsencrypt/live/<FILL:APP_HOST>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<FILL:APP_HOST>/privkey.pem;

    location /.well-known/acme-challenge/ { root <webroot>; }

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;                # preserve real public Host (invariant 3)
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme; # https — docker nginx honors this
        proxy_set_header X-Forwarded-Host $host;
    }
}
```

Reload the edge: `sudo nginx -t && sudo systemctl reload nginx`.

---

## 7. Verification

```sh
# Compose parses, nginx config valid:
cd auth && docker compose config >/dev/null && docker compose exec nginx nginx -t && cd ..

# Clock synced (else TOTP fails verification):
timedatectl

# Edge cert renewal works:
sudo certbot renew --dry-run
```

Then in a browser:

1. Browse to a protected host → expect a redirect to the Authelia portal.
2. Log in, **enroll TOTP** (the `two_factor` rule is what makes this appear),
   reach the app.
3. Confirm the app receives the `Remote-User` header — log or echo it in your
   app, or temporarily build the sample from a header-echoing image like
   `traefik/whoami` to eyeball it.

**Redirect loops or wrong-host bounces** point to a forwarded-header or
`authelia_url` mistake (invariants 3–4), not an app bug.

---

## 8. Add another app (checklist)

An app is five values: `{ name, public_host, container, port, policy }`.

1. **DNS** — point `public_host` at the Pi's public IP.
2. **Edge cert** — `certbot certonly --webroot -w <webroot> -d <public_host>`.
3. **Edge nginx** — server block → `127.0.0.1:8080`, preserving `Host` +
   `X-Forwarded-*`, with the acme-challenge location above the proxy_pass.
4. **App container** — add to its stack on `proxy` (+ a private net if it has a db).
5. **Docker nginx** — copy `auth/nginx/conf.d/sample-app.conf` to a new file;
   set `server_name`, the upstream `container:port`, keep BOTH snippet includes
   (invariant 5).
6. **Authelia** — add one `access_control` rule: `public_host → policy`
   (`bypass` | `one_factor` | `two_factor`).

Reload all three (all hot):

```sh
sudo systemctl reload nginx                       # edge
docker compose -f auth/compose.yml exec nginx nginx -s reload   # docker nginx
docker compose -f auth/compose.yml restart authelia             # picks up new rules
```

**Domain boundary:** a new *subdomain* of the parent → SSO just works, session
config untouched. A new *registrable domain* → add another `session.cookies`
entry; SSO does NOT span it.

---

## Token reference

| Token | What | How to produce |
|---|---|---|
| `<FILL:PARENT_DOMAIN>` | registrable domain | your domain, e.g. `example.com` (cookie `domain`, `totp.issuer`) |
| `<FILL:APP_HOST>` | a public hostname | subdomain of the parent, e.g. `app.example.com` / `auth.example.com` |
| `<FILL:CERTBOT_EMAIL>` | Let's Encrypt notices | your email |
| `<FILL:ARGON2_HASH>` | password hash | step 3 — paste full `$argon2id$...` |
| `<FILL:BASE_IMAGE>` | sample app Dockerfile base | arm64-capable, e.g. `python:3-slim`, `node:alpine` |
| `<FILL:APP_PORT>` | app listen port | the port the app listens on (Dockerfile `EXPOSE` + compose + nginx) |
| `<FILL:APP_POLICY>` | Authelia rule | `bypass` \| `one_factor` \| `two_factor` |
| `<FILL:DB_IMAGE>` | sample app db image | arm64-capable, e.g. `postgres:alpine` (pin a tag) |
| `<FILL:DB_NAME>` / `<FILL:DB_USER>` | db name / user | your choices, e.g. `sampleapp` |
| `<FILL:TZ>` | timezone | e.g. `America/New_York` (keep accurate — TOTP) |
| `<FILL:PI_SSH>` | SSH target | e.g. `martial@pi.local` + on-Pi deploy path |
| `<FILL:USERNAME>` / `<FILL:DISPLAY_NAME>` / `<FILL:EMAIL>` | the single user | your choices |

The secret **files** are not tokens — they are generated on the Pi and never
appear in the repo: `auth/authelia/secrets/{jwt,session,storage}` (step 3) and
`sample-app/secrets/db_password` (step 5).

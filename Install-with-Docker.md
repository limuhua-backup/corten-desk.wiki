# Install with Docker

The image is self-contained: the ID server (`hbbs`), the relay (`hbbr`),
php-fpm, nginx, the scheduler, the native web client, and the WebSocket bridge
between them. The console listens on **8080**; the servers on the usual
**21115–21119**.

Images are published on every release:

```bash
docker pull marcpope/cortendesk:1.5.0
docker pull ghcr.io/marcpope/cortendesk:1.5.0
```

`latest` and the `<major>.<minor>` tag (e.g. `0.9`) move only on stable
releases, never on a pre-release.

## Before you start

Since 1.5 the image contains the ID server and the relay, so there is nothing to
set up first: `APP_URL` is the address your clients and browsers reach, and the
ID server, relay address and public key are all derived from it on first boot.

Running your own `hbbs`/`hbbr` instead? Set `CORTENDESK_EMBEDDED_SERVER=false`
and supply three values from that server:

| Value | Where it comes from |
|---|---|
| ID server | `hbbs.example.com:21116` |
| Relay server | `hbbs.example.com:21117` |
| Public key | contents of `id_ed25519.pub` on the server |

The bundled servers are [CortenDesk Server](https://github.com/marcpope/cortendesk-server),
our fork of the open-source RustDesk server. If you point CortenDesk at the
stock RustDesk images instead, a client that signs in to the console cannot
connect to anything afterwards — see
[why](RustDesk-Server-in-Docker#why-not-the-rustdesk-images).

Running them separately is documented in
[RustDesk server in Docker](RustDesk-Server-in-Docker), which covers the three
things that usually go wrong: the key, UDP 21116, and an unreachable relay.

## Quick trial (SQLite, no database to set up)

```bash
docker run -d --name cortendesk \
  -e APP_URL=http://your-host:8080 \
  -p 8080:8080 -p 21115-21119:21115-21119 -p 21116:21116/udp \
  -v cortendesk-data:/data \
  marcpope/cortendesk:1.5.0
```

Open <http://localhost:8080> and sign in as **admin / changeme**. Change that
password immediately.

`APP_URL` has to be the address your clients reach, not `localhost`, or hbbs
hands clients a relay address that does not resolve for them and sessions hang.
The container warns about this at startup.

Good enough to evaluate. For anything real, use MySQL.

## Production (Docker Compose with MySQL)

```yaml
services:
  cortendesk:
    image: marcpope/cortendesk:1.5.0
    ports:
      - "8080:8080"
      - "21115:21115"
      - "21116:21116"
      - "21116:21116/udp"
      - "21117:21117"
    environment:
      APP_URL: https://console.example.com

      DB_CONNECTION: mysql
      DB_HOST: db
      DB_DATABASE: cortendesk
      DB_USERNAME: cortendesk
      DB_PASSWORD: use-a-real-password

      # The ID server, relay and key come from APP_URL and the key pair the
      # container generates on first boot. Set these three only when running
      # your own servers, alongside CORTENDESK_EMBEDDED_SERVER: "false".

      # Web client endpoints as the BROWSER sees them (your TLS proxy):
      CORTENDESK_NATIVE_WEBCLIENT: "true"
      CORTENDESK_WS_ID_URL: wss://console.example.com/ws/id
      CORTENDESK_WS_RELAY_URL: wss://console.example.com/ws/relay
    volumes:
      - cortendesk-data:/data
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: mysql:8.4
    # MySQL keeps 30 days of binary logs by default. Nothing replicates from a
    # single-server install, and they are the thing most likely to fill a small
    # disk — which stalls every write, not just the logging.
    command: --binlog-expire-logs-seconds=259200
    environment:
      MYSQL_DATABASE: cortendesk
      MYSQL_USER: cortendesk
      MYSQL_PASSWORD: use-a-real-password
      MYSQL_RANDOM_ROOT_PASSWORD: "1"
    volumes:
      - cortendesk-db:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1"]
      interval: 5s
      timeout: 3s
      retries: 20
    restart: unless-stopped

volumes:
  cortendesk-data:
  cortendesk-db:
```

```bash
docker compose up -d
docker compose logs -f cortendesk
```

## Environment variables

| Variable | Default | Notes |
|---|---|---|
| `APP_URL` | `http://localhost:8080` | Your public URL. Generated links and the OIDC callback depend on it. |
| `APP_KEY` | generated | Left unset, one is generated on first boot and kept in `/data/.app_key`. Keep that volume. |
| `SESSION_SECURE_COOKIE` | follows the request | Leave unset: cookies are Secure on HTTPS requests and plain HTTP on the LAN still signs in. `true` refuses sign-in over HTTP. |
| `DB_CONNECTION` | `sqlite` | `mysql` for anything real. |
| `DB_HOST` / `DB_DATABASE` / `DB_USERNAME` / `DB_PASSWORD` | — | Standard Laravel. |
| `CORTENDESK_EMBEDDED_SERVER` | `true` | Runs `hbbs` and `hbbr` in this container. `false` to use servers you run yourself. |
| `CORTENDESK_ID_SERVER` | `<APP_URL host>:21116` | `host:21116`. Also the default host for the ws bridge. |
| `CORTENDESK_RELAY_SERVER` | `<APP_URL host>:21117` | `host:21117`. What hbbs tells clients about the relay. |
| `CORTENDESK_PUBLIC_KEY` | from the key pair | Contents of `id_ed25519.pub`. Read from `/data/rustdesk` when the servers are embedded. |
| `CORTENDESK_NATIVE_WEBCLIENT` | `true` | Enables the in-browser client. Set `false` to hide it. |
| `CORTENDESK_WS_ID_URL` / `CORTENDESK_WS_RELAY_URL` | — | `wss://` URLs your proxy exposes. Browsers refuse `ws://` from an HTTPS page. |
| `RUSTDESK_WS_HOST` | host of `CORTENDESK_ID_SERVER` | Override only if hbbs/hbbr are reachable at a different address from inside the container. |
| `CORTENDESK_DOWNLOADS_MAX_MB` | `512` | Largest client installer you can upload. Applied to nginx and PHP at boot. |
| `CORTENDESK_SERVER_SECRET` | generated | Links the console and the ID server for [server access control](Server-Access-Control). Set it only when `hbbs` runs separately. |
| `CORTENDESK_ADMIN_USER` | `admin` | First-boot account only. |
| `CORTENDESK_ADMIN_PASSWORD` | `changeme` | First-boot account only. |
| `TRUSTED_PROXIES` | private ranges | Override if your proxy sits outside RFC1918. |

Most settings can also be changed later in **Settings** without restarting.

## What happens on first boot

1. Generates the server key pair into `/data/rustdesk` if there is not one
   already, and derives the ID server, relay address and public key from
   `APP_URL`.
2. Generates `APP_KEY` into `/data` if you did not supply one.
3. Waits for the database, then runs migrations.
4. Creates the admin account — a no-op once any user exists.
5. Renders the nginx config, pointing `/ws/id` and `/ws/relay` at the ID server
   and relay over loopback.
6. Starts `hbbs`, `hbbr`, php-fpm, nginx, and the Laravel scheduler.

Migrations run on every start, so upgrading is just a new image tag.

## TLS and the web client

Put a TLS-terminating proxy in front (Traefik, Caddy, nginx, Cloudflare). The
app honours `X-Forwarded-*`, so no extra configuration is needed beyond setting
`APP_URL`. The session cookie is marked Secure on HTTPS requests on its own.

The in-browser client needs `wss://`. The container bridges `/ws/id` and
`/ws/relay` to the ID server and relay over loopback, so your proxy only has to
forward port 8080 with WebSocket upgrade headers. `CORTENDESK_WS_*_URL` must be
the `wss://` URLs as the **browser** sees them, not the container's internal
address.

Caddy, which needs nothing else:

```
console.example.com {
    reverse_proxy localhost:8080
}
```

Traefik labels, an nginx server block, and what `TRUSTED_PROXIES` is actually
for: [Reverse proxy and TLS](Reverse-Proxy-and-TLS).

## Pointing devices at the console

On each RustDesk client, **Settings → Network**: set ID Server, Relay Server,
Key, and **API Server** to your console URL. Devices appear within one heartbeat
(about fifteen seconds). The console's Settings screen shows copy-paste values
for all four.

For unattended deployment, use an API token and the client's `--assign` flag.

## Upgrading

```bash
docker compose pull
docker compose up -d
```

Migrations run automatically on start. Back up the database first — see
[How to Upgrade](How-to-Upgrade).

## Backups

Two things matter:

- **The database** — everything except the app key.
- **`/data`** — holds the generated `APP_KEY`, and `/data/rustdesk` holds the
  **server key pair**. Lose the app key and encrypted values (SMTP password,
  OIDC client secret, 2FA secrets) cannot be decrypted even with a good database
  backup; lose `id_ed25519` and every existing client is locked out of
  connecting, with no way to accept both an old and a new key.

```bash
docker compose exec db mysqldump -u cortendesk -p cortendesk > cortendesk.sql
docker run --rm -v cortendesk-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/cortendesk-data.tar.gz /data
```

## Troubleshooting

**No devices appear.** The clients' API Server is not set to the console, or
they cannot reach it. Check Logs → Connections and the container log.

**Web client will not connect.** `CORTENDESK_WS_*_URL` must be `wss://` and must
be reachable from the browser. Check the browser console for a blocked
mixed-content or upgrade error.

**"Please provide a valid cache path" or permission errors on start.** The
`/data` volume is not writable. Recreate it rather than chowning by hand.

**Sign-in redirects back to the login page over HTTPS.** Make sure `APP_URL`
uses `https://` and your proxy sends `X-Forwarded-Proto`.

**419 Page Expired when signing in over HTTP.** `SESSION_SECURE_COOKIE=true`
makes the browser drop the session cookie on plain HTTP. Remove it, or use the
`https://` address. The login page shows a warning when this applies.

**Locked out of SSO or 2FA.** Break-glass paths exist:
`CORTENDESK_OIDC_DISABLED=true` in the environment, and
`docker compose exec cortendesk php artisan cortendesk:2fa-reset <username>`.

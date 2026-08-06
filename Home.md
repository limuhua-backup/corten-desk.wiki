# CortenDesk Wiki

A self-hosted web console for open-source RustDesk servers, with a native
in-browser client.

<img width="100%" alt="CortenDesk - A Rust Desk Pro Console Alternative made entriely for the Open Source Rust Desk Server, API Relay and Client hbbs/hbbr" src="https://github.com/user-attachments/assets/7eb7ad86-48f5-42ea-b2d6-662a2a8a1dab" />  

<br>CortenDesk does not replace `hbbs`/`hbbr`. It runs alongside them and speaks the same HTTP API stock RustDesk clients already use, so you point clients at it as their **API Server** — no patched client, no fork.

**New here?** [What CortenDesk is](What-CortenDesk-Is) covers what it does, what
it needs, and what it deliberately leaves to the RustDesk server.

## Install

Work down this list in order. A running RustDesk server is a prerequisite, not
part of CortenDesk.

- [RustDesk server in Docker](RustDesk-Server-in-Docker) — `hbbs` and `hbbr` from
  scratch: every port, the key, and the three things that usually go wrong
- [Install with Docker](Install-with-Docker) — the published image, Compose with
  MySQL, first boot
- [Install on a VM](Install-on-a-VM) — nginx, php-fpm and MySQL, without Docker
- [Reverse proxy and TLS](Reverse-Proxy-and-TLS) — Caddy, Traefik and nginx, the
  WebSocket paths, and trusted proxies
- [Web client and HTTPS](Web-Client-Requires-HTTPS) — what the in-browser
  client gains from TLS, and how to get a certificate on an internal network

## Upgrade

- [How to upgrade](How-to-Upgrade) — Docker and manual installs, and what to back
  up first
- [Releases and changelog](https://github.com/marcpope/cortendesk/releases)

## Features

What the console does, and how to set each part up.

| | |
|---|---|
| [Devices and device groups](Devices-and-Device-Groups) | Presence, aliases, folders, pre-registration, approval, recycle bin, custom columns, CSV export, bulk actions |
| [Users and access scoping](Users-and-Access-Scoping) | Who sees which devices, and how that carries into the client API |
| [Roles and delegated administration](Roles-and-Delegated-Administration) | Grant one screen without handing over the whole console |
| [Address books](Address-Books) | Shared books, share rules, tags — modern and legacy client APIs |
| [Strategies (device policies)](Strategies-(Device-Policies)) | Push client settings to devices over the heartbeat |
| [Web client](Web-Client) | The in-browser RustDesk client: video, audio, clipboard, file transfer |
| [Two-factor authentication](Two-Factor-Authentication) | TOTP, recovery codes, enforcement, and the break-glass reset |
| [Single sign-on (OIDC)](Single-Sign-On-(OIDC)) | Console and RustDesk client sign-in through your identity provider |
| [Audit logs](Audit-Logs) | Connections, file transfers, logins, alarms, console actions |
| [Email, invitations and password reset](Email-and-Invitations) | SMTP, inviting users, self-service reset, sign-in codes |
| [Automation API](Automation-API) | Scoped bearer tokens, the REST API, and `--assign` for unattended rollout |
| [Dashboard and active sessions](Dashboard-and-Active-Sessions) | Live stats, charts, and ending a session from the console |

## Documentation

- [Settings reference](Settings-Reference) — every setting, what it does, and its
  default
- [Command-line reference](Command-Line-Reference) — the artisan commands,
  including the break-glass ones
- [Importing from lejianwen/rustdesk-api](Importing-from-rustdesk-api) — migrate
  users, devices, address books and history
- [Troubleshooting](Troubleshooting) — devices not appearing, web client
  failures, sign-in problems, mail

## Help

- [Report an issue](https://github.com/marcpope/cortendesk/issues)

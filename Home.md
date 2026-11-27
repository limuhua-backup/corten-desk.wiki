# CortenDesk Wiki

A complete self-hosted replacement for the open-source RustDesk server — ID
server, relay and console in one image, with a native in-browser client.

<img width="100%" alt="CortenDesk - A Rust Desk Pro Console Alternative made entriely for the Open Source Rust Desk Server, API Relay and Client hbbs/hbbr" src="https://github.com/user-attachments/assets/7eb7ad86-48f5-42ea-b2d6-662a2a8a1dab" />  

<br>The image ships `hbbs` and `hbbr` alongside the console, so one container is the whole deployment. It speaks the same HTTP API stock RustDesk clients already use: point clients at it as their **API Server**, with no patched client. Prefer to run your own servers? Set `CORTENDESK_EMBEDDED_SERVER=false` and CortenDesk is the console alone.

**Always install the [latest release](https://github.com/marcpope/cortendesk/releases/latest).** The `latest` image tag tracks it, and every install page here uses it.

**New here?** [What CortenDesk is](What-CortenDesk-Is) covers what it does, what
it needs, and what it deliberately leaves to the RustDesk server.

## Install

Work down this list in order. The ID server and the relay ship inside the
CortenDesk image, so you don't need a separate RustDesk server first.

- [Install with Docker](Install-with-Docker) — the published image, Compose with
  MySQL, first boot, sizing for larger fleets
- [Moving to the bundled server](Moving-to-the-Bundled-Server) — already running
  `hbbs`/`hbbr`? Move them into the container and keep every device's ID and key
- [RustDesk server in Docker](RustDesk-Server-in-Docker) — only if you keep
  running `hbbs`/`hbbr` yourself: every port, the key, and the three things that
  usually go wrong
- [Install on a VM](Install-on-a-VM) — nginx, php-fpm and MySQL, without Docker
- [Reverse proxy and TLS](Reverse-Proxy-and-TLS) — Caddy, Traefik and nginx, the
  WebSocket paths, and trusted proxies
- [Web client and HTTPS](Web-Client-Requires-HTTPS) — what the in-browser
  client gains from TLS, and how to get a certificate on an internal network

## Upgrade

- [Backups](Backups) — daily, weekly or monthly archives of the database, settings
  and server files; off-site copies to FTP or S3; restore
- [How to upgrade](How-to-Upgrade) — Docker and manual installs, and what to back
  up first
- [Releases and changelog](https://github.com/marcpope/cortendesk/releases)

## Features

What the console does, and how to set each part up.

| | |
|---|---|
| [Devices and device groups](Devices-and-Device-Groups) | Presence, aliases, folders, the device page, pre-registration, approval, deleting and the recycle bin, custom columns, CSV export, bulk actions |
| [Users and access scoping](Users-and-Access-Scoping) | Who sees which devices, how that carries into the client API, and the user page |
| [Roles and delegated administration](Roles-and-Delegated-Administration) | Grant one screen without handing over the whole console |
| [Address books](Address-Books) | Shared books, share rules, tags — modern and legacy client APIs |
| [Strategies (device policies)](Strategies-(Device-Policies)) | Push client settings to devices over the heartbeat, with an impact preview, revision history and compliance |
| [Web client](Web-Client) | The in-browser RustDesk client: video, audio, voice calls, clipboard, file transfer, terminal, session controls, remembered settings |
| [Share links](Share-Links) | Send someone a link to one device; they connect from a browser and the person at the device accepts |
| [WebRTC connections](WebRTC-Connections) | RustDesk 1.5 direct connections over WebRTC: what the server does, turning it on, your own STUN and TURN servers |
| [Direct connections over UDP and IPv6](Direct-Connections-over-UDP-and-IPv6) | RustDesk 1.5 UDP hole punching and IPv6 peer-to-peer: turning it on, checking it, when it falls back |
| [Server access control](Server-Access-Control) | Approved devices only, incoming-only devices, LAN IP |
| [Client downloads](Client-Downloads) | Publish your custom builds on a public downloads page |
| [Updating clients](Updating-Clients) | What the client's auto-update does, what the console can and cannot do about it |
| [Notifications](Notifications) | Fleet and security events to Slack, Telegram and the rest via Apprise, with retries, offline grace and maintenance snoozes |
| [Fleet diagnostics](Diagnostics) | One page for "is everything up?", with a sanitized export |
| [Health checks](Health-Checks) | `/health/live` and `/health/ready` for load balancers and uptime monitors |
| [Two-factor authentication](Two-Factor-Authentication) | TOTP, recovery codes, enforcement, and the break-glass reset |
| [Single sign-on (OIDC)](Single-Sign-On-(OIDC)) | Console and RustDesk client sign-in through your identity provider |
| [SSO provider examples](SSO-Provider-Examples) | Step-by-step setup for Entra ID, Keycloak, Google Workspace and Authentik |
| [Audit logs](Audit-Logs) | Connections, session notes, file transfers, logins, alarms, console actions |
| [Languages](Languages) | The console in 13 languages, how each user picks one, and how to correct or add a translation |
| [Email, invitations and password reset](Email-and-Invitations) | SMTP, inviting users, self-service reset, sign-in codes |
| [Automation API](Automation-API) | Scoped bearer tokens, the REST API, and `--assign` for unattended rollout |
| [Dashboard and active sessions](Dashboard-and-Active-Sessions) | Live stats, charts, and ending a session from the console |
| [Monitoring](Monitoring) **2.0 beta** | Optional, off by default, and not needed for anything else. The CortenDesk Agent for Windows, macOS and Linux: health, inventory, what needs attention, RustDesk upgrades, OS updates and reboots. Very early, for testing only |

## Documentation

- [Settings reference](Settings-Reference) — every setting, what it does, and its
  default
- [Command-line reference](Command-Line-Reference) — the artisan commands,
  including the break-glass ones
- [Importing from lejianwen/rustdesk-api](Importing-from-rustdesk-api) — migrate
  users, devices, address books and history
- [Troubleshooting](Troubleshooting) — devices not appearing, web client
  failures, sign-in problems, mail
- [Community tools](Community-Tools) — tools other users built for
  CortenDesk, such as rdterm for a device terminal in your own terminal app

## Help

- [Report an issue](https://github.com/marcpope/cortendesk/issues)

## Sponsor CortenDesk

CortenDesk is free, with every feature included and no paid tier. If it saves
you time or money, a small [monthly or one-time sponsorship](https://github.com/sponsors/marcpope)
on GitHub Sponsors helps keep it going.

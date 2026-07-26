# CortenDesk Wiki

A self-hosted web console for RustDesk servers, with a native in-browser client.

## Features

- [Strategies (Device Policies)](Strategies-(Device-Policies)) — push client settings to devices
- [Single Sign-On (OIDC)](Single-Sign-On-(OIDC)) — console and RustDesk client sign-in via your identity provider
- [Two-Factor Authentication](Two-Factor-Authentication) — TOTP and recovery codes
- [Web client requires HTTPS](Web-Client-Requires-HTTPS) — why, and how to get a trusted certificate on an internal network

## Installing

- [RustDesk server in Docker](RustDesk-Server-in-Docker) — the prerequisite: hbbs and hbbr from scratch, every port, and the key
- [Install with Docker](Install-with-Docker) — the published image, Compose with MySQL, TLS and the web-client bridge
- [Install on a VM](Install-on-a-VM) — nginx + php-fpm + MySQL, no Docker
- [Reverse proxy and TLS](Reverse-Proxy-and-TLS) — Caddy, Traefik and nginx examples, the WebSocket paths, and trusted proxies

## Operations

- [How to Upgrade](How-to-Upgrade) — Docker and manual installs
- [Releases](https://github.com/marcpope/cortendesk/releases)
- [Report an issue](https://github.com/marcpope/cortendesk/issues)

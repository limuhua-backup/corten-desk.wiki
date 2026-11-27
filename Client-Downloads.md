# Client downloads

*Since 1.8.0.*

Upload the installers you build — with [Build Installers](Settings-Reference)
or any other way — and hand them out from the console itself, instead of a file
share or a USB stick.

Installed clients do not update from this page. The client's auto-update only
fetches stock releases from GitHub; see [Updating clients](Updating-Clients).

<img src="images/client-downloads.jpg" alt="Client Downloads screen with two uploaded builds, publish state, ordering and a sign-in page preview" width="100%">

## Publishing a build

**System → Client Downloads → Upload Build.** The platform is guessed from the
filename (`rustdesk-1.4.2-aarch64.apk` → Android) and can be overridden — a
renamed file cannot mislabel itself. Label, version and notes are yours to set.
Hide, reorder, replace or delete any build; every change lands in the console
audit trail.

Files are stored privately in the data volume, under a random name, with a
SHA-256 recorded so you can compare against what you built.

Only installer types are accepted: `exe`, `msi`, `msix`, `dmg`, `pkg`, `deb`,
`rpm`, `appimage`, `flatpak`, `apk`, `aab`, `ipa`, `zip`, `gz`, `xz` and `tgz`.
Anything else (an `.iso`, for example) is refused. *Since 1.23.2 the browser
refuses a wrong type or an oversize file before the upload starts, and the
upload shows its progress.*

## Where they appear

<img src="images/downloads-page.jpg" alt="Public downloads page listing the published builds grouped by platform" width="100%">

- **`/downloads`** — a public page you can link to anybody. No console account
  needed. Only published builds are visible; everything else 404s.
- **The sign-in page** shows a "Download the client" link when builds are
  published. Switch it off in **Settings → Server**.

Downloads stream as attachments with `nosniff`, so an uploaded file can never
execute in the browser. Both public routes are rate-limited. In the Docker
image nginx sends the file itself once the console has checked it is published
(*since 1.10.0*); a manual install streams it through PHP.

## Size limits

The default limit is 512 MB, set with `CORTENDESK_DOWNLOADS_MAX_MB`. The Docker
image applies it to its own nginx and PHP at boot. A reverse proxy in front has
its own limit (nginx defaults to 1 MB), so raise `client_max_body_size` there
too. A manual install needs nginx `client_max_body_size` and PHP
`upload_max_filesize`/`post_max_size` raised to match; past those the request
dies before CortenDesk can show an error. *512 MB since 1.10.0; 30 MB before.*

An upload has to finish within a time window that grows with the limit: one
hour at the default 512 MB, one more hour for every further 512 MB, up to a
day. *Since 1.23.2. Before that the window was one hour whatever the limit, so
a multi-gigabyte upload on a slow line failed after it had sent everything.*
A reverse proxy in front needs timeouts that allow the same.

## Related

- [Settings reference](Settings-Reference)
- [Roles and delegated administration](Roles-and-Delegated-Administration) — the
  screen follows the `setting` area

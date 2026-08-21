# Client downloads

*Since 1.8.0.*

Upload the installers you build — with [Build Installers](Settings-Reference)
or any other way — and hand them out from the console itself, instead of a file
share or a USB stick.

<img src="images/client-downloads.jpg" alt="Client Downloads screen with two uploaded builds, publish state, ordering and a sign-in page preview" width="100%">

## Publishing a build

**System → Client Downloads → Upload Build.** The platform is guessed from the
filename (`rustdesk-1.4.2-aarch64.apk` → Android) and can be overridden — a
renamed file cannot mislabel itself. Label, version and notes are yours to set.
Hide, reorder, replace or delete any build; every change lands in the console
audit trail.

Files are stored privately in the data volume, under a random name, with a
SHA-256 recorded so you can compare against what you built.

## Where they appear

<img src="images/downloads-page.jpg" alt="Public downloads page listing the published builds grouped by platform" width="100%">

- **`/downloads`** — a public page you can link to anybody. No console account
  needed. Only published builds are visible; everything else 404s.
- **The sign-in page** shows a "Download the client" link when builds are
  published. Switch it off in **Settings → Server**.

Downloads stream as attachments with `nosniff`, so an uploaded file can never
execute in the browser. Both public routes are rate-limited.

## Size limits

The whole chain has to allow the file: nginx (`client_max_body_size 32m`), PHP
(`upload_max_filesize`/`post_max_size` 32M), then the app limit
(`CORTENDESK_DOWNLOADS_MAX_KB`, 30 MB). Raise the outer ones first — past nginx
or PHP the request dies before CortenDesk can show an error.

## Related

- [Settings reference](Settings-Reference)
- [Roles and delegated administration](Roles-and-Delegated-Administration) — the
  screen follows the `setting` area

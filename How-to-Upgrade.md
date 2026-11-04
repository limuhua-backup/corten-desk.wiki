# How to Upgrade

CortenDesk keeps all of its state in the database (and, for the Docker image, in
a data volume), so upgrading is just replacing the application code and running
migrations. Your devices, users, address books, logs, and settings are
untouched.

Always check the [release notes](https://github.com/marcpope/cortendesk/releases)
for the version you're moving to first.

> **Still running separate `hbbs`/`hbbr` containers next to the console?**
> Upgrade as below, then follow
> [Moving to the bundled server](Moving-to-the-Bundled-Server) to bring them into
> the CortenDesk container.

---

## Docker

Your data lives in Docker volumes, not in the container, so replacing the
container is safe. Database migrations run automatically when the new container
starts.

### docker compose

```bash
docker compose pull
docker compose up -d
```

### docker run

Pull the new image and recreate the container with the same options and volumes
you started it with:

```bash
docker pull marcpope/cortendesk:latest
docker stop cortendesk && docker rm cortendesk
docker run -d --name cortendesk \
  -p 8080:8080 -p 21115-21117:21115-21117 -p 21116:21116/udp \
  -v cortendesk-data:/data \
  -e APP_URL=https://console.example.com \
  # ...the rest of your original -e flags...
  marcpope/cortendesk:latest
```

The `/data` volume keeps the app key and the server key pair; the database
volume keeps MySQL. Nothing in those volumes is removed by pulling a new image.

> Only `docker compose down -v` or `docker volume rm` deletes your data. A plain
> pull, stop, rm, and re-run never will.

---

## Without Docker (manual install)

From your CortenDesk directory:

```bash
git pull                                        # or download the new release and replace the files
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache route:cache view:cache
```

If you run php-fpm with OPcache and `validate_timestamps=0`, reload it so the
new code is picked up (use your PHP version in the service name):

```bash
sudo systemctl reload php8.5-fpm
```

Upgrading CortenDesk does not upgrade PHP. Keep PHP on a current patch release
with your package manager (`sudo apt upgrade`). The Docker image ships its own
PHP, so there a new image is the update.

That's it — reload the console in your browser (a hard refresh picks up new
assets, which are cache-busted automatically).

---

## Notes

- **The web client** (`public/rdclient/`) ships prebuilt in each release, so it
  updates along with everything else. No separate build step.
- **Behind a reverse proxy?** Nothing changes on upgrade. See the README's
  reverse-proxy section if you're setting one up.
- **Manual install on 1.10.0 or earlier, moving to 1.10.1 or later:** run
  `php artisan schedule:clear-cache` once after upgrading. It clears task locks
  that older releases could leave stuck. See
  [Command-line reference](Command-Line-Reference#clear-stuck-task-locks-after-upgrading-to-1101).
- **RustDesk 1.5.0 clients, moving to 1.11.0 or later:** earlier releases
  stored their audit records three times. Run
  `php artisan cortendesk:dedupe-audits` to see the copies, then add `--force`
  to remove them. See
  [Command-line reference](Command-Line-Reference#remove-duplicate-audit-records).
- **Moving to 1.20.0 (Server 1.4.0):** the built-in `hbbs` now stops with an
  error if `id_ed25519` exists but can't be read, instead of making a new key
  that every client rejects. If devices go offline after the upgrade and the
  container log shows a key error, check the owner and permissions of
  `/data/rustdesk/id_ed25519`. A
  `.pub` that doesn't match the private key is rewritten at start, with a
  warning.
- **Rollback:** re-deploy the previous version (pull the older image tag, or
  `git checkout` the previous release) and run migrations again. If a release
  ever ships a breaking migration it will be called out in its release notes;
  take a database backup before upgrading if you want a guaranteed rollback.

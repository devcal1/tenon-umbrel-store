# Tenon — Umbrel community app store

A private-use [Umbrel](https://umbrel.com) community app store holding the apps Tenon runs on its
own hardware. It contains eight apps: **Joinr Backup**, **Joinr Registry**, **Joinr Finance**,
**Joinr Crosscuts**, **AJD Design Manager**, **Joinr Setouts Dev**, **Scooch** and
**Raid Review**.

## ⚠️ Read this first

**Uninstalling an app deletes its data.** umbrelOS removes an app's data directory when the app is
uninstalled — no prompt, no undo:

- **Joinr Backup**: every backup it holds. Download the newest archive from the app's own page
  before you uninstall it, and keep a copy somewhere that is not this server.
- **Joinr Finance**: its database **and every backup of it**. Download the newest backup from
  Settings → Backups before you uninstall it, and keep a copy somewhere that is not this server.
- **Joinr Registry**: the stored images. Joinr Finance keeps running, but its next Update or a
  reinstall fails until a new version is released.
- **Joinr Crosscuts**: its database and every uploaded photo. The database is the whole live
  schedule, the user accounts and the audit log. Copy the app's data folder somewhere that is not
  this server before you uninstall it.
- **AJD Design Manager**: the practice database, every uploaded image **and the app's own nightly
  backups, which live inside the same folder**. Copy the app's data folder somewhere that is not
  this server before you uninstall it.
- **Joinr Setouts Dev**: its data folder, which today holds only the data's schema version and
  the marker recording the app's first start. Losing them costs nothing that matters yet — a
  reinstall writes both again, with a new first-start date — but it is still a deletion, and it
  will matter once the app keeps real work.
- **Scooch**: the photo booth database **and every guest photo**. Copy the app's data folder
  somewhere that is not this server before you uninstall it.
- **Raid Review**: every raid review, the attendance history and the guild link. Download a backup from
  the app's Settings before you uninstall it.

For the same reason, **the store id (`tenon`) and every app id (`tenon-joinr-backup`,
`tenon-joinr-registry`, `tenon-joinr-finance`, `tenon-joinr-crosscuts`,
`tenon-ajd-design-manager`, `tenon-joinr-setouts-dev`, `tenon-scooch`,
`tenon-raid-review`) are permanent**. Umbrel prefixes every
community app's id with its store's id and treats a change to either as uninstall-and-reinstall.
Renaming one line in this repository would destroy that app's data. The id `tenon-joinr-setouts`
is reserved for the real Joinr Setouts app, which is not in this store yet; the dev app's id is
deliberately different, so the two never share data.

## Adding it to your Umbrel

Umbrel dashboard → App Store → the `⋯` menu → **Community App Stores** → add:

```
https://github.com/devcal1/tenon-umbrel-store
```

## The apps

### Joinr Backup

**Joinr Backup** takes a weekly encrypted copy of the [Joinr](https://joinr.com.au) production
database and of the letterheads customers have uploaded to it — logos, banners and terms PDFs —
and keeps the newest sixteen on the server. One 7-Zip archive per run, AES-256, file names
encrypted too.

The files customers attach to quotes are kept beside the archives instead of inside them, in a
folder of separately encrypted files, because an attachment is uploaded once and never changed
where a letterhead is replaced in place. Each archive lists the attachments that existed when it
was taken and which file holds each one, so a full restore takes an archive and that folder
together.

It has a small status page — the last run, the next one, what each run took, the archives with a
download button, and a "Take a backup now" button — behind Umbrel's own login.

It needs four credentials placed in its data directory on the server before it can do anything.
They are put there over SSH, by a helper that runs on the operator's own machine, so that no
password travels through a browser or a chat window. Until they are there, the app's page says
which are missing and takes no backup.

Four further values are optional, placed the same way, and each one is off until it is there:

- `heartbeat-url`, the ping URL of a dead man's switch. Given one, the app pings it when a run
  starts and again when the run finishes, so that a server which has quietly stopped backing up is
  noticed by something other than this page.
- `nas-url` and `nas-password`, the address of an rsync folder to copy the finished archives and
  the attachments into, and its password. With both, every archive the far end is missing is sent
  after each run — so a fortnight with that machine switched off is put right by the first backup
  after it comes back on. Nothing there is ever deleted by this app.
- `nas-heartbeat-url`, a second dead man's switch for the copy alone, so that "the backup has
  stopped" and "the copy is not leaving the server" arrive as two different alarms.

With none of them the app behaves exactly as it did before they existed: it still takes and checks
its weekly backup, and nothing outside the server is watching it or holding a copy.

### Joinr Registry

**Joinr Registry** is a private Docker image registry that listens on the server's loopback only
(`127.0.0.1:4930`). Joinr Finance's image is built on the server and stored here, and Umbrel
installs and updates Joinr Finance from it. It has no web page (the Open button leads nowhere).
Nothing outside the server can reach it, and it runs on its own private Docker network, so other
apps' containers cannot reach it either.

- **Install it before Joinr Finance, and keep it running.** umbreld pulls every image at install
  and at update. An Update clicked while the registry is stopped stops Joinr Finance, bumps its
  manifest and only then fails the pull: the app stays stopped and Umbrel offers no Update to
  retry. As an app, the registry is started by Umbrel at every boot.
- Deleting images through its API is switched off, so a pinned version is never lost by accident.
- ⚠️ Uninstalling it deletes the stored images (see above).

### Joinr Finance

**Joinr Finance** is a self-hosted personal-wealth tracker: net worth, investments, cash and
budget, side income and dividends, super, property and loans, the monthly history and a FIRE
planner, with its own SQLite database in the app's data directory. Its source is the public
[joinr-fin](https://github.com/devcal1/joinr-fin) repository.

- **Backups:** a verified copy of the database every night at 02:30 (server time), keeping the
  newest copy of each of the last 14 days and of each of the last 12 months, plus copies taken by
  hand, before an import, before a restore and before an update. Settings → Backups lists them
  with a download button. ⚠️ They live in the app's data directory, so uninstalling the app
  deletes them (see above).
- **Copy to the NAS (optional):** every Sunday at 03:00 the app copies every backup it keeps to
  an rsync module on a NAS, only ever adding files, and proves each copy by listing the NAS back.
  It is off until its two files (the NAS address and password) are placed in the data directory
  over SSH with joinr-fin's `pnpm umbrel:nas-secrets` helper; umbrelOS Backups skip them.
- **Access:** no login of its own; Umbrel's login stays in front of every path. The app sits on a
  private Docker network that only Umbrel's app proxy joins, so other apps on the server cannot
  call it directly.
- **Where the image comes from:** not GitHub Container Registry. It is built on the Umbrel from
  the public joinr-fin repository and pushed to the Joinr Registry app on loopback; the compose
  file pins it by tag **and** digest.
- **Before you click Install or Update**, run `pnpm umbrel:status` in joinr-fin: it prints "Safe
  to click Update in Umbrel" only when the Joinr Registry app answers and holds the pinned digest.
- The operator's runbook (install, release, restore, rollback, troubleshooting) is joinr-fin's
  [`docs/deploy/RUNBOOK.md`](https://github.com/devcal1/joinr-fin/blob/main/docs/deploy/RUNBOOK.md).

### Joinr Crosscuts

**Joinr Crosscuts** is the TH Cabinets operations app: the schedule board that runs on the
workshop TV, the photo library, job records, user admin and an audit log, with a personal login
for each person and roles that decide who can do what. Its source is the public
[joinr-crosscuts](https://github.com/devcal1/joinr-crosscuts) repository, which builds the image
and publishes it to GitHub Container Registry; the compose file here pins it by tag **and**
digest.

- **Access:** it has its own login, so Umbrel's login is switched off in front of it
  (`PROXY_AUTH_ADD: "false"`, no whitelist). Umbrel's per-app **Require Umbrel login** toggle must
  stay **off**: on umbrelOS 2.0 it overrides the compose file and would put a second login in
  front of the first.
- **First run:** open `/setup.html` on port 4933 and create the admin account. The page stops
  working as soon as any user exists.
- **Data:** `data/db` (`photos.db`, the whole live schedule, and the pre-migration backups it
  writes beside it), `data/uploads` (photos) and `data/config`, laid out as the old TH Cabinets
  app's were, so cutover from that app is a file copy. ⚠️ Uninstalling the app deletes all of it
  (see above).

### AJD Design Manager

**AJD Design Manager** is the practice manager for AJ Interiors: projects, a practice-wide product
library, and room-by-room FF&E design documents with PDF export. Its source is the public
[ajd](https://github.com/devcal1/ajd) repository, whose `docker-publish` workflow builds the image
and publishes it to GitHub Container Registry; the compose file here pins it by tag **and**
digest.

- **Access:** it has one shared password and its own login, so Umbrel's login is switched off in
  front of it (`PROXY_AUTH_ADD: "false"`, no whitelist). Umbrel's per-app **Require Umbrel login**
  toggle must stay **off**: on umbrelOS 2.0 it overrides the compose file and would put a second
  login in front of the first. **Password:** the manifest sets `deterministicPassword: true`, so
  Umbrel generates a password per install, shows it, and passes it to the compose file as
  `$APP_PASSWORD` (not `$APP_SEED`, a different value; 1.0.0 used that by mistake and the displayed
  password never worked). That is the sign-in password until someone chooses their own under the
  app's Settings → Password; after that the app ignores the variable, so updates cannot overwrite
  the chosen one. There is no forgot-password flow.
- **Backups:** the app backs itself up every night at 2am (`TZ` is `Australia/Sydney`, set in the
  compose file because a container does not inherit the host's timezone), keeping 14, into
  `data/backups`. Settings (the small gear) lists them by date and restores any one; a restore
  restarts the container, which `restart: on-failure` brings straight back. Those backups are
  inside the app's data folder, so they are **not** a defence against uninstalling the app, and
  they only leave this server if Umbrel's own backup covers that folder.
- **Data:** `data/` holds `ajd.db` (and its `-wal`/`-shm` files), `uploads/` and `backups/`.
  ⚠️ Uninstalling the app deletes all of it (see above).

### Joinr Setouts Dev

**Joinr Setouts Dev** is the development build of Joinr Setouts, the joinery design program. It is
for trying builds on this Umbrel beside the real app, which does not exist yet; the real app will
have its own id and its own data. Its source is the private `devcal1/tenon-setouts` repository,
whose CI builds the image (amd64 only) and publishes it to GitHub Container Registry as the public
package `ghcr.io/devcal1/tenon-joinr-setouts`; the compose file here pins it by tag **and**
digest.

- **What it does today:** it shows a placeholder page with the app version. `/api/health` reports
  the version, the schema version of its data and the first-start marker (the version and time of
  the app's first start). Nothing else is built yet.
- **HTTPS:** the manifest sets `requiresHttps: true`, so the dashboard's Open button opens it over
  HTTPS. umbrelOS 2 carries plain HTTP and TLS on the same app port, with a certificate from its
  own local certificate authority, so the browser warns until that authority's certificate is
  installed on the PC.
- **Access:** it will do its own sign-in, so Umbrel's login is switched off in front of it
  (`PROXY_AUTH_ADD: "false"`, no whitelist). Umbrel's per-app **Require Umbrel login** toggle must
  stay **off**: on umbrelOS 2.0 it overrides the compose file and would put a second login in
  front of the app's own. **Today nothing is in front of it:** sign-in is not built yet, so anyone
  who can reach port 4935 sees the placeholder page.
- **Data:** `data/` holds `schema-version.json` and `first-start.json`, both written on first
  start. ⚠️ Uninstalling the app deletes it (see above); today that loses only those two files.

### Scooch

**Scooch** is the server behind the Scooch photo booths: the booth API, the admin portal, Postgres
and the guest photos. Its source is the public [tenon-booth](https://github.com/devcal1/tenon-booth)
repository.

- **Access:** the portal has no login of its own, so Umbrel's per-app **Require Umbrel login** must
  stay **on**. Only `/v1/*` (the booth API, where each booth has its own key) and `/health` skip it.
  The app sits on a private Docker network that only Umbrel's app proxy joins.
- **Where the image comes from:** built on the dev PC and pushed over SSH to the Joinr Registry app
  on loopback, so that app must be running before you click Install or Update. Release with
  tenon-booth's `infra/umbrel/release.sh`.
- **Backups:** nightly, encrypted, to a NAS, once set up (tenon-booth's `infra/README.md`).
- **Data:** `data/postgres`, `data/photos`, `data/backup` and `data/secrets`. ⚠️ Uninstalling the app
  deletes all of it (see above).

### Raid Review

**Raid Review** imports raid nights from Warcraft Logs, tracks attendance and kill participation, and
publishes raid reviews to a guild's raiders.

- **Access:** the admin has no login of its own, so Umbrel's per-app **Require Umbrel login** must stay
  **on**. Raiders use a separate read-only port through the app's own Cloudflare Tunnel, and it answers
  nothing without the guild link.
- **Where the image comes from:** built on the dev PC and pushed over SSH to the Joinr Registry app on
  loopback, so that app must be running before you click Install or Update.
- **Data:** `data/app` (the database and 14 daily copies) and `data/tunnel`. ⚠️ Uninstalling the app
  deletes all of it (see above).

## Ports

| Port | App | Notes |
|---|---|---|
| 4930 | Joinr Registry | host-only: bound to `127.0.0.1`, never published to the LAN |
| 4931 | Joinr Backup | through Umbrel's app proxy |
| 4932 | Joinr Finance | through Umbrel's app proxy |
| 4933 | Joinr Crosscuts | through Umbrel's app proxy; its own login |
| 4934 | AJD Design Manager | through Umbrel's app proxy; its own login |
| 4935 | Joinr Setouts Dev | through Umbrel's app proxy, over HTTPS; no login yet |
| 8640 | Scooch | through Umbrel's app proxy; `/v1/*` and `/health` skip the login |
| 8650 | Raid Review | Admin, behind Umbrel's login. |

Each was checked against every app manifest of every app store on the device and against the
host's listeners; joinr-fin's release script re-checks 4930 and 4932 before every release. 4933
was checked on 10 Oct 2026 against every manifest in getumbrel/umbrel-apps, this repository and
the TH Cabinets store; **the device's own listeners and its other stores still need checking at
install**. 4934 was chosen on 12 Oct 2026 as the next number after 4933 and checked against this
repository's manifests only: **it has not been checked against getumbrel/umbrel-apps, the TH
Cabinets store or the device, and still needs that check at install**. 4935 was checked on 25 Nov
2026 against all 403 manifests in getumbrel/umbrel-apps (commit `f8b4f29`), this repository and
the TH Cabinets store; **it was not checked against the device's own listeners or its other stores
before install**. The app was installed on the device on 25 Nov 2026 and runs there.

## What is in this repository, and what is not

```
umbrel-app-store.yml              the store's id and display name
tenon-joinr-backup/
  umbrel-app.yml                  the manifest — and `version:`, which is what makes Umbrel
                                  offer an update
  docker-compose.yml              the app_proxy service and the image, pinned by tag AND digest
  icon.svg                        the dashboard tile
  data/                           the data directory skeleton (.gitkeep files only)
tenon-joinr-registry/
  umbrel-app.yml                  the manifest (its version is the registry image's)
  docker-compose.yml              the registry image, pinned by tag AND digest, loopback only
  icon.svg                        the dashboard tile
  data/                           the storage skeleton (.gitkeep only)
tenon-joinr-finance/
  umbrel-app.yml                  the manifest — `version:` is the app version
  docker-compose.yml              app_proxy, the app on its private network, and the image from
                                  the loopback registry, pinned by tag AND digest
  icon.svg                        the dashboard tile
  data/                           the data directory skeleton: data/ and data/backups/
tenon-joinr-crosscuts/
  umbrel-app.yml                  the manifest — `version:` is the app version
  docker-compose.yml              app_proxy (Umbrel login off) and the image from ghcr.io, pinned
                                  by tag AND digest
  icon.svg                        the dashboard tile
  data/                           the data directory skeleton: db/, uploads/ and config/
                                  (.gitkeep only)
tenon-ajd-design-manager/
  umbrel-app.yml                  the manifest — `version:` is the app version
  docker-compose.yml              app_proxy (Umbrel login off) and the image from ghcr.io, pinned
                                  by tag AND digest
  icon.svg                        the dashboard tile
  data/                           the data directory skeleton (.gitkeep only)
tenon-joinr-setouts-dev/
  umbrel-app.yml                  the manifest — `version:` is the app version
  docker-compose.yml              app_proxy (Umbrel login off) and the image from ghcr.io, pinned
                                  by tag AND digest
  icon.svg                        the dashboard tile
  .gitignore                      keeps data out of git: directories and .gitkeep files only
  data/                           the data directory skeleton (.gitkeep only)
```

**This repository is public, so it holds no credential of any kind, and it never will.** It
carries only manifests, compose files, icons and empty data skeletons. Joinr Backup's source lives
in a private repository and its image is published to GitHub Container Registry, pinned here by
digest. Joinr Crosscuts' and AJD Design Manager's sources are public and their images are
published to GitHub Container Registry, pinned here by digest. Joinr Setouts Dev's source is
private (`devcal1/tenon-setouts`) but its image is public on GitHub Container Registry, pinned
here by digest. Joinr Finance's source is public and its image never leaves the Umbrel. Joinr
Registry runs the Distribution project's `registry` image from Docker Hub, pinned here by digest.

## Releasing

### Joinr Backup

1. The image is built and pushed from the private repository, which prints the new `@sha256:`
   digest.
2. Update the image line in `tenon-joinr-backup/docker-compose.yml` with the new tag and digest.
3. Bump `version:` in `tenon-joinr-backup/umbrel-app.yml` and write `releaseNotes:` — **an update
   Umbrel never offers is an update nobody gets**, and it is the manifest version it compares, not
   the image.
4. Push. Umbrel polls for changes roughly every five minutes.

### Joinr Finance

1. In joinr-fin: bump `version` in `package.json` (every image change is a new version), then
   `pnpm umbrel:release`. It ships the source to the Umbrel over SSH, builds the image there,
   pushes it to the Joinr Registry app, and writes the tag, the digest and `version:` into this
   clone — never committing. It refuses a new image without a new version.
2. Write `releaseNotes:` in `tenon-joinr-finance/umbrel-app.yml` for that version and review the
   diff.
3. Commit and push this repository. Umbrel polls for changes roughly every five minutes.
4. `pnpm umbrel:status` must print "Safe to click Update in Umbrel"; then click Update.

### Joinr Crosscuts

1. Push to `main` in joinr-crosscuts, after bumping `version` in `crosscuts/app/package.json`
   (every app-code change is a new version, and CI refuses a push without one). CI builds and
   smoke-tests both architectures, publishes the image, and prints the line to paste in its run
   summary: `image: ghcr.io/devcal1/crosscuts-web:<version>@sha256:<digest>`. A version tag is
   never rebuilt: CI fails if it already exists.
2. Paste that line over the `image:` line in `tenon-joinr-crosscuts/docker-compose.yml`.
3. Bump `version:` in `tenon-joinr-crosscuts/umbrel-app.yml` to the same version and write
   `releaseNotes:` — **an update Umbrel never offers is an update nobody gets**.
4. Push. Umbrel polls for changes roughly every five minutes. Then click Update.

### AJD Design Manager

1. In devcal1/ajd, push a tag `app-vX.Y.Z` (the `docker-publish` workflow builds the image and
   publishes `ghcr.io/devcal1/ajd-design-manager:X.Y.Z`). Read the manifest digest from the
   registry (`docker-content-digest` of `/v2/devcal1/ajd-design-manager/manifests/X.Y.Z`).
2. Paste `ghcr.io/devcal1/ajd-design-manager:X.Y.Z@sha256:<digest>` over the `image:` line in
   `tenon-ajd-design-manager/docker-compose.yml`.
3. Bump `version:` in `tenon-ajd-design-manager/umbrel-app.yml` to `X.Y.Z` and write
   `releaseNotes:` — **an update Umbrel never offers is an update nobody gets**.
4. Push. Umbrel polls for changes roughly every five minutes. Then click Update.

### Joinr Setouts Dev

1. In tenon-setouts, bump `version` in the root `package.json` (every app-code change is a new
   version, and CI refuses one on `main` without a bump), then merge to `main`. CI publishes the
   image and its run prints the line to paste:
   `image: ghcr.io/devcal1/tenon-joinr-setouts:<version>@sha256:<digest>`. A version tag is never
   rebuilt.
2. Paste that line over the `image:` line in `tenon-joinr-setouts-dev/docker-compose.yml`.
3. Bump `version:` in `tenon-joinr-setouts-dev/umbrel-app.yml` to the same version and write
   `releaseNotes:` — **an update Umbrel never offers is an update nobody gets**.
4. Push. Umbrel polls for changes roughly every five minutes. Then click Update.

### Joinr Registry

Only when its image moves: update the image line (tag and digest) in
`tenon-joinr-registry/docker-compose.yml` and `version:` in its manifest together, then push.

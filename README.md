# Lintuxer Apps — a third-party app store for ZimaOS

Apps that were installed on a real ZimaOS machine, started, and logged into
before they were listed here. Each app says what was measured and when.

## Add the store

ZimaOS → **App Store** → add a source, and paste:

```
https://chicohaager.github.io/zima-appstore/store.json
```

Or over the API, which is what the UI does underneath:

```bash
ZIMA=<zimaos-ip>
TOKEN=$(curl -s -X POST http://$ZIMA/v1/users/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"YOURUSER","password":"YOURPASSWORD"}' \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["data"]["token"]["access_token"])')

curl -s -X POST -H "Authorization: $TOKEN" -H 'Content-Type: application/json' \
  -d '{"url":"https://chicohaager.github.io/zima-appstore/store.json"}' \
  "http://$ZIMA/v3/app_store/repo"
```

The token goes in **raw**, without `Bearer` — that is not a typo, ZimaOS answers
`401 invalid or expired jwt` if you prefix it.

Removing it again: `GET /v3/app_store/repo` lists the stores with their ids,
`DELETE /v3/app_store/repo/{id}` removes one. Our id is
`io.github.chicohaager.lintuxer-apps`.

## Why a `store.json` and not a zip

Until 2026-07-26 this store shipped as a zip — a plain GitHub source archive,
the shape the BigBear store uses. **That route is closed for new sources.**

Measured on 2026-07-26 against ZimaOS v1.7.0-beta1: the App Store UI adds a
source through `POST /v3/app_store/repo`, and with a zip URL it answers

```
HTTP 400   {"message":"Unsupported import method."}
```

The same endpoint with a v2 `store.json` URL answers `HTTP 200` and registers the
store with `version: v2`, `transport: http`.

The old `POST /v2/app_management/appstore?url=<zip>` still works and still puts
the app into `GET /v2/app_management/apps` — but the source does **not** appear in
`GET /v3/app_store/repo`, so the new App Store UI never lists it. Those are two
separate registries; the zip sources that are still visible in the UI (BigBear)
were carried over once, they are not something a new store can join.

So this store is now built to the v2 protocol and published as static files.
`.github/workflows/release-store.yml` runs the official
`IceWhaleTech/build-appstore-action` on every push to `main` and deploys the
generated `dist/` to the `gh-pages` branch, which GitHub Pages serves.

## What is verified, and what is not

Measured on 2026-07-26 against ZimaOS v1.7.0-beta1, on a ZimaCube (amd64):

* The published files are the ones clients read: `store.json` and `index.json`
  answer `200` from GitHub Pages, and so do the app's `docker-compose.yml`,
  `meta.json` and `assets/icon.png` — fetched cache-busted, not from a browser
  that might have held an older copy.
* `POST /v3/app_store/repo` with the `store.json` URL answers `200` and the
  store lands in `GET /v3/app_store/repo` as
  `io.github.chicohaager.lintuxer-apps`, `version: v2`, `transport: http`.
* The sync is clean: the service journal reports `indexed_docs: 1` and no failed
  resource. (Registering a large foreign v2 store on the same machine reported
  `required_failed=300` — so the counter does say something.)
* Each app record now names its store. `GET /v3/app_store/hub/app/search?keyword=ninja`
  returns Invoice Ninja with `repo_id: io.github.chicohaager.lintuxer-apps`.
  That is the field the flat v2 catalog never had, and the reason the grouping
  works now.
* ✅ **The App Store UI renders the store as its own group** — clicked through in
  the browser, German locale: under "Gemeinschaftsläden" the sidebar lists
  `bigbeartechworld` and `Lintuxer Apps`, the group page shows the German store
  description from `store-config.json`, and Invoice Ninja appears with its icon,
  version `5.13.26` and an install button. This was the open question in the zip
  era; it is answered, and the answer was the protocol, not the metadata.
* Not verified: installing Invoice Ninja **from the store tile** on this machine.
  The app itself was installed and logged into on 2026-07-24, but through the
  compose, not through this store entry.
* **Everything here is English, deliberately.** App title, tagline, description
  and install tips carry `en_US` and nothing else, and so do the store's own name
  and description in `store-config.json`. The store reads the same to everyone
  who finds it, and no `*.de_DE.json` is generated at all.
* Loose end: our repo record reports `locales: []` where the official store
  reports 19. With a single-locale store that is now the expected answer rather
  than a puzzle, but it was already `[]` while German files were published, so
  the original question stays open.

## Layout

```text
Apps/<AppName>/
    docker-compose.yml   the app, with its x-casaos block — the only source of truth
    config.json          id, version and image; a leftover of the zip era,
                         only Invoice Ninja still carries one
category-list.json       the categories, taken from the official store
store-config.json        store identity: store_id, localized name and description
supported-languages.json locales the build may emit
scripts/build_dist.sh    the same build the CI runs, for local checking
.github/workflows/       validate on pull requests, publish to gh-pages on main
```

`dist/` is generated, never committed. What ZimaOS reads lives on the `gh-pages`
branch and is served at `https://chicohaager.github.io/zima-appstore`.

Build it yourself before pushing:

```bash
cp .env.example .env
./scripts/build_dist.sh          # writes ./dist
```

## Apps

| App | Version | Port | Verified |
| --- | --- | ---: | --- |
| [CasaDrop](Apps/CasaDrop/) | 2.5.5 | 8086 | 2026-11-24: updated 2.5.4 → 2.5.5 (chicohaager/casadrop:2.5.5); test instance on ZimaOS v1.8.1-beta1: 2.5.4 installed, then updated in place to 2.5.5 on the same data, 1 container(s) up, start page HTTP 302, released after the store maintainer's approval. Earlier: 2026-11-12: updated 2.5.3 → 2.5.4 (chicohaager/casadrop:2.5.4); test instance on ZimaOS v1.8.0: 2.5.3 installed, then updated in place to 2.5.4 on the same data, 1 container(s) up, start page HTTP 302, released after the store maintainer's approval. Earlier: 2026-10-05: 2.5.3 moves the runtime base image from alpine 3.21 to 3.24 (3.21 was close to end of support). The multi-arch image (tag 2.5.3, also `latest`) resolves on Docker Hub to manifest list `sha256:1deab3c9…` with amd64 `sha256:37ad1c8b…` and arm64 `sha256:5ad0b54b…`, confirmed by `imagetools inspect`. Earlier the same day 2.5.2 opens folder shares again for the recipient (the folder page showed "Failed to load folder contents."), translates the share, folder, receive and not-found pages into all 14 languages, and builds on Go 1.27.1. The multi-arch image (tag 2.5.2) resolves on Docker Hub to manifest list `sha256:75a16f0a…` with amd64 `sha256:d373bf7a…` and arm64 `sha256:1ed05c76…`, confirmed by `imagetools inspect`. Store install measured 2026-10-05 on ZimaOS v1.8.0-beta1 (ZimaBoard 2): source added through App Store → Community store → "+", CasaDrop shown as "Latest 2.5.3", plain Install → container `healthy`, `/healthz` 200, one setup token in the app's Logs view, setup completed in a real browser; behind a Pangolin tunnel a share downloaded with the same sha256 as the original. Note: editing the app through Manage → Save moves it to the Docker network `bridge`, so set `TRUSTED_PROXY` after that (the connector then arrives as 172.17.0.1). Before that, 2026-09-15: 2.5.1 makes SMTP encryption selectable (STARTTLS 587 / SSL-TLS 465 / None); the settings form previously always sent STARTTLS, so a provider that requires implicit TLS on port 465 could not be used. The fix was verified end-to-end in a real browser (German UI) against a binary built from this commit: choosing SSL/TLS stored `use_tls` with port 465, STARTTLS stored `use_starttls` with port 587, each confirmed through the SMTP config API and the SQLite row. The multi-arch image (tag 2.5.1) resolves on Docker Hub to manifest list `sha256:ea7bb29a…` with amd64 `sha256:7a60ecbe…` and arm64 `sha256:a19299b6…`, confirmed by `imagetools inspect`. The 2.5.1 image itself was not re-run on a ZimaOS host — the change is frontend-only on top of 2.5.0. 2.5.0 (2026-09-14, ZimaOS v1.7.1) added the activity log, resumable uploads and session management and was host-verified: run in a container it was `healthy`, `/api/events` and `/api/sessions` answered 200. Before that, 2.4.4 on ZimaOS v1.7.1 through the install API as an isolated copy: `running` after 6 s, `healthy`, 0 restarts, root read-only, five host folders `rw=false`, `/DATA/AppData` not mounted, `/healthz` `ok`, the setup page rendered in a real browser, one setup token in the log; removed afterwards, the shared image surviving the uninstall because Docker refuses to delete an image a running container uses |
| [Craft Suite](Apps/CraftSuite/) | 1.0.25 | 8088 | 2026-12-30: updated 1.0.24 → 1.0.25 (PhotoCraft 0.25.0); test instance on ZimaOS v1.8.1: 1.0.24 installed, then updated in place to 1.0.25 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-27: updated 1.0.23 → 1.0.24 (DeckCraft 0.21.0); test instance on ZimaOS v1.8.1: 1.0.23 installed, then updated in place to 1.0.24 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-25: updated 1.0.22 → 1.0.23 (LightCraft 0.24.0); test instance on ZimaOS v1.8.1: 1.0.22 installed, then updated in place to 1.0.23 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-21: updated 1.0.21 → 1.0.22 (EffectCraft 0.27.0); test instance on ZimaOS v1.8.1: 1.0.21 installed, then updated in place to 1.0.22 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-20: updated 1.0.20 → 1.0.21 (DesignCraft 0.23.0); test instance on ZimaOS v1.8.1: 1.0.20 installed, then updated in place to 1.0.21 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-18: updated 1.0.19 → 1.0.20 (CADCraft 0.22.1); test instance on ZimaOS v1.8.1: 1.0.19 installed, then updated in place to 1.0.20 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-14: updated 1.0.18 → 1.0.19 (LightCraft 0.23.0; FROM nginx:1.30-alpine@sha256:83cc137be6094da4a311e2882a048eb15d463ff06250f4c05dd611d27468bdce); test instance on ZimaOS v1.8.1: 1.0.18 installed, then updated in place to 1.0.19 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-11: updated 1.0.17 → 1.0.18 (PhotoCraft 0.24.6); test instance on ZimaOS v1.8.1: 1.0.17 installed, then updated in place to 1.0.18 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-10: updated 1.0.16 → 1.0.17 (FROM nginx:1.30-alpine@sha256:f0727776f9401cbf050049551a438f4a5343b007220b14c9432af54a0bb9a849); test instance on ZimaOS v1.8.1: 1.0.16 installed, then updated in place to 1.0.17 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-09: updated 1.0.15 → 1.0.16 (PhotoCraft 0.24.4); test instance on ZimaOS v1.8.1: 1.0.15 installed, then updated in place to 1.0.16 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-08: updated 1.0.14 → 1.0.15 (PhotoCraft 0.24.3); test instance on ZimaOS v1.8.1: 1.0.14 installed, then updated in place to 1.0.15 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-07: updated 1.0.13 → 1.0.14 (PhotoCraft 0.24.2; FilmCraft 0.21.1); test instance on ZimaOS v1.8.1: 1.0.13 installed, then updated in place to 1.0.14 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-06: updated 1.0.12 → 1.0.13 (PhotoCraft 0.24.1); test instance on ZimaOS v1.8.1: 1.0.12 installed, then updated in place to 1.0.13 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-03: updated 1.0.11 → 1.0.12 (PdfCraft 0.23.2); test instance on ZimaOS v1.8.1: 1.0.11 installed, then updated in place to 1.0.12 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-01: updated 1.0.10 → 1.0.11 (PdfCraft 0.23.1); test instance on ZimaOS v1.8.1-beta1: 1.0.10 installed, then updated in place to 1.0.11 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-30: updated 1.0.9 → 1.0.10 (EffectCraft 0.26.0); test instance on ZimaOS v1.8.1-beta1: 1.0.9 installed, then updated in place to 1.0.10 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-29: updated 1.0.8 → 1.0.9 (LightCraft 0.22.0; FilmCraft 0.21.0; DesignCraft 0.22.0; DeckCraft 0.20.0; GridCraft 0.20.0; CADCraft 0.21.0); test instance on ZimaOS v1.8.1-beta1: 1.0.8 installed, then updated in place to 1.0.9 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-26: updated 1.0.7 → 1.0.8 (DeckCraft 0.19.1; FROM nginx:1.30-alpine@sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3); test instance on ZimaOS v1.8.1-beta1: 1.0.7 installed, then updated in place to 1.0.8 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-24: updated 1.0.6 → 1.0.7 (EffectCraft 0.25.1; DesignCraft 0.21.1; FROM nginx:1.30-alpine@sha256:8eb2b5540eae779603cc3db84b3986a15ecb5308b54303146eee9837c137b51a); test instance on ZimaOS v1.8.1-beta1: 1.0.6 installed, then updated in place to 1.0.7 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-23: updated 1.0.5 → 1.0.6 (PdfCraft 0.22.0); test instance on ZimaOS v1.8.1-alpha1: 1.0.5 installed, then updated in place to 1.0.6 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-20: updated 1.0.4 → 1.0.5 (FROM nginx:1.30-alpine@sha256:caf4e1e032a20f9c3c5e28fc7f25ffd768ad8677b4975c54193075997b3a97e3); test instance on ZimaOS v1.8.1-alpha1: 1.0.4 installed, then updated in place to 1.0.5 on the same data, 1 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-11-12: updated 1.0.3 → 1.0.4 (PhotoCraft 0.23.1; LightCraft 0.21.1; FilmCraft 0.20.1; EffectCraft 0.24.1; DesignCraft 0.20.1; DeckCraft 0.18.1; GridCraft 0.19.1; PdfCraft 0.21.1; CADCraft 0.20.1); test instance on ZimaOS v1.8.0: 1.0.3 installed, then updated in place to 1.0.4 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-10: updated 1.0.2 → 1.0.3 (PhotoCraft 0.22.0; LightCraft 0.20.0; FilmCraft 0.19.0; EffectCraft 0.23.1; DesignCraft 0.19.0; DeckCraft 0.17.0; GridCraft 0.18.0; PdfCraft 0.20.0; CADCraft 0.19.0); test instance on ZimaOS v1.8.0: 1.0.2 installed, then updated in place to 1.0.3 on the same data, 1 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-11-02: updated 1.0.1 → 1.0.2 (PhotoCraft 0.19.0; LightCraft 0.17.0; FilmCraft 0.16.0; EffectCraft 0.20.0; DesignCraft 0.16.0; DeckCraft 0.14.1; GridCraft 0.15.0; PdfCraft 0.17.0; CADCraft 0.16.0); test instance on ZimaOS v1.8.0: 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-10-12: updated 1.0.0 → 1.0.1 (PdfCraft 0.7.1; CADCraft 0.6.2); test instance on ZimaOS v1.8.0-beta2: 1 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-10-12 on ZimaOS v1.8.0-beta2 (amd64): one nginx serving the official web builds of nine Craft apps — PhotoCraft 0.7.0, LightCraft 0.6.0, FilmCraft 0.6.0, EffectCraft 0.8.0, DesignCraft 0.6.0, DeckCraft 0.5.0, GridCraft 0.5.0, PdfCraft 0.6.0, CADCraft 0.5.0 — each release zip checked against its release's `SHA256SUMS.txt` before the build. `healthy`, 0 restarts, root read-only, all capabilities dropped, `no-new-privileges`, running as `nginx`. The start page and all nine paths answer 200, `.wasm` is served as `application/wasm` with gzip, files with a content hash are cached `immutable` and fixed-name files `no-cache` (as LightCraft, FilmCraft and EffectCraft require). Every app was opened in Chromium over plain HTTP and its interface checked by eye on a screenshot; the only failed request is PhotoCraft's optional `fonts/manifest.txt`. Without HTTPS there is no WebGPU (the apps report the WebGL backend), no clipboard and no OPFS — LightCraft and EffectCraft then keep their data in IndexedDB. All apps share one origin: measured per app in a fresh browser profile, only PdfCraft writes a generic key (`egui_memory_ron`), every other key carries the app's name. `lightcraft-web-0.6.0.zip` upstream contains about 118 MB of Cargo build leftovers including ELF build scripts; the build drops them and fails if any ELF file remains. Named Craft Suite, not ArtCraft: the ArtCraft name and logo are trademarks that may not appear in another product's store listing (`docs/brand/LICENSE-brand.txt`); the icon is made of four app icons (MIT OR Apache-2.0). The multi-arch build (amd64 + arm64) ran green. Not verified: arm64 on real hardware, HTTPS, and a store install of this exact listing |
| [Gitea](Apps/Gitea/) | 1.27.3 | 3020 | 2026-10-12: updated 1.27.0 → 1.27.3 (gitea/gitea:1.27.3); test instance on ZimaOS v1.8.0-beta2: 4 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-07-25 on ZimaOS v1.7.0-beta1: four containers, runner registers itself, a real Actions run green *and* one deliberately red (`conclusion: failure`), `actions/checkout@v4` and `actions/setup-node@v4` from the marketplace green. Isolation measured, not assumed: inside a job `docker ps -a` shows only the job's own container, and `docker version` reports the inner daemon |
| [Invoice Ninja](Apps/InvoiceNinja/) | 5.14.3 | 8012 | 2026-12-30: updated 5.14.1 → 5.14.3 (invoiceninja/invoiceninja-debian:5.14.3); test instance on ZimaOS v1.8.1: 5.14.1 installed, then updated in place to 5.14.3 on the same data, 4 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-28: updated 5.14.0 → 5.14.1 (invoiceninja/invoiceninja-debian:5.14.1); test instance on ZimaOS v1.8.1-beta1: 5.14.0 installed, then updated in place to 5.14.1 on the same data, 4 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-25: updated 5.13.56 → 5.14.0 (invoiceninja/invoiceninja-debian:5.14.0); test instance on ZimaOS v1.8.1-beta1: 5.13.56 installed, then updated in place to 5.14.0 on the same data, 4 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-20: updated 5.13.54 → 5.13.56 (invoiceninja/invoiceninja-debian:5.13.56); test instance on ZimaOS v1.8.1-alpha1: 5.13.54 installed, then updated in place to 5.13.56 on the same data, 4 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-19: updated 5.13.53 → 5.13.54 (invoiceninja/invoiceninja-debian:5.13.54); test instance on ZimaOS v1.8.1-alpha1: 5.13.53 installed, then updated in place to 5.13.54 on the same data, 4 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-02: updated 5.13.50 → 5.13.53 (invoiceninja/invoiceninja-debian:5.13.53); test instance on ZimaOS v1.8.0: 4 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-10-22: updated 5.13.47 → 5.13.50 for PHP2Shell (CVE-2026-109618/-109619): image ships PHP 8.5.12 (5.13.49 measured 8.5.11); test instance on ZimaOS: 4 container(s) up, app `healthy`, start page HTTP 200. Earlier: 2026-10-12: updated 5.13.26 → 5.13.47 (invoiceninja/invoiceninja-debian:5.13.47); test instance on ZimaOS v1.8.0-beta2: 4 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-07-24 on ZimaOS v1.7.0-beta1: four containers up, app container `healthy`, `/health` returning `{"status":"ok"}`, tile in the grid, admin login through the browser to the dashboard |
| [Kopia](Apps/Kopia/) | 0.23.1 | 51515 | 2026-08-13/14 on ZimaOS v1.7.1-beta1: installed from this exact file, tile after 9 s, `healthy`, `Config.Cmd` exactly the five arguments written here, image `RepoDigest` matching the pin. All five mounts landed, and the read-only one is real rather than decorative: a write into `/data` is refused with "Read-only file system" while the same write into `/repository` succeeds. Then the whole point, end to end — a filesystem repository created (AES256-GCM / BLAKE2B-256-128, real blobs on disk), a folder snapshotted, and the files read back out of the encrypted repository carry the **same sha256** as the originals, with the negative control that a deliberately altered byte makes that comparison fail. Snapshots were driven both through the web UI and through the CLI. As shipped it answers `401` to every request until the three password variables are set — locked, not exposed. Not verified: arm64, a cloud repository (S3/B2/SFTP), `kopia mount` restores (needs FUSE and `SYS_ADMIN`, deliberately not granted), and scheduled snapshots over time |
| [MediaCMS](Apps/MediaCMS/) | 9.10.3 | 8010 | 2026-12-25: updated 9.10.2 → 9.10.3 (9.10.3 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.10.3)); test instance on ZimaOS v1.8.1: 9.10.2 installed, then updated in place to 9.10.3 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-18: updated 9.10.1 → 9.10.2 (9.10.2 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.10.2)); test instance on ZimaOS v1.8.1: 9.10.1 installed, then updated in place to 9.10.2 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-10: updated 9.9.3 → 9.10.1 (9.10.1 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.10.1)); test instance on ZimaOS v1.8.1: 9.9.3 installed, then updated in place to 9.10.1 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-06: updated 9.9.1 → 9.9.3 (9.9.3 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.9.3)); test instance on ZimaOS v1.8.1: 9.9.1 installed, then updated in place to 9.9.3 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-05: updated 9.8.8 → 9.9.1 (9.9.1 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.9.1)); test instance on ZimaOS v1.8.1: 9.8.8 installed, then updated in place to 9.9.1 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-04: updated 9.8.3 → 9.8.8 (9.8.8 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.8.8)); test instance on ZimaOS v1.8.1: 9.8.3 installed, then updated in place to 9.8.8 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-03: updated 9.7.0 → 9.8.3 (9.8.3 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.8.3)); test instance on ZimaOS v1.8.1: 9.7.0 installed, then updated in place to 9.8.3 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-26: updated 9.6.1 → 9.7.0 (9.7.0 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.7.0)); test instance on ZimaOS v1.8.1-beta1: 9.6.1 installed, then updated in place to 9.7.0 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-20: updated 9.5.1 → 9.6.1 (9.6.1 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.6.1)); test instance on ZimaOS v1.8.1-alpha1: 9.5.1 installed, then updated in place to 9.6.1 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-19: updated 9.4.0 → 9.5.1 (9.5.1 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.5.1); postgres:17.12-alpine); test instance on ZimaOS v1.8.1-alpha1: 9.4.0 installed, then updated in place to 9.5.1 on the same data, 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-02: updated 9.2.1 → 9.4.0 (9.4.0 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.4.0); postgres:17.11-alpine); test instance on ZimaOS v1.8.0: 6 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-10-12: updated 8.3.4 → 9.2.1 (9.2.1 (Image bleibt :latest, Upstream mediacms-io/mediacms v9.2.1); postgres:17.11-alpine); test instance on ZimaOS v1.8.0-beta2: 6 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-08-19 on ZimaOS v1.7.1-beta1: six containers from this file (only the four documented values changed), db and redis `healthy`, `migrations` exited 0, and the portal signed into **in a real browser** — "Erfolgreich als admin@localhost angemeldet", superuser menus rendered. The reason this entry exists in a usable state at all is a fault that no status check sees: the bundled nginx forwards the Host header without the port, so on any published port other than 80 everything Django derives from it is wrong. That broke three things at once — every POST answered 403 (no login, no upload, no comment), the frontend shipped a portless API base so its XHRs went to port 80 and were refused by CORS, and the canonical link pointed at the wrong server. Verifying the login with `curl` passes, because curl sends no `Origin` header; it only failed on the first real click. Repaired at the cause, with the control that a **foreign** origin still gets 403. Two more things upstream's compose supplies through a bind mount of its own git checkout, which no packaged install has: the Django `SECRET_KEY` (otherwise regenerated per container and per recreate, logging everyone out on each update) and the default avatar `userlogos/user.jpg`, which `.dockerignore` keeps out of the image — both handled here. `/static` deliberately has no mount: measured, a bind leaves 0 files there where the image has 374 (68 MB), which would serve the portal as unstyled HTML while every container reports healthy. Then the whole point, end to end: a 90-second clip uploaded through the browser and played back. Read out of the running installation afterwards rather than assumed — `encoding_status: success`, **six renditions** (144p through 1080p) each `success` at `progress: 100`, plus HLS with 13 playlists and 138 segments, 165 files and 25 MB sitting in the bind mount owned by `www-data`. The view counter stands at 4, and it is incremented by exactly the `…/action/watch` call that CORS was refusing before the fix. **amd64 only** — upstream publishes no arm64 image, so this will not run on a ZimaBoard. Not verified: behaviour behind an HTTPS reverse proxy, and a second installation on a different host |
| [Movies-Cast](Apps/MoviesCast/) | 0.28.0 | 8097 | 2026-11-28: updated 0.27.0 → 0.28.0 (ghcr.io/chicohaager/movies-cast:0.28.0); test instance on ZimaOS v1.8.1-beta1: 0.27.0 installed, then updated in place to 0.28.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. |
| [NextExplorer](Apps/NextExplorer/) | 4.0.1 | 3000 | 2026-11-02: updated 3.1.0 → 4.0.1 (4.0.1 (Image bleibt :latest, Upstream nxzai/NextExplorer v4.0.1)); test instance on ZimaOS v1.8.0: 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-10-12: updated 2.2.7 → 3.1.0 (3.1.0 (Image bleibt :latest, Upstream nxzai/NextExplorer v3.1.0)); test instance on ZimaOS v1.8.0-beta2: 1 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-07-25 on ZimaOS v1.7.0-beta1: `running` after 18 s, `healthy`, no placeholder left in the environment. `GET /api/volumes` returned exactly the four mounted shares and `GET /api/browse/Media` listed the same entries as `ls` on the host — so it reads the share, not a cache. A folder created through the API appeared on the host with the ownership `PUID`/`PGID` asked for, and was removed again |
| [ONLYOFFICE Docs](Apps/ONLYOFFICE/) | 9.4.0.1 | 8090 | 2026-08-07 on ZimaOS v1.7.0: installed from this exact file, tile after 3 s, `healthy`, 0 restarts. The engine was measured, not the status page: a JWT-signed conversion through `/ConvertService.ashx` returned `endConvert: true` and the downloaded .docx carries the source text — with the negative control that the same request signed with a wrong secret is refused (`checkJwt error: invalid signature`). The editor was then opened in a browser through the image's built-in test example, text typed, "All changes saved"; that service was started at runtime and stopped again — this file does not enable it. Not verified: arm64, HTTPS, and an actual third-party connector |
| [Pterodactyl](Apps/Pterodactyl/) | 1.15.3 | 8080 | 2026-12-08: updated 1.15.2 → 1.15.3 (ghcr.io/pterodactyl/panel:v1.15.3; ghcr.io/pterodactyl/wings:v1.13.6); test instance on ZimaOS v1.8.1: 1.15.2 installed, then updated in place to 1.15.3 on the same data, 5 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-13: updated 1.15.2 → 1.15.2 (ghcr.io/pterodactyl/wings:v1.13.5); test instance on ZimaOS v1.8.1-alpha1: 1.15.2 installed, then updated in place to 1.15.2 on the same data, 5 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-10-22: panel updated v1.14.1 → v1.15.2 for PHP2Shell (CVE-2026-109618/-109619): image ships PHP 8.3.36 (v1.15.1 measured 8.3.33); test instance on ZimaOS: panel, wings, database, cache up, panel HTTP 200. Wings v1.13.1 → v1.13.4 (upstream fixes: master-key reset propagation, log rotation); test instance runs wings v1.13.4, 0 restarts, no error lines in its log. Earlier: 2026-10-12: wings now creates its game-server network in 10.213.37.0/24 (`WINGS_SUBNET`/`WINGS_GATEWAY`, written by the provision container). Wings' own default, 172.18.0.0/16, lies inside Docker's default address pool; on ZimaOS v1.8.0-beta2 with that range already taken, wings restarted forever with "Pool overlaps with other one on this address space". Measured A/B with 172.18.0.0/16 deliberately occupied: the previous file kept wings restarting (4 "Pool overlaps" lines, network never created), this file brought wings up with `pterodactyl_nw` at 10.213.37.0/24 and no restart in the 60 s after setup. Applies to new installs only — an existing `config.yml` is left alone. Not re-measured: node heartbeat in the panel and a game server start. Earlier: 2026-07-24 on ZimaOS v1.7.0-beta1: panel and wings as one app, the node wires itself up, a Minecraft server actually started (`Done (5.404s)!`, confirmed from outside over the game protocol), then removed without trace |
| [slskd](Apps/slskd/) | 0.26.2 | 5030 | 2026-11-02: updated 0.26.1 → 0.26.2 (slskd/slskd:0.26.2); test instance on ZimaOS v1.8.0: 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-10-12: updated 0.26.0 → 0.26.1 (slskd/slskd:0.26.1); test instance on ZimaOS v1.8.0-beta2: 1 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-07-28 on ZimaOS v1.7.0-beta1: installed, signed into the web UI, and measured working as SoulSync's download backend — including that SoulSync's container can actually reach this one. Still running healthy on 2026-07-30. The shipped password and API key were replaced by obvious placeholders for this listing and were not re-run; the key satisfies upstream's documented 16–255 character rule |
| [SoulSync](Apps/SoulSync/) | 3.8.1 | 8008 | 2027-01-02: updated 3.8.0 → 3.8.1 (boulderbadgedad/soulsync:3.8.1); test instance on ZimaOS v1.8.1: 3.8.0 installed, then updated in place to 3.8.1 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2027-01-01: updated 3.7.5 → 3.8.0 (boulderbadgedad/soulsync:3.8.0); test instance on ZimaOS v1.8.1: 3.7.5 installed, then updated in place to 3.8.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-25: updated 3.7.4 → 3.7.5 (boulderbadgedad/soulsync:3.7.5); test instance on ZimaOS v1.8.1: 3.7.4 installed, then updated in place to 3.7.5 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-19: updated 3.7.3 → 3.7.4 (boulderbadgedad/soulsync:3.7.4); test instance on ZimaOS v1.8.1: 3.7.3 installed, then updated in place to 3.7.4 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-13: updated 3.7.2 → 3.7.3 (boulderbadgedad/soulsync:3.7.3); test instance on ZimaOS v1.8.1: 3.7.2 installed, then updated in place to 3.7.3 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-07: updated 3.7.1 → 3.7.2 (boulderbadgedad/soulsync:3.7.2); test instance on ZimaOS v1.8.1: 3.7.1 installed, then updated in place to 3.7.2 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-02: updated 3.7.0 → 3.7.1 (boulderbadgedad/soulsync:3.7.1); test instance on ZimaOS v1.8.1-beta1: 3.7.0 installed, then updated in place to 3.7.1 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-28: updated 3.6.9 → 3.7.0 (boulderbadgedad/soulsync:3.7.0); test instance on ZimaOS v1.8.1-beta1: 3.6.9 installed, then updated in place to 3.7.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-22: updated 3.6.8 → 3.6.9 (boulderbadgedad/soulsync:3.6.9); test instance on ZimaOS v1.8.1-alpha1: 3.6.8 installed, then updated in place to 3.6.9 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-20: updated 3.6.7 → 3.6.8 (boulderbadgedad/soulsync:3.6.8); test instance on ZimaOS v1.8.1-alpha1: 3.6.7 installed, then updated in place to 3.6.8 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-19: updated 3.6.6 → 3.6.7 (boulderbadgedad/soulsync:3.6.7); test instance on ZimaOS v1.8.1-alpha1: 3.6.6 installed, then updated in place to 3.6.7 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-15: updated 3.6.5 → 3.6.6 (boulderbadgedad/soulsync:3.6.6); test instance on ZimaOS v1.8.1-alpha1: 3.6.5 installed, then updated in place to 3.6.6 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-13: updated 3.6.4 → 3.6.5 (boulderbadgedad/soulsync:3.6.5); test instance on ZimaOS v1.8.1-alpha1: 3.6.4 installed, then updated in place to 3.6.5 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-11: updated 3.6.1 → 3.6.4 (boulderbadgedad/soulsync:3.6.4); test instance on ZimaOS v1.8.0: 3.6.1 installed, then updated in place to 3.6.4 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-02: updated 3.5.3 → 3.6.1 (boulderbadgedad/soulsync:3.6.1); test instance on ZimaOS v1.8.0: 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-10-12: updated 3.1.9 → 3.5.3 (boulderbadgedad/soulsync:3.5.3); test instance on ZimaOS v1.8.0-beta2: 1 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-07-28 on ZimaOS v1.7.0-beta1: `healthy`, 0 restarts, all eleven mounts present and writable as uid 1000, config seeded and migrations run, web UI driven in the browser (wizard → dashboard, "Media scan completed"), tile carrying SoulSync's own logo checked by eye. Still running healthy on 2026-07-30 with slskd wired in. Not verified: an actual Soulseek download, the OAuth round-trip, arm64 |
| [Superfile](Apps/Superfile/) | 1.6.1 | 7682 | 2026-12-04: updated 1.6.1 → 1.6.1 (FROM alpine:3.25); test instance on ZimaOS v1.8.1: 1.6.1 installed, then updated in place to 1.6.1 on the same data, 1 container(s) up, start page HTTP 401, released automatically after the test passed. Earlier: 2026-11-21: updated 1.6.0 → 1.6.1 (SUPERFILE_VERSION=1.6.1); test instance on ZimaOS v1.8.1-alpha1: 1.6.0 installed, then updated in place to 1.6.1 on the same data, 1 container(s) up, start page HTTP 401, released automatically after the test passed. Earlier: 2026-10-12: updated 1.6.0 → 1.6.0 (NERD_FONTS_VERSION=3.5.1; FROM alpine:3.24); test instance on ZimaOS v1.8.0-beta2: 1 container(s) up, start page HTTP 401, released after the store maintainer's approval. Earlier: 2026-07-26 on ZimaOS v1.7.0-beta1: a terminal file manager served over ttyd, installed and then *operated* in the browser — a file created through the interface and found again on the host, then deleted. Nerd-Font glyphs checked on the rendered screen, not by asking the font API |
| [Ubooquity](Apps/Ubooquity/) | 3.1.0 | 2202, 2203 | 2026-12-30: updated 3.1.0 → 3.1.0 (lscr.io/linuxserver/ubooquity:3.1.0-ls105); test instance on ZimaOS v1.8.1: 3.1.0 installed, then updated in place to 3.1.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-25: updated 3.1.0 → 3.1.0 (lscr.io/linuxserver/ubooquity:3.1.0-ls104); test instance on ZimaOS v1.8.1: 3.1.0 installed, then updated in place to 3.1.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-18: updated 3.1.0 → 3.1.0 (lscr.io/linuxserver/ubooquity:3.1.0-ls103); test instance on ZimaOS v1.8.1: 3.1.0 installed, then updated in place to 3.1.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-10: updated 3.1.0 → 3.1.0 (lscr.io/linuxserver/ubooquity:3.1.0-ls102); test instance on ZimaOS v1.8.1: 3.1.0 installed, then updated in place to 3.1.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-12-03: updated 3.1.0 → 3.1.0 (lscr.io/linuxserver/ubooquity:3.1.0-ls101); test instance on ZimaOS v1.8.1: 3.1.0 installed, then updated in place to 3.1.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-25: updated 3.1.0 → 3.1.0 (lscr.io/linuxserver/ubooquity:3.1.0-ls100); test instance on ZimaOS v1.8.1-beta1: 3.1.0 installed, then updated in place to 3.1.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-11: updated 3.1.0 → 3.1.0 (lscr.io/linuxserver/ubooquity:3.1.0-ls99); test instance on ZimaOS v1.8.0: 3.1.0 installed, then updated in place to 3.1.0 on the same data, 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-11-02: updated 3.1.0 → 3.1.0 (lscr.io/linuxserver/ubooquity:3.1.0-ls98); test instance on ZimaOS v1.8.0: 1 container(s) up, start page HTTP 200, released automatically after the test passed. Earlier: 2026-10-12: updated 3.1.0 → 3.1.0 (lscr.io/linuxserver/ubooquity:3.1.0-ls95); test instance on ZimaOS v1.8.0-beta2: 1 container(s) up, start page HTTP 200, released after the store maintainer's approval. Earlier: 2026-08-16 on ZimaOS v1.7.1-beta1: installed from this exact file, `running` after 9 s, and the whole point of it verified by **clicking the tile** — it opens `:2202/ubooquity/` and renders the library. That path is not cosmetic: Ubooquity answers `HTTP 500 Could not find matching provider` at `/` on both ports (measured with redirects traced, 0 redirects either way), so with the usual `index: /` the tile opens a Jetty error page on a perfectly healthy container. This is the first app here whose `x-casaos.index` is not `/`. Eight books (5 EPUB, 3 PDF) in `/DATA/Media/Books` were scanned and served with covers, and the metadata is read from inside the files — opening one showed *Dracula · Bram Stoker*, `EPUB (602 KB)`, matching its 602409 bytes on disk. What runs was read back through the install API rather than assumed: pinned image `3.1.0-ls91`, `MAXMEM=1024`, all four mounts, `index: /ubooquity/`. Not verified: arm64, a cold start (the previous install's `/config` survived, so the first-run admin setup was not exercised), OPDS feed, per-user accounts |

Gitea ships here as the **isolated** variant: the runner has its own Docker
daemon, not the host's socket. The socket variant is a little simpler and was
measured just as thoroughly — but in it a `docker ps` inside a job listed all 21
containers of the host, and any workflow could stop or read them. That is a fine
trade to make on your own machine and a poor one to hand to strangers through a
store. Both files live in `~/dev/Appstore-Pakete/Gitea/`.

### Before you install

These notes also stand in each app's `description`, which is the block "About this
app" on its store page — measured 2026-07-26 on v1.7.0-beta1: `tips.before_install`
is published into `meta.json` but no dialog ever renders it, so nothing that matters
may live there alone. Values are editable under **Custom install → Advanced (show
more) → the service's variables**; the plain install button takes the file as it is.

**CasaDrop** prints a one-time setup token to its log and shows it nowhere else.
Without it you cannot create the administrator account:
`docker logs casadrop | grep "SETUP TOKEN"`.

**Gitea** needs `ROOT_URL`, `SSH_DOMAIN`, `DOMAIN` and the runner's
`GITEA_INSTANCE_URL` pointed at this machine's address. `GITEA_INSTANCE_URL` must
**not** stay `http://server:3000` — the runner hands that value to every job
container, and those run in a network where `server` does not resolve. Afterwards
the tile opens Gitea's *logged-out* start page ("Git with a cup of tea") — that is
the app, not the Gitea website; sign in at the top right as `gitadmin` with the
`ADMIN_PASSWORD` set at install time.

**Pterodactyl** wants its `APP_URL` and the wings token values reviewed; the
panel builds every link from them.

**Invoice Ninja** needs three values changed — the
app's install form exposes them:

* `APP_URL` — the address you browse to, including the port. Invoice Ninja builds
  PDF links, mail links and the client portal from it.
* `APP_KEY` — the one in the file is public, because this file is public:
  `docker run --rm invoiceninja/invoiceninja-debian php artisan key:generate --show`
* `IN_PASSWORD` — the first admin account, created once on the first start.

First start takes about 90 seconds *after* ZimaOS reports `running`: the app runs
its database migrations before it serves anything, and answers `502` until then.

**SoulSync and slskd are two apps that make one feature.** SoulSync cannot
download on its own — Soulseek downloads run through slskd, and SoulSync has no
built-in Soulseek client. Install **slskd first**, then in SoulSync open
*Settings → Downloads → Source Settings*: the slskd URL
`http://host.docker.internal:5030` is already filled in, because it is SoulSync's
own shipped default, so the API key is the only field to paste. Press *Save
Settings* top right. Without slskd, SoulSync still finds, matches and organises
music — it just downloads nothing.

They share one folder rather than a network: slskd writes finished downloads to
`/DATA/Downloads` and SoulSync reads that same folder. Two ZimaOS apps are two
compose projects in two networks, so the service name `slskd` does *not* resolve
from SoulSync — the host route does, via the `extra_hosts` entry in SoulSync's
file. Incomplete downloads stay out of the shared folder on purpose.

**slskd** ships `admin` / `change-me-asap` and a placeholder `SLSKD_API_KEY`.
Both are deliberately obvious rather than random-looking: every install from this
store gets the same bytes, and the primary API key carries the **Administrator**
role and never expires. Change both before port 5030 is reachable by anyone else.
Your Soulseek account is deliberately not in the file — Soulseek has no
registration site, a name is claimed on first login, and a made-up account would
be one the app cannot use. Add it under *System → Options*. Sharing is off by
design; the music library is mounted read-only and sharing it is your call.

## What is not here, and why

**ZFW** and **VM-Extras** cannot be app store apps. Both are **systemd-sysext
modules**: `zfw.raw` and `zima_vm_extras.raw` under `/var/lib/extensions`, merged
into `/usr` by `systemd-sysext`, running as host services (`zfw-ui.service`,
`zfw.service`, `zima-vm-extras.service`). Checked on a live host, not inferred
from the file names.

That is not a packaging gap, it is what they are. ZFW's own Dockerfile says so in
as many words: the image is a delivery vehicle, not a runtime — a ZFW inside a
container has no host systemd to arm its Safe-Apply dead-man with, so the one
promise the whole design rests on would silently not exist. VM-Extras drives
libvirt on the host for the same reason. Both install with their own
`install.sh`, and that is the honest way to ship them.

## Adding an app

Apps here are generated and checked with [zimapp](https://github.com/chicohaager/zimapp):

```bash
python3 zimapp.py convert <upstream-compose-url> --name myapp --title "My App" \
    --category Productivity --app-id io.github.you.myapp -o Apps/MyApp/docker-compose.yml
python3 zimapp.py validate Apps/MyApp/docker-compose.yml
```

A listing needs `x-casaos.id` (reverse-domain), `version`, `title`, `icon`,
`category`, `main`, `index` and a string `port_map`. The official store's own
apps write the English locale key as `en_US`; both spellings work on install.

Push to `main` and the release workflow rebuilds `dist/` and pushes it to
`gh-pages`; ZimaOS picks the change up on its next sync of the store. Watch it
with `gh run list -R chicohaager/zima-appstore`.

Nothing goes into this store that was not installed and opened once. If the entry
does not say what was verified and on which version, it is not ready.

---

## ☕ Support

If this project saves you time, you can buy me a coffee — it keeps the side projects going.

<!-- bmc-button -->
[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=%E2%98%95&slug=holgi18114&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/holgi18114)

… or scan the code:

<a href="https://buymeacoffee.com/holgi18114"><img src=".github/bmc-qr.png" alt="Buy Me a Coffee QR code" width="160"></a>

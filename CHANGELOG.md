# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/), and the project aims to follow [Semantic Versioning](https://semver.org/). New work lands under `[Unreleased]` and moves to a dated version when it ships.

## [Unreleased]

### Changed
- The Unraid install notes point to the Community Applications listing, and the image pinning example uses a `<version>` placeholder instead of a release number.

## [0.10.0] - 2026-11-15

### Security
- Upgrade bundled SQLite through rusqlite 0.41 to fix CVE-2026-119375 (RUSTSEC-2026-0459).

### Fixed
- Replace the yanked async-executor 1.14.0 dependency to restore the CI dependency check.

## [0.9.2] - 2026-10-23

### Fixed
- The update release-notes card expands within the scrollable About page instead of clipping notes in a short nested scroll area (#45).
- The tray and headless server recheck account state every 20 seconds without an open window. Unlocking the keyring clears stale status and resumes an enabled watcher without turning on disabled auto-sync (#46).

## [0.9.1] - 2026-10-23

### Added
- The web interface lists local trash per synced folder, restores files without overwriting an existing path, and permanently deletes entries after confirmation (#44).
- First-start password setup uses a one-time code from the container log. The Account page changes the web password and signs out other sessions. Environment passwords seed new installations unless an explicit reset is requested (#43).

### Fixed
- The container image builds again: the Dockerfile now copies `examples/`, which `Cargo.toml` needs for the OpenAPI generator.
- Updated Tokio to 1.54.1 to fix the interval timer race in the yanked 1.54.0 release and restore the dependency check.
- Invalid configuration starts a protected diagnostics API instead of leaving the web interface with a connection error. The engine retries after the configuration file is corrected (#42).
- The signed-out API test sets its fake session before the startup account probe, removing a race in CI.
- Remote folder moves and renames populate new subtrees before the watcher acknowledges the change, even when local file watches are unavailable.

## [0.9.0] - 2026-10-22

### Added
- The tray and `neutronsync serve` host the same `/api/v1` on `$XDG_RUNTIME_DIR/neutronsync/api.sock` (mode 0600). The tray can also listen on TCP with `[cli] api_listen`.
- OpenAPI 3.1 at `docs/openapi.json` and `GET /api/v1/openapi.json`, checked in CI so a drift or a v1 break is a failed build.
- Python and TypeScript clients at `clients/python` (`neutronsync-client`) and `clients/typescript` (`@neutronsync/client`). The web interface uses the Python package. How to build another front end: `docs/BUILD_A_CLIENT.md`.

### Changed
- The desktop window talks to the engine over the unix socket API. Theme, tray, notifications and the other desktop preferences travel with `PUT /settings`, so a later save does not wipe them.
- For this release, a tray that only publishes `status.json` still shows in the window when the socket is down and that file is fresh.
- The Unraid template moved to its own repository, [WilhelmZA/unraid-templates](https://github.com/WilhelmZA/unraid-templates), for Community Applications. It and the compose example use `:latest` now that a release with the image is stable.

## [0.8.2] - 2026-10-21

0.8.1 was tagged but never published: its release build failed. This release carries every 0.8.1 change listed below, plus these.

### Security
- Updated rustls-webpki to 0.103.16 and webpki-roots to 1.0.10 for RUSTSEC-2026-0382 and RUSTSEC-2026-0381 (distrusted certificate intermediates).

### Fixed
- The .deb, .rpm and tarball builds send the release version to Proton, not a `-dev` label; 0.8.1 fixed this only for the Docker image (#37).
- The sidecar tests no longer hard-code the version, which broke the 0.8.1 release build.

### Known issues
- A config that this version refuses, such as two pairs on overlapping folders that 0.8.0 accepted, stops the engine at start. Nothing syncs, so no file is at risk, but the web interface says only that it cannot reach the engine; the reason is in the container log. Remove one of the overlapping pairs from `neutronsync.toml` to recover (#42).

## [0.8.1] - 2026-10-21

### Fixed
- Settings no longer send negative numbers to the engine; invalid values show a plain message beside the field (#27).
- Sync now and dry run are disabled with a hint when no folders are configured, and the API refuses an empty sync the same way (#29).
- Syncing while signed out of Proton is refused without marking the folder as errored (#30).
- Exclusion patterns can be added with Enter as well as the Add button, and Save picks up a pattern still in the box (#31).
- The web interface uses clearer folder and activity wording and shows log timestamps in local time (#32).
- Proton sign-in steps show a spinner and disable their button until the step finishes (#36).
- Copy path on plain HTTP shows the path to copy instead of a false “Path copied” toast (#38).
- The activity page groups each sync into one summary row with file details folded underneath (#40).
- The tray menu lists Open NeutronSync and Sync now above the status line (#41).
- The container web service starts in proxy mode without a web password when `NEUTRONSYNC_WEB_AUTH=proxy` (#24).
- The web interface keeps theme and login state on disk under `NEUTRONSYNC_WEB_DATA` instead of the service working directory (#25).
- Container starter config and secrets use safe file modes on every start (#33).
- The compose example, Unraid template and package README default to the `edge` image tag and document proxy auth (#34).
- Proton sign-in requests from the drive helper report the release version instead of a stale dev label (#37).
- The About page in the desktop window scrolls again. Long release notes under "What's new" no longer hide the rest of the page (#23).
- A local file is no longer overwritten when the sync state forgot it but the file is still on disk; both copies are kept instead (#35).
- Remembered file rows are only dropped when both sides are gone after a full scan of the pair, not during a partial or scoped run (#35).
- An explicit sync always walks the local folder again, even when auto sync is off (#35).
- Overlapping local or Proton folders in two pairs are refused when you add them or load the config (#26).
- Scan and download thread counts above 64, a relative Proton root, and folder paths with empty, `.` or `..` steps are refused in settings and synced folders (#28).
- Downloaded files and conflict copies use your umask instead of always being private to you (#39).
- The sync state database is created readable only by you (#33).

### Known issues
- A config that this version refuses, such as two pairs on overlapping folders that 0.8.0 accepted, stops the engine at start. Nothing syncs, so no file is at risk, but the web interface says only that it cannot reach the engine; the reason is in the container log. Remove one of the overlapping pairs from `neutronsync.toml` to recover (#42).

## [0.8.0] - 2026-10-20

### Added
- A Docker image (`docker/Dockerfile`) that runs `neutronsync serve` and the browser interface under s6-overlay, with Unraid-style `PUID`/`PGID`, a persistent `/config`, encrypted file session store, and a health check on the web UI. Release tags publish `ghcr.io/wilhelmza/neutronsync:<version>` and `:edge` (signed with cosign); promoting a release moves `:latest`. An Unraid Community Applications template lives under `packaging/unraid/`. See the README section "Run on Unraid or Docker".
- A browser interface under `web/`. It talks only to `neutronsync serve` and covers the same ground as the desktop window: live sync progress, held deletions and conflicts, folders and settings, and Proton sign-in (including two-factor, mailbox password and human verification). It runs as `neutronsync-web` and is meant for a phone as well as a desktop browser. See `web/README.md`.
- A headless server, `neutronsync serve`. It runs the sync engine without a desktop and offers everything the window can do over an HTTP API under `/api/v1`: the live state, syncing and cancelling, auto sync, held-back deletions, conflicts, settings, synced folders, signing in and out, browsing Proton Drive and local folders, and the log. Changes arrive as a live event stream. It listens on `127.0.0.1:8090` by default; any other address needs an API token of at least 32 characters, and a token, once set, is needed on every request except the health check. Requests from web pages are refused, so a site open in your browser cannot drive a server that has no token. It refuses to start while the desktop tray or another server syncs the same state. Settings and folder changes are checked by the same rules as the config file before anything is saved, and removing a folder never deletes a file. See `docs/HTTP_API.md`. The release packages include it.
- The Proton session can be kept in an encrypted file instead of the desktop keyring, for a container or a server without one. Set `session_store = "file"` in `[cli]` and give a 32-byte key in `session_key_file` or `NEUTRONSYNC_SESSION_KEY`. The file is `session.enc` in the state directory, readable only by you. With a wrong key the sign-in service does not start and the file is left as it was, so a typo cannot cost you the session.

### Security
- A Security workflow scans the source tree and the Docker image with Trivy on every push and weekly, uploads the results to GitHub code scanning, and fails on a HIGH or CRITICAL finding that has a fix. The release workflow scans the image the same way and does not push an image that fails.
- The Docker image installs pending Debian security updates on top of its base image, so fixes such as perl-base and libpcre2 ship without waiting for a new base image.

### Fixed
- A serve API test that waited at most five seconds between state events no longer fails on a loaded machine.
- The release workflow runs git inside its container again. 0.7.0's first build stopped at the source tarball with "dubious ownership"; the workspace is now marked safe right after checkout.

### Documentation
- `docs/SYNC_MODEL.md` explains in-run retries and speed limits and lists the two new limit keys.
- `CONTRIBUTING.md` lists the checks CI blocks on and describes the signed release flow.
- Screenshots of the Conflicts page and of held-back deletions.
- Screenshots of every page of the web interface, in `docs/screenshots.md` and the README.
- The README and the Unraid notes say to use the `edge` or a version tag until a release with the image is promoted to stable, because `latest` does not exist before that.

## [0.7.0] - 2026-10-19

### Added
- Releases are signed. Each one ships `SHA256SUMS` and `SHA256SUMS.asc`, signed with a dedicated release key whose public half is built into the app. From 0.7.0 on the updater checks that signature before it installs anything and discards a download that fails it; the release workflow refuses to publish an unsigned release.
- `neutronsync --version` and the About page show the commit the build was made from.
- An Arch Linux package, `neutronsync-bin`, on the AUR. It is published when a release is promoted to stable.
- A guard against mass deletion. One run may delete at most 200 files from a folder pair, and at most 30% of the files that pair keeps in sync (never fewer than 25); whole folders count the files inside them. Past that, the run holds every deletion back, still does everything else, and says so: a banner on the Activity page, "N deletions held back" on the folder card, an error line and exit status 1 from `neutronsync sync`. Two answers: "Restore them" (`neutronsync sync --resync NAME`) brings the files back, "Delete them" (`neutronsync sync --allow-mass-delete NAME`) lets them through for that one run. The limits are `max_delete_files` and `max_delete_percent` in `[options]`; `neutronsync status` shows them.
- A Conflicts page in the window. Every conflict the sync settled is listed with the folder, the file, when, and what was done: kept both (and where your copy went), kept the newer version from this computer or from Proton Drive, or left as it is. "Show in folder", "Open copy" and "Dismiss" per row, "Dismiss all" for the page. Conflicts settled from the command line show up there too.
- The sync state file is checked before it is used. A file saved by a newer NeutronSync is refused with a message saying so and is left unchanged. A file that is damaged (random bytes, truncated, a broken page) stops the sync with a message instead of being read as an empty history, which could have turned into a mass change. The window shows "Sync state could not be read" in Activity when that happens.
- Upload and download speed limits. Settings has a new Network group with an "Upload limit" and a "Download limit" (No limit, 256 KB/s to 10 MB/s), or set `upload_limit_kbps` and `download_limit_kbps` in `[options]`. A limit applies to all folders together and takes effect on the next sync, so a large first sync no longer saturates a home connection.
- The tray icon shows what sync is doing. The plain logo means up to date; a dot in the corner means syncing (purple), waiting on you (amber: signed out or the keyring is locked) or a problem (red). The tray menu opens with a status line: "Up to date · last sync 5 minutes ago", "Syncing 37 of 120", "Signed out — open NeutronSync to sign in", "Waiting for the keyring to unlock", or "Problem in Documents". The tooltip says the same.
- Desktop notifications, without the window open: when files changed in two places (one notice every five minutes at most, summing what arrived), when a folder's sync problem has lasted ten minutes (once, until it clears and comes back), and when you are signed out of Proton (once per sign-out; a locked keyring is not a sign-out). Only the process doing the sync sends them, so nothing arrives twice. Settings has "Show desktop notifications", or set `notifications` in `[options]`.
- An Appearance setting: System, Light or Dark. System follows the desktop's light or dark preference and falls back to dark when the desktop reports none. The change applies at once. The option is `theme` in `[options]`.
- Synced folders can appear in the file manager sidebar. Settings has "Show synced folders in the file manager sidebar", or set `file_manager_bookmarks` in `[options]`. One bookmark per folder, named as in NeutronSync; adding or removing a folder adds or removes its bookmark. NeutronSync only ever removes bookmarks it added itself, and a bookmark you already had for the same folder is left alone.

### Fixed
- Baseline rows for files that were already gone on both sides are now forgotten instead of being carried forever, so a run that was killed after a deletion reached Proton Drive settles cleanly on the next run.
- The packages run on Ubuntu 22.04 and Debian 12 again. Releases are now built on Ubuntu 22.04, so the binaries need glibc 2.35 rather than 2.39, and the release job checks every shipped binary against that floor.
- The RPM declares its dependencies by name instead of relying on a scan that produced requirements no repository could satisfy.

### Changed
- CI now fails on clippy warnings, formatting, a known advisory or an unapproved licence, and audits the sidecar's dependencies.
- A transfer that fails for a temporary reason is retried a few times in the same sync. A network drop, a server error, a rate limit or a file still being written gets up to three more attempts with a growing pause between them, instead of waiting for the next sync. A failure that cannot pass (not found, a conflict, signed out, disk full) is not retried. If three files in a row use up their retries, the rest of that sync stops retrying and leaves the failures for the next one, so a dead network cannot stall a long sync for hours. A transfer slowed by a speed limit is no longer cut off by the 15-minute call timeout as long as it keeps moving.

### Tests
- Crash tests run the real `neutronsync` binary against the fake sidecar and kill it by PID part-way through downloads, uploads, deletions, a mixed run, and right after an upload the sidecar finished on its own, then check that two clean runs bring both sides back to the same files with nothing left half done. The held mass deletion, the two sync-state refusals and the guard's command-line answers are covered the same way.

## [0.6.1] - 2026-10-19

### Fixed
- Switching pages works again. 0.6.0 dropped the page-fade step, so a new page never finished fading in and the old one stayed on screen.

## [0.6.0] - 2026-10-19

### Added
- The About page shows what changed before you install an update: the release notes of every version between the one you run and the one on offer, newest first, under "What's new".

### Removed
- The `proton-drive` command-line backend. NeutronSync syncs only through `neutronsync-drive`, the sidecar built on Proton's Drive SDK, which has been the default since 0.4.0. A config that still sets `[cli] backend = "cli"` is refused with a message saying so; the other keys that backend used (`binary`, `upload_flags`, `download_flags`, `fresh_cache`, `credentials_store`, `poll_interval`) are ignored and dropped on the next save. `neutronsync sync --backend` is gone. The legacy watch mode that re-walked folders on a timer went with it; the change feed and the daily safety-net walk remain.

## [0.5.3] - 2026-10-19

### Fixed
- A file edited after the scan but before its upload no longer comes back as a conflict on its next edit. The sync recorded the size and time the scan saw, not the newer content it uploaded, so the next local edit looked like a change on both sides and produced a "(conflict ...)" copy. The record now holds what the upload actually sent: the API backend reports the size, time and SHA-1 of the snapshot it uploaded, and the CLI backend reads the file just before sending it.

## [0.5.2] - 2026-10-18

### Fixed
- Restart now after an in-app update brings the app back when the tray runs as a systemd user service. Before, stopping the tray also stopped the service, which killed the restart step before it could start the new version.

## [0.5.1] - 2026-10-17

### Fixed
- A background tray that exits unexpectedly starts again on its own. Quitting from the tray menu still stops it, and logging out does not leave it retrying. If it keeps failing, it stops after five restarts in five minutes and writes the reason to the sync log.
- An open window no longer keeps showing a frozen view after background sync dies or stops updating. It shows "Background sync stopped. Restarting…" and starts it again, "Background sync is not responding" when the tray is still there but has stopped updating, or "Background sync could not start" with Try again after three failed starts.
- The app no longer treats an unrelated process that reused a process id as a live NeutronSync tray or watcher.

## [0.5.0] - 2026-10-07

### Added
- Screenshots of every page in the README and `docs/screenshots.md`, generated from example data by `neutronsync-gui --screenshots <dir>` (wrapped by `scripts/screenshots.sh`, which runs in a private X server and touches none of your files).

### Changed
- The Account page is an identity card: avatar, account, status, where the session is kept and which helper is in use, with Refresh and Sign out beside it.
- Folder cards show the file count and, while syncing, "37 of 120"; the Activity banner reports how many files are tracked.
- Switches have a visible track when off, a lifted knob and a hover state; the progress meter uses the same track colour.
- Disabled filled buttons go muted with a legible label instead of fading into the accent colour.
- Sidebar tagline reads "Proton Drive sync for Linux".

### Fixed
- The sign-in button spans the form with its label centred, instead of sitting on the left edge of the card.
- A locked system keyring is not a Proton sign-out. The app waits for the unlock and does not show the login form or delete the saved session. A failed sign-in attempt and a refresh that only hit a network error no longer delete that session either.
- Relative times say "1 minute ago" for anything under two minutes, and counts read "2 folders" rather than "2 folder(s)".

## [0.4.1] - 2026-10-07

### Fixed
- The GUI remote folder browser and "Folders to sync" picker list through the configured backend, so both work on an API-only install with no `proton-drive` binary.

### Changed
- API sign-in and Account pages use the same centred card layout as the rest of the app, including a clear "Sign-in service didn't start" state when the sidecar is missing.
- Settings → Advanced shows a read-only Backend row, a "Full check every" control for `full_walk_interval` on the API backend, and hides CLI-only rows unless `backend = "cli"`.
- About, README, SYNC_MODEL, SECURITY, CONTRIBUTING, GUI_API and the example config describe the API backend first; the CLI is one legacy section that goes away in 0.5.0.

## [0.4.0] - 2026-10-06

### Added
- **NeutronSync now talks to Proton Drive directly** through `neutronsync-drive`, a sidecar built on Proton's Drive SDK, instead of running the `proton-drive` CLI once per operation. One long-lived session per login removes the frequent sign-outs, a full walk of a 750-folder tree drops from about 13 minutes to under 30 seconds, and remote changes arrive through Proton's change feed in seconds instead of on the next full walk.
- Two-way sync through the API backend and its shared `neutronsync-drive` sidecar. Choose the backend with `[cli] backend` and an optional `sidecar` path, or per run with `sync --backend`. It supports folder creation, revision uploads, verified atomic downloads, rename, move and recoverable trash. Transfer concurrency and cancellation match the CLI backend. API sync now records activity history and logs; `--dry-run` previews changes.
- One session-wide API sidecar serves concurrent GUI, tray, CLI and watch processes, with private socket routing and independent event cursors.
- API watcher: remote change batches share the local-change reconcile queue, with UID-to-folder mapping, durable acknowledged cursors, restart replay and sidecar-driven sign-out recovery. API full walks become a daily safety net configured by `options.full_walk_interval`; CLI watcher pacing stays adaptive.
- GUI and CLI sign-in support passwords, TOTP, mailbox passwords and Proton human verification through the sidecar.
- Packages and binary tarballs include `neutronsync-drive`. Packages now depend on `secret-tool` through `libsecret-tools` (deb) or `libsecret` (rpm).
- `scripts/promote.sh X.Y.Z` promotes a pre-release to stable, and `--demote` puts it back. GitHub carries only two badges, "Latest" on a single release and "Pre-release" on each flagged one, so a stable release that is not the newest stable shows nothing at all. The script therefore clears the pre-release flag, moves the "Latest" badge, and marks the title `NeutronSync vX.Y.Z (stable)` so the distinction stays visible down the list.
- `scripts/release.sh` cuts a release in one command: it bumps the version in `Cargo.toml` and `Cargo.lock`, closes the changelog's `[Unreleased]` section as `## [x.y.z] - <date>`, commits, and creates the signed tag. It refuses to run on a dirty tree, on a version that already exists, or on an empty `[Unreleased]`, and it stops before pushing, so nothing reaches GitHub without a deliberate `git push`. `--dry-run` prints the release body it would publish.

### Changed
- **Default backend changes to `api`.** An absent backend key now selects the API sidecar. Explicit `backend = "cli"` remains supported for one release and survives GUI settings writes.
- The keyring item becomes `NeutronSync Drive session`, with `purpose=session-v1`. Existing phase-labelled sessions migrate automatically after verified readback.
- Targets Proton Drive CLI **0.8.0**. That release dropped `--conflict-strategy`; upload/download now use separate `--file-conflict-strategy` / `--folder-conflict-strategy` flags (download overwrite is `remove`, not `replace`). Defaults and the example config were updated, and configs that still have the old `-c` / `--conflict-strategy` form are rewritten on load so existing installs keep working after you upgrade the CLI.
- A release fails fast rather than shipping notes nobody can read. The workflow now checks, before the eight-minute build, that the tag matches the version in `Cargo.toml` and that `CHANGELOG.md` has a non-empty section for it. Previously a missing section only warned, and the release shipped with a bare "see CHANGELOG" link as its body.
- Every tag ships as a pre-release, and promotion to stable is a separate decision. 0.3.3 made a plain tag a stable release, which meant a build was declared stable at the moment it was cut, before it had run anywhere. The release workflow now always publishes as a pre-release and never moves the "Latest" badge; a build is promoted once it has proven itself, with `gh release edit vX.Y.Z --prerelease=false --latest`. The updater's `prerelease` channel still sees every tag as it lands, and its `stable` channel only ever offers a promoted one.
- Release notes on GitHub now carry the changelog section for each version. Earlier releases had GitHub's generated body, a bare compare link, so the release page said nothing about what changed. The 0.1.1 through 0.3.2 notes were rewritten from this file, and titles read `NeutronSync vX.Y.Z`.

### Fixed
- cli-drive 0.8.0 changed the `filesystem list -j` shape: `activeRevision` is no longer wrapped in `{ok,value}`, so NeutronSync missed `claimedSize` / `claimedModificationTime` and fell back to the encrypted `totalStorageSize`. Every file then looked modified and the watcher re-uploaded (and conflict-copied) the tree. Both JSON shapes are accepted now, and encrypted size is never used as content size.
- After that thrash, same-size files with drifted mtimes were still treated as dual edits and keep-both multiplied conflict copies. Same size (unless both sha1s disagree) now refreshes the baseline instead of conflicting, and `*(conflict *)*` names are ignored so conflict copies cannot re-enter sync.

## [0.3.3] - 2026-07-28

### Added
- The app now installs its own updates. "Check for updates" becomes "Download and install", which fetches the release asset matching how this copy was installed (`.deb` or `.rpm`), shows download progress, verifies it, installs it through the system package manager via `pkexec` (one password prompt), and offers to restart. Installing through the package manager is deliberate: overwriting the binaries directly leaves dpkg reporting whatever version was last packaged, which is how a machine ends up showing 0.1.0 in App Center while running 0.3.1. A copy no package manager owns is downloaded and left for you to install. Nothing is ever downloaded or installed without you pressing that button: there is no timer, no install on launch, and a check never installs.
- Downloads are verified before anything is installed. The SHA-256 the release API publishes for the asset is checked against the file, and a mismatch discards the download and installs nothing. Verification fails closed: an asset with no published checksum is refused rather than trusted.
- Failed operations record why they failed. The `error` column on the operations history holds the reason, so "what is broken and why" is one query instead of cross-referencing the text log by timestamp.

### Fixed
- The GUI no longer reports "an operation failed". The pair banner, the activity feed, and the stored history all carry the real reason (for example `upload …: No paths matched: …`), which was previously discarded the moment it reached the frontend and survived only in `sync.log`.
- `sync.log` is rotated. It grew without bound (19 MB in five days on a busy tree); it now rolls over at 8 MB keeping one previous generation, so the logs cost at most 16 MB.
- Log timestamps are readable. Lines were stamped with raw epoch seconds (`1785138207`), in the one file a human actually reads; they now read `2026-07-28 07:43:17Z`, with the zone marked because the reader is probably not on UTC.

### Changed
- Releases are published, not drafted. A tag push produced a draft, and the updater skips drafts, so every release needed a manual publish before the app could see it. Pushing a tag is now the decision to release. A plain tag (`v0.3.3`) is a stable release; a tag with a suffix (`v0.4.0-rc1`) is flagged as a pre-release.
- Release notes come from `CHANGELOG.md` instead of GitHub's generated commit list, so a release says what changed and why rather than repeating commit subjects.

## [0.3.2] - 2026-07-28

### Fixed
- Files whose names contain `[`, `*`, `?`, `{` or `\` now transfer. The `proton-drive` CLI expands every local path argument as a glob, so a real file called `[RTA06]_Change_of_bond_contributors_....pdf` was read as a one-character class, matched nothing, and failed with "No paths matched" on every retry forever. Local paths are now quoted (each metacharacter wrapped in a single-character class) before being handed to the CLI, for uploads and for the download destination folder, which the CLI globs as well.

## [0.3.1] - 2026-07-27

### Fixed
- First-run onboarding actually appears. The sign-in page was gated on the `proton-drive` binary being present, so a machine without the CLI (the case that needs onboarding most) went straight to the main window with no hint that anything was missing. The page now shows unless a working, signed-in CLI is confirmed.
- A signed-out session is no longer misread as an empty Proton Drive. When the system keyring is unreachable (locked, headless session, no D-Bus), the CLI fails with a message ending in "No such file or directory", which the listing classifier treated as "folder not found". The app then reported "Signed in" while every sync errored, and the watcher's signed-out detection never fired. Session-load failures are now classified as "not signed in": the GUI shows the sign-in page and the watch daemon pauses until the session is back.
- An idle window no longer shows a stale frame while the startup account probe runs; the result could otherwise go unseen until the next click.
- The GNOME dock icon no longer shows Proton's logo. Old builds installed Proton Drive's own artwork as the scalable icon and newer builds never replaced it; the desktop integration now installs the NeutronSync atom mark as both the raster and scalable icon (healing machines that ran an old build), and the packages ship the scalable icon too.

### Changed
- The sign-in page was redesigned. Without the CLI it now walks through two concrete steps (a link to Proton's download page and a copyable `proton-drive --version` check) with a single "Check again" action; with the CLI present it offers "Sign in with Proton" and shows the probe result instead of a raw status string.

## [0.3.0] - 2026-07-25

### Added
- Built-in junk-file ignore. Files that should never be synced are now skipped automatically, wherever they appear: office and editor lock/temp files (`~$…`, `.~lock.*`, `*.tmp`, `*.laccdb`, vim/emacs swap and backup files), partial downloads (`*.part`, `*.crdownload`, `*.filepart`), OS metadata (`.DS_Store`, `._*`, `Thumbs.db`, `desktop.ini`, `$RECYCLE.BIN`), and the private state folders of other sync clients (`.sync`, `.stfolder`, `.stversions`, `.dropbox*`, `*.unison`, …). Patterns match on any path component, so a junk *directory* is pruned whole. It reuses the exclude path, so it is non-destructive: a match that was already uploaded is simply forgotten from tracking, never deleted from either side.
- Signed-out handling. When the `proton-drive` session expires, the watch daemon now detects it, surfaces a single clear "Signed out of Proton — sign in to resume" banner (instead of a pile of per-folder transfer errors), pauses syncing, and resumes automatically the moment the session is back. A logout is distinguished from a genuine transfer error, so an unrelated failure never trips it.

### Changed
- The periodic full walk now runs on a background thread. A file changed while a walk is in progress is reconciled within seconds instead of waiting for the whole walk to finish; previously the (single-threaded) walk blocked the change queue for its entire duration. Only one walk runs at a time and it winds down promptly on shutdown or sign-out. Overlapping a change sync with the walk is safe — it is the same scoped, positive-confirmation reconcile the walk already runs concurrently per folder.

## [0.2.1] - 2026-07-25

### Added
- Streaming full walk. The full reconcile now walks the tree folder-by-folder and transfers as it goes (a concurrent breadth-first walk of shallow, direct-children reconciles), instead of scanning the whole tree and only then applying. Uploads and downloads overlap the walk, so a large tree starts syncing immediately rather than after a long scan. Each folder is reconciled by the same scoped, positive-confirmation primitive, so containment and the data-safety invariants hold per folder.

### Fixed
- Self-feeding watch loop. The daemon's own reconcile reads were firing filesystem access/attribute events, which marked the just-read folders "hot" and triggered endless re-scanning, so the watcher never settled. It now only treats real content changes (create, write, delete, rename) as changes and ignores access/metadata events.
- Deletion safety (from an adversarial review of the folder-scoped reconcile): a failed local directory read no longer reads as "everything deleted"; a sub-folder's baseline rows are pruned only when its delete actually completed (not on a cancelled or failed one); and a remote "not found" is treated as a missing listing (deletes suppressed) rather than an empty one.
- Packaging shipped no app icon, so the `.deb`/`.rpm` launcher fell back to a generic system icon and a second, differently-named entry. The packages now ship the NeutronSync icon, the desktop entry uses it (with a matching `StartupWMClass`), and the app writes its user-level desktop file under the same name so it shadows the packaged one instead of duplicating it.

### Changed
- Startup and change-event bursts reconcile their folders concurrently (a worker pool), instead of one slow CLI cold-start at a time, so a batch of folders syncs about as fast as the full walk rather than sequentially.
- Change-triggered syncs process the newest change first, so a fresh edit is never starved behind a backlog of older or no-op folder checks.
- The Activity banner shows the folder currently being checked during a single-folder (shallow) reconcile, instead of a generic "Scanning folder pairs".

## [0.1.1] - 2026-07-24

### Fixed
- Data loss on an interrupted sync. A run that was cancelled (or killed) before its transfers ran used to record the not-yet-transferred files in the baseline as if they were synced. The next run then saw those files missing locally and propagated a deletion of the remote copy. The baseline is now committed by positive confirmation: a file is recorded only after its transfer actually completes, so a failed or cancelled operation leaves the previous state intact and is simply retried next run, never mistaken for a deletion.
- Excluded folders were still walked during the scan (and only skipped later). They are now pruned from the scan itself, on both the remote tree walk and the local walk, so an excluded sub-tree is never listed, descended, or stat-walked.

### Added
- Sub-folder-scoped sync. A local change now syncs only the folder it happened in, not the whole pair; the engine can scan/reconcile/commit a single sub-tree (never seeing anything outside it, so it can't be mistaken for a deletion).
- Live activity across processes. The background tray daemon publishes its state, so an open GUI window shows what the daemon is doing (scanning, syncing, per-file operations) in real time instead of appearing idle.
- CLI syncs are recorded to the activity feed. Any `neutronsync sync` now writes its operations to the same store the GUI reads, so a sync run from the command line shows up in the GUI's Activity view (previously only GUI- and tray-daemon-initiated syncs appeared there).

### Changed
- Watch scheduling, prioritized and cheap. A local change triggers a **shallow** reconcile of just the folder whose direct contents changed (files merged, immediate sub-folders created/removed but not descended into) — deeper changes arrive as their own watch events, so touching a file never re-walks a subtree. On startup, folders with fresh local changes sync first, then recently-active ("hot") folders, then the full walk. The full walk is paced to how long a walk actually takes (about six times its duration, floored at `poll_interval`), so a large tree is not re-walked constantly while small/active folders stay fresh.
- The watch daemon reloads the config file at the start of each reconcile, so exclusion and setting changes take effect without restarting it.
- Tray "Quit" now closes the open window as well as the background daemon, giving one clean exit. Closing the window still leaves the tray syncing in the background.

## [0.1.0] - 2026-07-24

### Added
- Bidirectional folder sync on the official `proton-drive` CLI, with a three-way-merge engine and a per-pair baseline snapshot (stored in SQLite).
- CLI (`neutronsync`): `init`, `login`, `logout`, `status`, `doctor`, `sync` (`--dry-run` / `--resync` / `--json`), and `watch`.
- Native GUI (`neutronsync-gui`, `gui` feature): egui/eframe app with a Folders, Activity, Settings, Account, and About layout, a remote-folder browser, and an optional system tray. Original "neutron" atom logo.
- Per-pair selective sync: exclude sub-folders (in the GUI or via `exclude` in the config). Excluded paths are ignored by the engine and never touched on Proton. Excluding an already-synced folder freezes both copies; NeutronSync offers to remove the local copy (to the desktop trash) to free space while the cloud copy stays. Re-including re-downloads from the cloud, so excluding can never delete remote data.
- Watch daemon: filesystem events (debounced) plus a "hot" cache of recently active folders and a periodic full rescan as the safety net. Single-instance locked.
- Concurrent remote tree scan (`scan_threads`) and concurrent, retrying downloads, since the CLI has no recursive listing.
- Local hash cache: in `sha1` mode only files whose size or mtime changed are re-hashed.
- In-app update check (GUI): follows a `stable` or `prerelease` channel from GitHub releases and notifies when a newer version exists. It never downloads or installs anything itself.
- GUI backend (`service::Controller`): observable `AppState`, a structured `SyncEvent` stream, and cancellation.
- Recoverable deletes both ways: remote to Proton's online trash, local to the desktop trash (via `gio`, with an XDG-trash fallback).
- Trust model made explicit in the GUI: the sign-in and About screens state that logging in signs the CLI into Proton and that NeutronSync never sees your credentials, plus a note on how change detection works and a not-affiliated disclaimer.
- Packaging: `.deb`, `.rpm`, and a portable binary tarball via the release workflow; systemd user units. Commits and tags are GPG-signed.

### Fixed
- Data-safety: a failed upload or download no longer records post-transfer state in the baseline. Only files that fully synced this run are written; a failed transfer leaves that file's baseline row untouched so the next run retries it in the correct direction. A timeout on one file can no longer cause the stale side to overwrite a newer edit, and never invalidates the rest of the sync.
- Data-safety: a transient local stat failure (a file locked or renamed mid-scan) no longer makes a known file look deleted; its baseline entry is carried forward and the file is retried.
- Data-safety: a remote folder that reports "not found" while being walked is treated as a partial scan (deletions suppressed), not as an empty folder, so a transient listing failure can't trigger a mass local delete.
- Data-safety: a path that is a file on one side and a directory on the other is surfaced and skipped instead of being silently left diverged.
- Data-safety: a missing local root (an unmounted drive) is refused rather than mistaken for a mass deletion; the watch daemon no longer recreates a previously-synced root that has gone missing. A vanished remote base folder likewise suppresses deletions for that run.

### Security
- Path traversal: remote node names are validated to a single safe path component, and every local path built from a remote name is re-checked to stay within the pair's root, so a crafted or shared name (`..`, absolute, or with an embedded separator) cannot write outside the sync folder.
- Argument injection: every `proton-drive` invocation passes `--` before its positional paths, so a file or folder named like a flag (`-c`, `--help`) is not interpreted as one.
- Log privacy: the sync log (which records file paths) is created in a `0700` directory as a `0600` file, and the per-run metadata cache dir is created `0700`, so neither is world-readable on a multi-user host.
- `credentials_store` is validated against its allowlist (`keychain`, `pass`, `unsafe_file`) before being exported to the CLI.

### Changed
- `init` writes an empty config (no sample "documents" pair); add your own `[[pair]]` entries.
- The config-path override environment variable is `NEUTRONSYNC_CONFIG`.
- SQLite baseline: `busy_timeout` is set so a concurrent writer waits briefly instead of failing immediately.

### Notes
- Requires the official `proton-drive` CLI on `PATH` (not bundled).
- `gio` (glib) is used for recoverable local deletes; an XDG-trash fallback is used if it is missing.

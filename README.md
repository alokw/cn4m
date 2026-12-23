# cn4m

**cn4m** (a riff on "conform") is a media tracking and conformance tool. It scans incoming media deliveries from creative teams, extracts technical metadata from every file, and provides a fast way to approve or quarantine assets before they are pushed to media servers and programmed. Approved assets are pushed to a Google Sheet for tracking.

![cn4m from start to finish: scan a delivery, review QC failures, quarantine and transcode, approve, and track in Google Sheets](docs/screenshots/00-hero.gif)

---

## Quickstart

Prefer to watch? This covers the whole install on Windows (2:43):

https://github.com/user-attachments/assets/429482c3-8527-4a5e-a9ff-d883909c7915

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows or Mac).
2. Clone the repo:
   ```
   git clone https://github.com/alokw/cn4m.git
   cd cn4m
   ```
3. Copy `.env.example` to `.env` and fill in at minimum:
   - `WORKSPACE_FOLDER` — a folder on your machine where media deliveries will land (see [Workspace folder layout](#workspace-folder-layout))
   - `TZ` — your local timezone (e.g. `America/Los_Angeles`)
   - `GOOGLE_SHEET` and `GOOGLE_CREDS` — see [Google Sheets setup](#google-sheets-setup). You can come back to these later: scanning, reviewing and approving work without them, and only **UPDATE GOOGLE SHEET** needs them.
4. Start everything:
   ```
   docker compose up -d
   ```
   The first run downloads and builds everything, so give it a few minutes.
5. Open **http://localhost:2640**, drop some media files into your workspace's `repo\` folder, and click **START**.

![The cn4m containers running in Docker Desktop, then the cn4m start page at localhost:2640](docs/screenshots/02-quickstart-what-you-see.gif)

New here? [Workflow](#workflow) walks through your first delivery step by step.

To stop: `docker compose down`. A Celery task dashboard (Flower) is also available at http://localhost:2641. Both ports come from the suite-wide allocation — see [The cn4m suite](#the-cn4m-suite).

---

## What it does

1. **Scan** — Walks a watched folder (your media delivery drop) and extracts metadata from every new file: codec, resolution, framerate, duration, audio format, sample rate, bit depth, file size, and timestamps.
2. **Review** — Displays all new assets in a sortable, filterable table so you can quickly assess whether they conform to spec. Cells that fail QC (wrong codec, resolution, or framerate) are highlighted red, and a single button narrows the table to just the flagged assets. A delivery that arrives at a version you have already approved gets a caution icon, and anything misnamed can be renamed in place from the table. See [Reviewing assets](#reviewing-assets).
3. **Approve or Quarantine** — Approved files stay in place and are ready to track. Quarantined files are physically moved to a separate folder for manual review.
4. **Track** — Pushes approved assets to a Google Sheet (one row per asset) for production tracking, with a status dropdown: `received → ingested → programmed → waiting → problem`. QC failures are highlighted red in the sheet too.
5. **Transcode** — Runs selected assets through configurable ffmpeg presets (Hap, Hap Alpha, 1/2–1/8-res Hap Alpha proxies, H.264 proxies, WAV extraction, audio-to-Hap wrapping for disguise/d3 media servers), optionally quarantining the originals afterward. Available on new assets and on anything already approved or quarantined.

Optionally, cn4m posts a summary to a Discord channel whenever files are approved, quarantined, or pushed to the sheet.

---

## Configuration

All settings live in the `.env` file in the project root (copy `.env.example` to get started — it documents every variable in detail). Summary:

| Variable | Required | Description |
|---|---|---|
| `WORKSPACE_FOLDER` | ✔ | Full path to the workspace folder containing `repo\` and `quarantine\` subdirectories (see [Workspace folder layout](#workspace-folder-layout)) |
| `GOOGLE_SHEET` | ✔ | The ID from your Google Sheet's URL: `https://docs.google.com/spreadsheets/d/`**`<ID>`**`/edit` |
| `GOOGLE_CREDS` | ✔ | The full JSON content of your Google service account key file, pasted as a single line |
| `TZ` | ✔ | Your local timezone (e.g. `America/Los_Angeles`, `Europe/London`). Used to stamp correct local times on sheet entries. |
| `DISCORD_WEBHOOK_URL` | | Webhook URL for Discord notifications (see [Discord notifications](#discord-notifications)). Omit to disable. |
| `EXCLUDE_FILES` | | Comma-separated filenames to ignore during scanning. Supports glob wildcards (`videoin_*.mov`, `*.tmp`); case-insensitive. |
| `EXCLUDE_FOLDERS` | | Comma-separated folder names to skip entirely during scanning (not even descended into). Same wildcard matching as `EXCLUDE_FILES`. |
| `QC_CODEC` | | Comma-separated allowed codecs (e.g. `NotchLC, Hap`). Anything else is flagged red. Omit to skip codec QC. |
| `QC_RESOLUTION` | | Resolution rules, comma-separated. `SCREEN@WxH` applies to files on that screen; a bare `WxH` applies to every file, including files with no screen field (e.g. `A1@112x336, 1920x1080`). A file passes if it matches any applicable rule. Omit to skip resolution QC. |
| `QC_FPS` | | Comma-separated allowed framerates (e.g. `29.97, 30`). Omit to skip framerate QC. |
| `TIME_BETWEEN_CHECKS` | | Delay (seconds) between processing each file — keeps progress updates responsive in the UI. Default: `0.001` |
| `CASCADE_SYNC_URL` | | cn4m-cascade job hook fired by the rail's **sync** button. Unset means no button — see [Triggering a cascade sync](#triggering-a-cascade-sync). |
| `CASCADE_SYNC_TOKEN` | | Bearer token for that hook. Omit if it needs none. |
| `SUITE_STATUS_TOKEN` | | Shared secret for the suite status feed (`POST /suite/status`). Unset means the endpoint is open — see [Suite status feed](#suite-status-feed). |
| `FILES_URL` | | The files server, e.g. `http://10.10.20.10:2648`. Unlocks **Open in IINA / mpv**, **Preview** and **Copy URL** on the right-click menu — see [Opening assets in a player](#opening-assets-in-a-player). |
| `SHARE_PATH_WINDOWS` | | The workspace as a UNC path, e.g. `\\10.10.20.10\specs26`. Unlocks **Copy path** for Windows users. |
| `SHARE_PATH_MAC` | | The workspace as mounted on a Mac, e.g. `/Volumes/specs26`. Unlocks **Copy path** for Mac users. |
| `SECRET_KEY` | | Random string for Flask session security. Generate with `python -c "import secrets; print(secrets.token_hex(32))"` |

`CELERY_BROKER_URL` and `RESULT_BACKEND` are set automatically by docker-compose and don't need to be configured.

### Workspace folder layout

cn4m expects a single workspace folder on your host machine. Point `WORKSPACE_FOLDER` in `.env` at that folder — you create the parent, and cn4m auto-creates the two subdirectories on first startup:

```
M:\your_workspace\        ← WORKSPACE_FOLDER points here (you create this)
    assets.json           ← cn4m's state file — every asset it knows about
    repo\                 ← auto-created — media deliveries land here
    quarantine\           ← auto-created — files moved here when quarantined
```

`assets.json` sits at the workspace root rather than inside `repo\`, so the scanner isn't walking over its own state file. **Upgrading from an older version?** Nothing to do — cn4m reads the old `repo\assets.json` and moves it up on its next write (scan, approve, quarantine or track). The new file is written before the old one is removed, so an interrupted migration leaves your state intact. Once it's moved you can drop `assets.json` from `EXCLUDE_FILES` in `.env`, though leaving it there is harmless.

**Why one folder?** Docker treats each bind mount as a separate filesystem inside the container. If `repo` and `quarantine` were mounted separately, quarantining a file would fall back to a full byte-copy through the Docker Desktop virtualization layer — extremely slow for large media files. Putting both under a single mount makes quarantine a metadata-only rename that completes instantly.

### Google Sheets setup

1. Create a Google Cloud project and enable the Google Sheets API and Google Drive API.
2. Create a service account and download the JSON key file.
3. Share your target Google Sheet with the service account email address (give it **Editor** access).
4. Paste the entire JSON key file content as the value of `GOOGLE_CREDS` in `.env` (single line, no line breaks).
5. Copy the Sheet ID from the URL and set it as `GOOGLE_SHEET`.

The app automatically creates `repository` and `quarantine` worksheets with headers, formatting, and a status dropdown on first use.

### Discord notifications

cn4m posts a message to a Discord channel when files are approved, files are quarantined, or the Google Sheet is updated. To set this up:

1. In Discord, open the channel you want notifications posted to.
2. Go to **Edit Channel → Integrations → Webhooks → New Webhook**.
3. Give it a name, then click **Copy Webhook URL**. This is your `DISCORD_WEBHOOK_URL`.
4. Add it to your `.env` file.

Notifications are optional — if `DISCORD_WEBHOOK_URL` is not set, they're skipped silently.

### QC checks

cn4m can automatically flag assets that don't meet show specs. All three checks are optional and independent — leave a variable blank to skip that check. Matching is case-insensitive throughout.

**Codec** — flag any asset whose codec isn't in the allowed list:

```
QC_CODEC='NotchLC, Hap'
```

**Resolution** — two rule forms, mixable in one list. `SCREEN@WxH` applies only to files whose screen field (parsed from the filename) matches that screen ID. A bare `WxH` is a global rule that applies to every file, including files with no screen field at all — so a list of only bare entries QCs the whole delivery against a set of allowed sizes:

```
QC_RESOLUTION='A1@112x336, B1@224x448, 1920x1080, 3840x2160'
```

A file is checked against the global rules plus its own screen rule, and passes if it matches any one of them outright. If none match, the closest rule decides which dimension(s) turn red — a 1920×1920 file checked against `1920x1080` flags only the height.
**Framerate** — flag any asset whose framerate doesn't match one of the allowed values:

```
QC_FPS='29.97, 30'
```

### Filename convention

cn4m parses structured fields out of filenames following the convention `{id}_{desc}_{screen}_{version}.{ext}`, e.g. `1000_prestige_segment_ab_v01.mov` → id `1000`, description `prestige_segment`, screen `ab`, version `v01`. The screen field is what `SCREEN@WxH` resolution rules match against, and the version field powers version-up detection (a new file whose base name — id, description **and** screen, everything but the version — matches an already-tracked asset is marked as a version-up ☝️ rather than a new asset 🆕, so the same content delivered for two different screens counts as two new assets rather than a version of one; when several versions of the same base name turn up in a single scan, the lowest is the new asset and the rest are version-ups). The NAME column shows just the id and description; the screen lives in its own SCREEN column. Files that don't match the convention are still processed — they just won't have screen/version metadata, so only the screen-less `WxH` resolution rules apply to them.

The version field also drives the caution icon in the review table, which fires when a delivery is *not* newer than an asset you have already approved — see [Version conflicts](#version-conflicts).

### Transcode presets

The **TRANSCODE** and **QUARANTINE & TRANSCODE** buttons run the selected assets through an ffmpeg preset chosen from the dropdown. Presets are defined in [config/ffmpeg_config.yaml](config/ffmpeg_config.yaml) — the file is heavily commented and ships with presets for Hap and Hap Alpha transcodes, 1/2, 1/4 and 1/8-resolution Hap Alpha proxies (`_proxy1` / `_proxy2` / `_proxy3`, padded up to a multiple of 16, at the source framerate), H.264 review proxies, WAV audio extraction, and wrapping audio files in a tiny 16×16 Hap `.mov` (so disguise/d3 media servers can play them back as standard video assets). Adding your own preset is a copy-paste-edit of an existing block; no code changes needed.

![Choosing the Transcode to Hap preset and clicking QUARANTINE & TRANSCODE](docs/screenshots/08-transcode-edit.gif)

Preset options can reference `{field}` tokens (like `{framerate}`) that are filled in at runtime from [config/project_config.yaml](config/project_config.yaml) or from the asset's own metadata. Both YAML files are read fresh on every transcode, so edits take effect without a restart.

An output lands next to its source and becomes an asset on your next check. When it does, cn4m stamps `created from <source filename>` on it, which shows up in the Google Sheet's NOTES column — so a transcode's origin is still legible months later. (Transcodes run from the QUARANTINED tab write into the quarantine folder, which isn't scanned, so those outputs never become assets.)

---

## Workflow

A full walkthrough of the steps below (5:15):

https://github.com/user-attachments/assets/ace42929-ded8-449d-a324-8c8682cde2d1

Once the app is open in your browser, you land on the **NEW** tab. Its three sections — CHECK ASSETS, REVIEW ASSETS and TRACK ASSETS — share a single pane that expands as you go, so you're never looking at a stage you can't use yet.

**1. Check Assets**
Click **START** to scan the repo folder for new files. A progress bar shows each file being analyzed. When the scan completes, the **REVIEW ASSETS** pane opens with everything it found.

Re-checking is safe at any point: assets you've already approved or quarantined are skipped, anything still awaiting review is re-read so its metadata refreshes, and assets whose file has since been deleted or moved out of the repo are dropped from the review list and reported below the table.

**2. Review Assets**
The table shows each file's folder, name, screen, version, duration, codec, resolution, framerate, audio specs, and size. Sort by any column, filter by any column, and tick the rows you want to act on — see [Reviewing assets](#reviewing-assets) for the full set of controls.

![The review table after a scan, with out-of-spec dimensions highlighted in red](docs/screenshots/05-review-qc.gif)

- Codec, resolution, and framerate cells that fail your QC rules appear in red (hover for the expected value). **SHOW FLAGGED ONLY** narrows the table to just those files, and **SELECT ALL FLAGGED** selects them.
- A caution icon in the leftmost **!** column marks a delivery that isn't newer than something already approved — hover it for the filename it collided with. See [Version conflicts](#version-conflicts).
- Right-click a row and choose **Rename…** to fix a bad filename in place without leaving the browser. See [Renaming](#renaming).
- Files that couldn't be parsed at all (invalid or corrupt) are listed below the table with a warning note.

**3. Approve, Quarantine, or Transcode**
With files selected:
- **APPROVE SELECTED** — marks them as conforming and ready to track. Files stay where they are.
- **QUARANTINE SELECTED** — physically moves them to the quarantine folder for manual review.
- **TRANSCODE** — runs them through the ffmpeg preset chosen in the dropdown (output lands next to the source file).
- **QUARANTINE & TRANSCODE** — transcodes them, then quarantines the originals.

Approving or quarantining opens the **TRACK ASSETS** pane.

**4. Track Assets**
Click **UPDATE GOOGLE SHEET** to push all approved (not yet tracked) assets to the configured Google Sheet. Both repo and quarantine assets are pushed. Each asset gets a row with status set to `received`, and QC failures are highlighted red in the sheet.

![Clicking UPDATE GOOGLE SHEET, then the new rows in the repository worksheet](docs/screenshots/10-track-sheet.gif)

The NOTES column carries the file-type emoji plus where the file came from — `created from …` for a transcode output, `renamed from …` for a file renamed during review, or both — and then, after a dash, anything the reviewer typed into the NOTES column on the NEW tab: `🎬 renamed from foo_v2.mov — client wants the darker grade`. See [Notes](#notes).

From there, update each asset's status in the sheet as it moves through production.

**Afterwards**
The **APPROVED** and **QUARANTINED** tabs show everything already in each state, so you can look back over past deliveries, check what's still waiting to reach the sheet, or re-transcode something without scanning it in again. See [Tabs](#tabs).

---

## Tabs

Three tabs sit opposite the logo:

| Tab | What it shows |
|---|---|
| **NEW** | The working view — scan, review, approve/quarantine, track. Selected by default. |
| **APPROVED** | Every approved asset in the repo. Browse, filter, and re-transcode. |
| **QUARANTINED** | Every quarantined asset. Same controls as APPROVED. |

**APPROVED and QUARANTINED each list both tracked and untracked assets** — everything in that state, whether or not it has reached the Google Sheet yet. The TRACKED column tells them apart, and you can filter on it to see just what's still waiting to be pushed.

The NEW tab reveals its panes as you go: **CHECK ASSETS** on its own at first, **REVIEW ASSETS** once a scan finishes, and **TRACK ASSETS** once you've approved or quarantined something. (If assets from an earlier session are still waiting to be pushed to the sheet, the track pane opens straight away, so you can always reach it.)

APPROVED and QUARANTINED are the same table as the review view — same sorting, filters, selection and clipboard copy — with three columns the review table doesn't have, and minus the version conflict column and the rename menu item, both of which only make sense while an asset is still awaiting review. The extra columns are **FILENAME** (the full name on disk, version and extension included, sitting next to NAME which shows only the id and description), **PROCESSED** (when the scan first saw the file) and **TRACKED** (whether it has reached the Google Sheet). Each also has its own preset dropdown and **TRANSCODE** button, so you can re-encode something that has already been approved or quarantined without scanning it in again. Approve and quarantine themselves stay on the NEW tab. They re-read `assets.json` each time you open them, so they always reflect what you just did on the NEW tab.

Note that the FOLDER column on the QUARANTINED tab shows where an asset was *delivered*, not the quarantine folder it now lives in — the original path is kept so you can see where it came from. Transcoding resolves the real location, so a quarantined asset is read from (and its output written to) the quarantine folder.

---

## Reviewing assets

The review table is built on [Tabulator](https://tabulator.info/) 6.5.2, vendored in `app/static/` — no build step or package manager involved. The same table powers the APPROVED and QUARANTINED tabs, so everything below applies there too, except [Version conflicts](#version-conflicts) and [Renaming](#renaming), which are NEW-tab only.

### Sorting

Click any column header to sort, click again to reverse. Duration and Size sort by real magnitude rather than by their displayed text, and Screen / Stem groups audio files together ahead of everything else.

**APPROVED and QUARANTINED open newest first** — most recently processed at the top, since those tabs are for looking back and the last delivery is usually the one in question. Assets scanned before cn4m recorded a processed date sink to the bottom rather than claiming to be the oldest or newest. Clicking any header replaces that ordering with your own, and because sorts are remembered per table, a sort chosen earlier wins on the next visit; right-click and **Reset column layout** to get the default order back.

### Filtering

Every column has a filter box under its header.

| Column type | Filter |
|---|---|
| **!** (version conflict) | dropdown: `higher exists` / `equal exists` |
| Folder, Name | type any text — matches anywhere in the value, case-insensitive |
| Screen, Version, Ext, Codec, Audio | dropdown of the values present in this scan |
| Filename, Processed *(browse tabs)* | type any text — for Processed, a date like `2026-09-06` narrows to that day |
| Width, Height, FPS, Rate, Bits, Ch, Duration, Size | number, with comparison operators |

Numeric columns accept operators, so you can type:

```
2992      exactly 2992
>3000     greater than 3000
>=3000    3000 or more
<3000     less than 3000
<=3000    3000 or less
!=1080    anything but 1080
```

**Duration filters in seconds and Size filters in MiB** (the units are shown in each box), even though the columns display a timecode and a human-readable size. Files with no value for a column — an audio stem has no width — are excluded whenever that column is filtered.

**Right-click any cell** for `Filter by "<value>"`, which fills in that column's filter box, plus options to clear that column's filter, clear all filters, or reset the column layout. On the NEW tab the same menu offers **Rename…** and **Edit note…** — see [Renaming](#renaming) and [Notes](#notes). With a files server configured it also opens the file in a player, previews it, or copies its address — see [Opening assets in a player](#opening-assets-in-a-player).

### Flagged assets

"Flagged" means the asset fails any QC rule — codec, resolution or framerate — i.e. the rows showing red cells. Red QC cells appear on every tab; these two buttons are on the NEW tab, above the table:

- **SHOW FLAGGED ONLY (n)** — narrows the table to flagged assets. The count tells you how many the scan found without your having to click. Combines with the column filters rather than replacing them.
- **SELECT ALL FLAGGED** — selects the flagged rows in place, ready for QUARANTINE or TRANSCODE.

![SHOW FLAGGED ONLY narrowing the review table to the nine flagged assets](docs/screenshots/06-flagged-only.gif)

Both turn orange while active, and both disappear if no QC rules are configured in `.env`. Both also reset on every scan — unlike the column filters, which carry over — so a new set of results always comes up unfiltered with nothing selected.

### Version conflicts

The narrow **!** column at the far left carries a caution icon when a delivery is *not* newer than an asset you have already approved:

| Icon | Meaning |
|---|---|
| amber triangle | **equal version already approved** — an approved asset carries this exact version, usually the same cut in another format (you approved `1000_test_v2.png`, and now `1000_test_v2.mov` turns up) |
| red triangle | **higher version already approved** — this delivery is behind what you hold (you approved `v008`, and now `v007` arrives) |

Hover the icon for the filename it collided with. The column has its own dropdown filter (`higher exists` / `equal exists`) so you can isolate them, and right-click works as it does anywhere else in the table.

**Only approved assets count as peers.** Two versions arriving in the same delivery are alternates that nobody has ruled on yet, so a dump containing `v007` and `v008` doesn't flag either of them. Quarantined assets aren't peers either — a redelivery at the same version is the expected fix after a rejection, not a problem.

**Only the version number orders anything.** `v02_nlc` and `v02_hap` are separate variants of one version, not a conflict, and neither is higher than the other whatever the suffixes do alphabetically. Zero-padding and case are ignored, so `v02` and `V2` are the same version. A version that isn't a number (`v_final`) is only ever compared for equality.

This is separate from QC flagging: a version conflict isn't a red cell, and SHOW FLAGGED ONLY won't narrow to it. It's a prompt to look, not a verdict — the delivery may well be a legitimate alternate.

### Renaming

Right-click a row on the **NEW** tab and choose **Rename…** to correct a filename in place — most useful when a delivery arrives at a repurposed or lower version number and you'd rather fix it than send it back. The box opens with the current filename and the stem selected, leaving the extension out of the selection the way a file manager does. Enter renames, Esc cancels.

The file is renamed in its own folder and immediately re-scanned, so the row comes back with freshly parsed screen and version fields and its version conflict re-evaluated — including on the row it collided with, which may lose its caution icon as a result. Your selection, sort and filters survive.

A rename is refused, with the reason shown in the box so you can correct it, if the name is empty, contains characters a Windows/SMB share won't accept (`< > : " / \ | ? *`), ends in a space or a full stop, matches one of your `EXCLUDE_FILES` patterns (the file would vanish on the next check), or collides with a file already in that folder. Nothing on disk is touched unless the rename goes through.

The original filename is recorded on the asset as `renamed from <original>` and travels with it into the Google Sheet's NOTES column. Renaming twice keeps pointing at the name the file actually arrived under, and renaming back to that name clears the note.

**Renaming is offered on the NEW tab only.** Once an asset is approved or quarantined its name is recorded in the Google Sheet, and renaming it here would quietly diverge from that.

**If you use cn4m-symmetry:** a rename here only renames the file in the cn4m repo — the symlink source is left untouched, so the two names diverge from that point on. Rename at the source instead if the original name matters downstream.

### Notes

Every table has a NOTES column, after VERSION, showing what the Google Sheet's NOTES cell will say: where the file came from (`renamed from …`, `created from …`), dimmed, and then whatever a reviewer has written about it. The file-type emoji the sheet also gets is left out here — the icon beside NAME already says that.

On the **NEW** tab the column is editable: **double-click** the cell, or right-click and choose **Edit note…**, type, and press Enter (Esc cancels, clicking away also saves). The note is saved against the asset straight away and shown under the table as `Note saved for <file>`; if saving fails, the cell reverts so the table never shows a note the sheet won't get. One line, up to 500 characters; runs of whitespace are collapsed. Clear the cell to remove a note.

When the asset is approved and tracked, the note lands in the sheet after the provenance and a dash — `🎬 renamed from foo_v2.mov — client wants the darker grade` — so what cn4m recorded and what a person said stay tellable apart. A note survives re-checking and renaming, like the provenance does.

**Notes are editable on the NEW tab only.** APPROVED and QUARANTINED show them but don't edit them — what's there has reached the sheet already, or is about to, and the sheet is the place to change it after that.

### Selecting

Tick rows individually, or use the checkbox in the header to select everything. **Selection follows your filters**: the header checkbox and SELECT ALL FLAGGED only ever touch rows you can currently see.

On the NEW tab a count sits next to the action buttons. Because a selection survives a filter change, it reads `12 selected (3 hidden by filter)` when some of the selected rows are no longer visible — worth a glance before approving or quarantining, since those actions move real files. On APPROVED and QUARANTINED the same count appears in the panel header (`14 assets · 3 selected`).

### Copying to a spreadsheet

Click anywhere in the table and press **Ctrl+C** (**Cmd+C** on Mac) to copy it to the clipboard as tab-separated text, ready to paste into Google Sheets or Excel. Column headers are included, and the values are copied as plain data — no icons or formatting.

**You copy what you can see**: only the rows passing the current filters are copied, in the current sort order. So to send someone the flagged assets from a delivery, click SHOW FLAGGED ONLY, then copy. Pasting *into* the table does nothing — it's a review table, not a spreadsheet.

### Column layout

Drag a column's edge to resize it, including narrower than its contents — long filenames get truncated with an ellipsis. Widths, order and the current sort are remembered in your browser between sessions.

Filters are deliberately **not** remembered, so a new scan always opens showing everything.

To get back to the defaults, right-click any cell and choose **Reset column layout**. Double-clicking a column's edge re-fits just that column to its contents.

### Opening assets in a player

QC means looking at the original, not a proxy — so cn4m transcodes nothing for viewing. Instead it knows each asset's address in two forms and hands it to whatever can play it. Right-click any row on any of the three tables:

| Item | What it does | Needs |
|---|---|---|
| **Open in IINA** (Mac) / **Open in mpv** (Windows, Linux) | Opens the original in the player, streamed off the files server. The browser asks *"Open IINA?"* the first time; tick *always allow* and it's one click from then on. Each open is recorded in the status rail and [the log](#the-log). | `FILES_URL`, and the player set up on the workstation (below) |
| **Preview** | Plays it in a dialog in the browser. Only offered for what a browser can play natively — an H.264 mp4, a png, a wav — so a ProRes or NotchLC `.mov` doesn't get one; that's what the player is for. Esc or click outside to close. | `FILES_URL` |
| **Copy URL** | Copies the HTTP address, for pasting into VLC's *Open Network*, Resolve, a message… | `FILES_URL` |
| **Copy path** | Copies the file's path on the SMB share, in the form your OS wants — `\\10.10.20.10\specs26\repo\…` on Windows, `/Volumes/specs26/repo/…` on a Mac — for any player that opens files rather than URLs. | `SHARE_PATH_WINDOWS` / `SHARE_PATH_MAC` |

![An approved asset playing in mpv, then the right-click menu with Open in mpv, Copy URL and Copy path](docs/screenshots/14-open-in-player-edit.gif)

Each item appears only when its setting is present, so an install without a files server simply has a shorter menu.

**On the cn4m host**, run the files server: [tools/files-server](tools/files-server/) is a single `caddy.exe` serving the workspace read-only over HTTP. `get-caddy.bat` fetches it once; `serve.bat` runs it in a console window until Ctrl+C. Nothing installs or auto-starts — if you want it up at boot, that's your Task Scheduler entry to make. Set `FILES_URL` to where it's listening. It runs on the host rather than in Docker on purpose: reads through Docker Desktop's bind mount top out around 200 MB/s, one ProRes 4K stream's worth; native reads do 10GbE line rate. Serving is a `sendfile` — no decode, no transcode — so a couple of users pulling 80 GB originals costs the host almost nothing.

**On each workstation**, once:

- **Mac** — install [IINA](https://iina.io/). That's it: IINA registers the `iina://` link cn4m uses out of the box.
- **Windows** — two zips, nothing to install:
  1. [mpv](https://mpv.io/installation/) — the Windows build. Unzip somewhere permanent, e.g. `C:\Tools\mpv\`.
  2. [mpv-handler](https://github.com/akiirui/mpv-handler/releases) — `mpv-handler-windows-amd64.zip`. Unzip to e.g. `C:\Tools\mpv-handler\`, run `handler-install.bat` (this registers the `mpv-handler://` link — the part the browser needs), then edit its `config.toml` and point it at mpv, backslashes doubled: `mpv = "C:\\Tools\\mpv\\mpv.com"`. Leave `ytdl` out; it's for YouTube-style sites.

  3. Copy [tools/mpv/mpv.conf](tools/mpv/mpv.conf) to `%APPDATA%\mpv\mpv.conf` (create the folder). Stock mpv reads ahead 150 MiB, which is under a second of a ProRes original — playback pauses every couple of seconds to refill. This file gives it 2 GiB of readahead and a bigger read buffer; the comments in it say what each line does.
  4. Back in cn4m, right-click any cell of the asset's row in the NEW, APPROVED or QUARANTINED table (the same menu that has *Filter by* and *Rename…*) → **Open in mpv**. The browser asks *"Open mpv-handler?"* — tick **Always allow** and it's one click from then on.

  Don't move either folder afterwards — the registration and the config both hold absolute paths.

  If playback still stalls with the config in place, press `i` in mpv for its stats overlay: the *Cache* line shows how far ahead it has read and how fast it is filling, and *Dropped* counts frames the decoder couldn't keep up with. A cache that never gets ahead means the network can't sustain the bitrate — a workstation on 1 GbE tops out around 110 MB/s, below a ProRes 422 HQ 4K stream — while dropped frames with a full cache mean the CPU can't decode it in real time.
- **Linux** — mpv from your package manager and mpv-handler from the AUR or its release page; same `config.toml`, and the same `mpv.conf` goes in `~/.config/mpv/`.

Each attempt is reported in the status rail and the log: `Opened in mpv: <file>` when the player took it, or `mpv didn't open (see README): <file>` when nothing claimed the link — which means the handler isn't registered on that machine. (The browser never tells the page which happened; cn4m infers it from whether the window lost focus to the player within a couple of seconds, which is reliable in practice but is an inference.) If the *"Open mpv-handler?"* prompt does appear but nothing plays, the mpv path in `config.toml` is wrong. **Copy path** and **Copy URL** work regardless.

Why URL schemes, and why HTTP: a web page cannot launch a local program with a file path — browsers refuse `file://` and `smb://` links from web pages for good reason. What it *can* do is hand a URL to an app that has registered a scheme for it, which is what IINA and mpv-handler provide, and both accept only http URLs — hence the files server. Same-machine, same-share, no proxies, no server load.

**Trust.** The files server has no login: anyone on the LAN who can reach port 2648 can read the workspace. That's cn4m's model throughout, but unlike the SMB share it doesn't ask for Windows credentials, so keep the port inside the LAN.

---

## The cn4m suite

cn4m is one of several tools sharing the same workflow and naming. The others live in their own repos and none of them are needed to run this one — they're listed here so the port allocation lives in one place.

![The status rail's tray open, listing recent messages from inbound and symmetry](docs/screenshots/15-suite-status-rail.gif)

The suite reserves the **264x** range so every tool can run side by side on one machine without colliding:

| Port | Service | In this repo |
|---|---|---|
| **2640** | cn4m web GUI (Flask) | ✔ |
| **2641** | cn4m task monitor (Flower) | ✔ |
| **2642** | cn4m message broker (Redis) | ✔ |
| 2645 | [cn4m-inbound](https://github.com/alokw/cn4m-inbound) | |
| 2646 | [cn4m-smartsync](https://github.com/alokw/cn4m-smartsync) | |
| 2647 | [cn4m-symmetry](https://github.com/alokw/cn4m-symmetry) | |
| 2648 | cn4m files server (Caddy, on the host — see [Opening assets in a player](#opening-assets-in-a-player)) | ✔ |
| 2649 | [cn4m-cascade](https://github.com/alokw/cn4m-cascade) | |

Only the first three are configured here, in [docker-compose.yaml](docker-compose.yaml). 2640 is ours end to end — it's the port Flask itself listens on. 2641 and 2642 are host-side mappings onto the stock ports inside the Flower and Redis images (5555 and 6379), which are left alone: the containers talk to each other over the Docker network, so `CELERY_BROKER_URL=redis://redis:6379/0` names the *container* port and is deliberately unchanged.

A thin rail across the top of the cn4m UI links to the other tools, marking cn4m itself as the one you're in. The links are built from the port plus `window.location.hostname`, so opening cn4m on the NAS from a laptop gives you links to the tools **on the NAS** — the list lives in `SUITE_TOOLS` at the top of [app/static/cn4m.js](app/static/cn4m.js), and adding a tool is one line.

The right of that rail is a status line, reporting what cn4m has just done (`Discovered 12 new assets`, `Approved 5 assets`, `12 assets pushed to the Google Sheet`) alongside anything the other tools have pushed to it. A scan or a transcode shows its percentage there while it runs (`45% · Transcoding 1000_test_v1.mov`), then the outcome. Click it for the last five entries with timestamps, the other tools' messages tagged with their name; click anywhere else or press Esc to close. Progress ticks are not kept — only outcomes — so the five slots aren't flushed by one long scan. The history is per-session and lives only in the browser, so a reload starts it fresh rather than presenting yesterday's activity as though it had just happened.

For more than the last five, the **full log** link at the bottom of that tray opens [`/log`](#the-log) in a new tab: the same entries with full dates, going back much further.

Publishing 2642 at all is only so you can inspect Redis from the host — the worker reaches it over the Docker network either way, and you can drop that mapping without affecting anything.

### Suite status feed

The status line in cn4m's rail isn't only cn4m's. The other tools can push short updates to it, so a glance at the top of the page tells you what the whole suite has been doing:

```
curl -X POST http://<cn4m-host>:2640/suite/status \
     -H "Content-Type: application/json" \
     -d '{"app": "symmetry", "message": "Synced 40 links", "level": "idle"}'
```

Form encoding works too, if that's easier from a shell script:

```
curl -X POST http://<cn4m-host>:2640/suite/status \
     -d app=inbound -d message="Received 12 files" -d level=working
```

| Field | | |
|---|---|---|
| `app` | required | Which tool it came from. Shown as an orange prefix, so keep it to the tool's name. |
| `message` | required | One short line. Whitespace is collapsed; anything past 160 characters is trimmed with an ellipsis rather than rejected. |
| `level` | optional | `idle` (default), `ok`, `working`, `warning`, `blocked` or `error` — colours the status dot — or `progress`, a live line that replaces the app's previous one (see below). Matched case-insensitively; an unrecognised value falls back to `idle` rather than failing the request, so a message is never lost to a bad level. |

#### Levels

| Level | Dot | Means |
|---|---|---|
| `idle` | grey | Nothing happening. The resting state, and what an unrecognised level becomes. |
| `working` | orange | In progress right now. |
| `ok` | green | Finished, nothing to do. |
| `warning` | yellow | Finished, but not cleanly. Nothing is broken and nobody must act now, but it shouldn't read as green — a run that completed partially, say one destination skipped because a NAS was off. |
| `blocked` | purple | Not finished: waiting on a person, with a timeout running. Actionable now, unlike `warning` — a destination is unreachable and the run is awaiting a decision. |
| `error` | red | Finished badly, or couldn't run at all. |
| `progress` | orange | A live line the app keeps replacing — `Sync in progress: 16%, 289 MB/s`. Painted like `working`, but not an event: see [Progress lines](#progress-lines). |

The distinction that matters most is `warning` against `blocked`. A `warning` is
historical — the run is over and this is the record of how it went. A `blocked`
is live: it's still on the clock, someone needs to act, and it will resolve into
something else on its own when they do or when the timeout expires.

A success and a failure are the same call with a different level — green and red respectively:

```
curl -X POST http://<cn4m-host>:2640/suite/status \
     -d app=cascade -d message="Published 40 links" -d level=ok

curl -X POST http://<cn4m-host>:2640/suite/status \
     -d app=cascade -d message="Publish failed: 3 of 40 links unresolved" -d level=error
```

Returns `201` with the stored entry, `400` if `app` or `message` is missing, `403` if a token is required and wrong, `503` if Redis is unreachable.

#### Progress lines

Every other level is an event: it joins the feed, the tray and the log. Something reporting a percentage every second is not an event, it's one line that keeps changing, and sending it as `working` fills all three with `16%`, `17%`, `18%`. Send it as `progress` instead:

```
curl -X POST http://<cn4m-host>:2640/suite/status \
     -d app=cascade -d message="Sync in progress: 16%, 289 MB/s" -d level=progress
```

A `progress` line **replaces** the app's previous one rather than being added — there is exactly one per app — and is painted on the rail with the working orange but recorded nowhere: not in the tray, not in the feed, not in the log. Put whatever is changing in the message; cn4m doesn't parse it, it just shows the latest. It's cleared by the app's next non-`progress` post, which is the outcome taking its place (`Synced 40 links`, `level=ok`), or after two minutes without an update, so a tool that dies mid-run doesn't leave its last percentage on the rail. While any progress line is live the UI polls every 2 seconds rather than 10, so it reads as live rather than as a slideshow. A one-off "starting" line is a `working` event, not `progress`.

`GET /suite/status` returns the feed, newest first, as `{"entries": [...], "latest_id": N, "progress": [...]}`. Pass `?since=<id>` for only what has arrived since — that's how the UI polls (every 10 seconds, or every 2 while something is in progress), so a message is never shown twice and a slow poll just catches up. `progress` is every app's live line, most recently updated first, returned on every poll regardless of `since`; the lines have no ids because they aren't events.

The feed lives in Redis, capped at the last 20 entries: it survives a page reload and a Flask restart, and every open browser sees the same thing. It is **activity, not an archive** — the last 2,000 lines are kept in [the log](#the-log), and anything worth keeping longer than that belongs in the Google Sheet.

**Security.** The endpoint is open by default, like the rest of cn4m, which assumes a trusted LAN. Setting `SUITE_STATUS_TOKEN` in `.env` requires callers to send it as an `X-CN4M-Token` header (or a `token` field) — worth doing the moment anything outside that LAN can reach port 2640, since this endpoint writes text that everyone's UI displays.

### The log

`/log` — linked as **full log** from the bottom of the rail's status tray — is the full record behind the rail: every line the other tools have pushed to the feed, plus every outcome cn4m itself has reported there (`Discovered 12 new assets`, `Approved 5 assets`, `Quarantined 2 assets`, `12 assets pushed to the Google Sheet`, `Transcoded 3 assets`, and any failure to reach cascade). Newest first, each line with its date and time, its level as the same coloured dot the rail uses, and every line tagged with the app it came from — cn4m's own included, since this is a log of the whole suite rather than a view from inside one tool. A text box filters on app or message, and an open log page stays live, polling for new lines the same way the rail does.

It lives in Redis alongside the feed, capped at the last 2,000 lines, so it survives reloads and restarts and every browser sees the same log. Progress ticks are never logged, only outcomes — the same rule as the tray — and neither is the `N assets waiting to be tracked` line the rail shows on load, which describes a state rather than reports an event and would otherwise be logged on every reload.

`GET /log/entries` returns it as JSON in the same shape as the feed (`{"entries": [...], "latest_id": N}`, `?since=<id>` supported, and the ids are shared with the feed). `POST /log` with `message` and optional `level` is how the UI records cn4m's own outcomes; it takes no token and pins the app name to `cn4m`, so the most it can be used for is a cn4m-tagged line in the log — it never writes to the rail.

### Triggering a cascade sync

A **sync** button sits beside the cascade link in the rail and fires a cn4m-cascade job hook. Point it at one in `.env`:

```
CASCADE_SYNC_URL=http://host.docker.internal:2649/api/hooks/jobs/<job-id>/run
CASCADE_SYNC_TOKEN=<bearer token>
```

Leave `CASCADE_SYNC_URL` unset and no button appears, so an install that doesn't run cascade isn't offered one that always fails. `CASCADE_SYNC_TOKEN` is optional — omit it for a hook that wants no auth.

**Use `host.docker.internal`, not `127.0.0.1`.** cn4m runs in a container, where `127.0.0.1` is the container itself. A hook you would reach on the host as `127.0.0.1:2649` is `host.docker.internal:2649` from in there; if cascade is itself a container on this Docker network, use its service name. A wrong host here shows up as `could not reach cascade: Connection refused` in the status rail.

The request is made by cn4m rather than by the browser, deliberately: the hook needs a bearer token, and a token the page can read is a token anyone with the page can read. Nothing about the target reaches the frontend — it only learns whether a button should exist.

Pressing it says nothing in the rail on success, deliberately: cn4m only knows that cascade *accepted* the request, and the job then runs on cascade's own clock. Everything about the sync itself — started, finished, failed — is cascade's to report, by posting to [the suite status feed](#suite-status-feed), and that is what appears in the rail, tagged `cascade`. The one thing cn4m reports on its own behalf is failing to reach cascade at all (`Cascade sync: could not reach cascade: Connection refused`), since a request that never arrived is not something cascade can tell you about.

**Upgrading from an earlier version?** The web GUI moved from 5000 to 2640 and Flower from 5555 to 2641, so `docker compose up -d` is required to republish the ports (a plain `restart` keeps the old mapping). Update any bookmarks.

---

## How it works (technical overview)

cn4m runs as four Docker services:

| Service | Role |
|---|---|
| `web` | Flask web server — serves the UI and handles HTTP requests |
| `worker` | Celery worker — runs all the background tasks (scanning, moving files, transcoding, Google Sheets) |
| `redis` | Message broker between Flask and Celery |
| `flower` | Celery task monitoring dashboard (http://localhost:2641) |

**The frontend** is two pages with no build step: jQuery, Bootstrap and Tabulator 6.5.2 are vendored as plain files in `app/static/`. `cn4m.js` polls the task status endpoint and owns the asset tables — column definitions, QC formatting, filters and selection. All three tables (review, repo, quarantine) are built by one `create_asset_table()` factory, differing only in whether rows are selectable and whether the TRACKED column is shown. Rows are a fixed height (`ROW_HEIGHT`, mirrored in `cn4m.css`) because Tabulator's virtual scroller estimates the unrendered rows from an average, and on long lists a per-row variance of a pixel is enough to leave the scrollbar out of step with the table. The second page, `/log` ([log.html](app/templates/log.html)), loads the same `cn4m.js` and calls only its log-page functions.

Two read-only endpoints back the browse tabs: `GET /assets/repo` and `GET /assets/quarantine` merge the tracked and untracked buckets and stamp each asset with `tracked`. `GET /untracked_count` reports how many assets are still waiting to be pushed to the sheet. These read `assets.json` directly rather than going through Celery, so **the `web` service mounts your workspace folder too** — read-only, since every mutation happens in the worker. If you add these routes to an existing deployment, `docker compose up -d` is required (a plain `restart` won't pick up a new volume).

**State** is stored in `assets.json` at the workspace root. Every file gets a unique ID (xxhash of its folder path + filename), and assets move through these buckets as they progress:

```
unreviewed_assets  →  untracked_repo_assets  →  tracked_repo_assets
                   →  untracked_quar_assets  →  tracked_quar_assets
                   →  unreviewed_flags
```

Actions that can be started from more than one tab look an asset up across *all* of these buckets rather than assuming it's still unreviewed, and resolve its path accordingly — a quarantined asset's stored `folder` is where it was delivered, but the file itself now lives in the quarantine folder.

One further top-level key, `pending_transcodes`, is not an asset bucket. A transcode output isn't an asset until the next scan finds it, so "created from `<source>`" is parked there — keyed by the ID that scan will compute for the file — and handed to the asset on discovery. Renaming an asset from the review pane records "renamed from `<original>`" on it directly. Both notes travel with the asset into the Google Sheet's NOTES column.

**All actions are async**: each button click fires a POST request that starts a Celery task, and the browser polls a `/status/<task_id>` endpoint to update the progress display.

**The worker runs as root** (via `C_FORCE_ROOT=1` in docker-compose). This is intentional: media deliveries arrive owned by `root` when mounted from the host, and the worker needs to write transcode outputs and move files throughout that tree. Running as a non-root user leaves it unable to write into the delivery folders. cn4m is meant to run on a single trusted workstation processing your own media, so container-root is an acceptable trade-off for reliable file access.

---

## Common operations

### Changing `.env` values

Running containers don't pick up `.env` changes automatically. The safe universal reload is:

```
docker compose down
docker compose up -d
```

(A plain `docker compose restart` works for most variables, but not for `WORKSPACE_FOLDER` — that path is baked into the volume mount at container *creation*, so it specifically needs the full down/up cycle.)

### Adding Python dependencies

Code changes are picked up automatically (the project folder is bind-mounted and both services hot-reload), but changes to `requirements.txt` require a rebuild:

```
docker compose down
docker compose build --no-cache
docker compose up -d
```

To try a package quickly without a rebuild (temporary — the container forgets it on recreate):

```
docker exec -it flask_app sh
pip install <package-name>
exit
```

### Handy Docker commands

```bash
docker ps                        # show running containers
docker compose logs -f web      # follow logs for a service (web / worker / redis / flower)
docker exec -it flask_app sh    # open a shell inside the Flask container
docker compose up --scale worker=3 -d   # run multiple Celery workers in parallel
```

---

## Troubleshooting

**"connect ENOENT \.\pipe\errorReporter" error from Docker at startup**
Add your Windows user to the docker-users group. In PowerShell (as Administrator):
```
net localgroup docker-users <your_windows_username> /add
```
Then restart Docker Desktop.

**Assets aren't showing up after a scan**
- Make sure the `WORKSPACE_FOLDER` path in `.env` matches the actual folder on your machine. The `repo\` and `quarantine\` subdirectories are auto-created if missing, but the parent folder must already exist.
- If you changed `WORKSPACE_FOLDER` recently, run `docker compose down && docker compose up -d` — a restart alone won't remount the volume.
- Run `docker compose logs worker` to see if there are any errors during the scan.

**Edits to the UI aren't showing up**
- **JavaScript / CSS** (`app/static/`) are read from disk on every request — a browser hard-refresh (`Ctrl`/`Cmd`+`Shift`+`R`) is enough.
- **Templates** (`app/templates/*.html`) are compiled and cached by Jinja. `TEMPLATES_AUTO_RELOAD` is enabled in `app/__init__.py` so template edits are also picked up on refresh; without it you would need `docker compose restart web` after every HTML change.
- **On debug mode:** Flask's `FLASK_ENV` variable was removed in Flask 2.3 and silently does nothing on modern versions, so it has been dropped from `docker-compose.yaml`. This project therefore runs with debug **off** — no interactive debugger and no automatic template reloading beyond the config flag above. To turn debug on for development, add `--debug` to the `flask run` command in `docker-compose.yaml`. Leave it off for anything internet-facing: the debugger allows arbitrary code execution.

**Google Sheets push fails**
- Confirm the service account email has Editor access to the sheet.
- Check that `GOOGLE_CREDS` in `.env` contains valid JSON on a single line.
- Run `docker compose logs worker` for the full error.

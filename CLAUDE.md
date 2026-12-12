# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

One-button scanning workflow for the Fujitsu ScanSnap iX500 on Linux. Press the hardware button, get a PDF. Supports three delivery modes: upload to Paperless-ngx via API, write to a Paperless consume folder, or local OCR via ocrmypdf. Ships as either a Docker container or a systemd+udev install.

## Architecture

Two core scripts:

- **`scan-button-poll`** — Polls the scanner button every 0.1s via `scanimage -A`; triggers `scan` on press with 3s debounce; sends push notifications via Apprise on success/failure
- **`ix500-profile`** — Writes `/var/lib/ix500-linux/profile.env` (`PROFILE=document|photo` + `PHOTO_*` settings, values `printf %q`-quoted). `scan` sources it on every run, so profile changes need no service restart and override the service env.
- **`scan`** — Photo profile (`PROFILE=photo`) is `run_photo_scan`, which exits before the document path runs: 600dpi, no despeckle/level/colour-detect/skip. Per print it writes a job to `PHOTO_SPOOL_DIR/<batch>/<batch>_NNNN/`: primary (`repair-lines` output, deskewed, then one `magick` call: `-gamma PHOTO_GAMMA` + `-resize` to `PHOTO_OUTPUT_RESOLUTION` + encode JPEG q95 4:4:4; exiftool assigns the sRGB ICC), `_original.tif` (untouched, deflate, capture resolution, no ICC), `_back.jpg` (same tone/resolution/ICC as the primary), `job.json`. `render_photo` takes the asset's role (primary/original/back) explicitly — the primary can itself be a TIFF. All settings are validated before scanimage runs, so a bad value never wastes a feed.
- **`repair-lines`** (python3/numpy/Pillow) — detects and inverts fixed vertical sensor lines (contrast-loss columns) via a per-column linear fit against neighbours; see README "Sensor-line repair". Tuned against real raws: earlier naive versions flagged print edges (now a 2% margin), echoes at ±REF px (now local-max only) and picture features (now top/bottom halves must both agree). Documents use `--lines` template mode instead (README "Document sensor-line repair"): free detection repairs table rules and chart gridlines on documents, so don't switch the document path to it. Template mode only touches the known positions, slid ±4mm as one pattern, with evidence from the median paper darkening. Photos (uncropped capture) use template mode too, with `--evidence banded` (per-brightness-band medians: the deviation flips sign shadows→highlights, so whole-column statistics cancel) and `--fix curve` (span measured against references 0.6mm away; each column's deviation from a 3-columns-each-side interpolated reference fitted per brightness bin and subtracted — `--fix interp`, replacing the columns by that interpolation, smears edges across wide lines); `PHOTO_SWCROP=true` still uses free detection. With `--roi`, template positions stay relative to the whole image's centre. Document output must stay byte-identical when the photo template code changes (and vice versa); compare old and new on a kept raw.
- **`ix500-immich-upload`** (python3 stdlib + curl) — systemd timer; uploads spooled jobs, verifies Immich's checksum before deleting, stacks primary→original→back, adds to the batch album; resumable via per-job `state.json`.
- **`scan`** — Document profile, the default: duplex TIFF capture at 300 DPI with bleed margin → optional per-page color/grayscale detection (10% saturation threshold) → per-page ImageMagick TIFF→PDF conversion concatenated with Ghostscript (`assemble_pdf`) → delivery via API upload, consume folder, or local OCR. `assemble_pdf` works one page at a time on purpose: a single `magick page-*.tiff out.pdf` over all pages loads every raw raster into RAM at once and OOM-killed on a large (29-page) scan.

### Docker deployment (recommended)

`Dockerfile` + `compose.yml` — Alpine-based container with all dependencies baked in. No host-side install beyond Docker. USB device passthrough via `/dev/bus/usb`. Always-running container replaces both systemd service and udev rule; Docker's `restart: unless-stopped` handles boot persistence.

```
cp .env.example .env   # fill in your settings
docker compose up -d
```

The poll loop handles scanner connect/disconnect natively (retries on error), so no udev trigger is needed.

### Systemd deployment (legacy)

Four components forming a hardware-to-PDF pipeline:

1. **`99-scansnap-ix500.rules`** — Udev rule that auto-starts the systemd user service when the scanner (USB `04c5:132b`) is plugged in
2. **`scan-button.service`** — Systemd user service that runs the polling script; restarts on failure with 5s delay
3. `scan-button-poll` + `scan` scripts (same as above)
4. Config in `~/.config/environment.d/scanner.conf`

Run `just install` to set up the systemd path interactively.

### System-level deployment (headless appliance / LXC)

`scan-button-system.service` — a system-scope variant of `scan-button.service` for hosts with no logged-in desktop session (e.g. a dedicated Proxmox LXC). No DBUS, no `%h`, no udev trigger — same always-retry poll loop as the Docker path handles connect/disconnect. Expects the repo checked out at `/opt/ix500-linux` and config at `/etc/ix500-linux/scanner.env` (`EnvironmentFile=`), and is enabled via `WantedBy=multi-user.target` instead of a user target. Not wired into `justfile`/`just install`; deployed by copying `scan-button-system.service` to `/etc/systemd/system/scan-button.service` and enabling it.

### Three modes

Determined automatically by environment variables:

- **Paperless API mode** (`PAPERLESS_URL` + `PAPERLESS_TOKEN` set): Builds the PDF with `assemble_pdf`, uploads to Paperless-ngx via `POST /api/documents/post_document/`. Paperless handles OCR, archiving, etc.
- **Paperless folder mode** (`PAPERLESS_CONSUME_DIR` set): Builds the PDF with `assemble_pdf`, writes it to the Paperless consume folder via a temp file + atomic rename so the poller never sees a partial PDF.
- **Local mode** (none of the above set): Runs `ocrmypdf` with Dutch+English OCR, saves to `~/Documents/scanner-inbox/`

### Configuration

All scanner settings are stored in `~/.config/environment.d/scanner.conf` so they're available to both the shell and systemd user services.

Environment variables:
- `SCANNER_DEVICE` — SANE device string (detected at install time, falls back to auto-detect if unset)
- `COLOR_DETECT` — `true` (default) or `false`; whether to auto-detect color vs grayscale per page
- `PAPERLESS_URL` — Paperless-ngx base URL (API mode)
- `PAPERLESS_TOKEN` — Paperless-ngx API token (API mode)
- `PAPERLESS_CONSUME_DIR` — Path to Paperless consume folder (folder mode)
- `APPRISE_URLS` — Space-separated Apprise notification URLs; unset disables notifications

## Usage

All operations are run via `just`:

| Command | Description |
|---|---|
| `just` | List available recipes |
| `just install` | Full interactive install (mode selection, scanner detection, config, activate) |
| `just check` | Check dependencies for all modes |
| `just status` | Show service status |
| `just logs` | Follow service logs |
| `just restart` | Restart the service |
| `just uninstall` | Remove installed files, service, and udev rules |

## Installation

```bash
just install
```

The interactive installer detects the scanner, asks for mode and preferences, configures settings, installs files, and activates the service. If upgrading from an older install with `paperless.conf`, the installer migrates settings automatically.

## Dependencies

**Docker (all baked into the image):**
- `sane-backends`, `imagemagick`, `ghostscript`, `bc`, `curl`, `apprise` (Alpine packages)
- Local OCR mode: `tesseract-ocr`, `tesseract-ocr-data-nld`, `ocrmypdf` (commented out in Dockerfile; adds ~250 MB)

**Systemd install (host packages):**
- **just** — task runner
- **SANE** (`scanimage`) — scanner driver interface
- **ImageMagick** (`magick`) — image manipulation and color analysis
- **Ghostscript** (`gs`) — concatenates per-page PDFs in `assemble_pdf`
- **bc** — floating point comparison for color detection
- **apprise** — push notifications (Pushover, Slack, email, and 100+ services)
- **curl** — Paperless API upload
- **ocrmypdf** + **Tesseract** with `nld` + `eng` — local OCR mode only

## Key Parameters

| Parameter | Value | Location |
|---|---|---|
| Scan resolution | 300 DPI | `scan` |
| Bleed margin | 10 mm | `scan` |
| Blank page skip threshold | `SWSKIP`, default 0 (off) | `scan` (`--swskip`) |
| Background white-point clip | `-level 0%,90%` | `scan` — fixes gray background/bleed-through/crease visibility that raw scanimage output has vs. OEM ScanSnap Manager |
| PDF JPEG compression | `-compress JPEG -quality 75` | `scan` `assemble_pdf` — `-quality` alone is a no-op for ImageMagick PDF output; without `-compress JPEG` a 300dpi color page is ~32MB per page instead of <1MB |
| PDF assembly | per-page `magick` TIFF→PDF, then `gs` concat | `scan` `assemble_pdf` — one page in RAM at a time; the old all-pages-at-once `magick` call OOM-killed on a 29-page scan |
| Color detection | `COLOR_DETECT` env var (default: true) | `scanner.conf` / `scan` |
| Grayscale conversion threshold | 10% saturation | `scan` |
| Button poll interval | 0.1s | `scan-button-poll` |
| Debounce period | 3s | `scan-button-poll` |
| USB command timeout | 30s | `scan-button-poll` (`SCAN_CMD_TIMEOUT`, wraps `scanimage` in `detect_device`/`get_button_state`) |
| OCR languages | `nld+eng` | `scan` (local mode only) |
| JPEG quality | 60 | `scan` (local mode only) |
| Photo profile | 600dpi capture; repaired, `-gamma 1.7`, 300dpi, sRGB-tagged JPEG q95 4:4:4 primary + untouched deflate TIFF original + JPEG q90 back, spooled then uploaded/stacked in Immich | `scan` `run_photo_scan`, `repair-lines`, `ix500-immich-upload`; settings via `ix500-profile` — see README "Photo profile" |
| Document line repair | `repair-lines --lines` on front pages before `-level`; `SENSOR_LINES_FRONT` default `-56.0,-24.1,-21.8,-19.8,-11.4,27.5` | `scan` `repair_doc_page` — `DOC_REPAIR_LINES`/`DOC_REPAIR_THRESHOLD`, see README "Document sensor-line repair" |
| Scratch dir | `/var/tmp` (override `TMPDIR`) | `scan` `SCRATCH_BASE` — deliberately not `/tmp`, which is often tmpfs; a big batch of ~32MB TIFFs there OOM-kills on a small host |

## Conventions

- The `scan` script keeps its resolved temp dir in `WORKDIR` (not `TMPDIR`) to avoid shadowing the standard env var. The *base* it's created under is `SCRATCH_BASE` = `${TMPDIR:-/var/tmp}` — `/var/tmp`, not `/tmp`, because `/tmp` is tmpfs on many distros and a large scan's TIFF working set there is unreclaimable RAM (this is what OOM-killed a 29-page scan on a 1GB LXC).
- `cleanup` (EXIT trap) only deletes `WORKDIR` on success or a pre-scan failure. If pages were captured and a later step failed, it renames the dir to `$SCRATCH_BASE/ix500-failed-<timestamp>/` for manual recovery (README "Recovering a failed scan"), pruning all but the newest such dir. `scan-button-poll` forwards the kept path into the failure notification by grepping `scan`'s stdout for `^Kept the scanned pages at:`.
- Photo jobs are assembled in `WORKDIR` (local disk, real extensions so exiftool recognises the format), copied to `<batch>/.<name>.partial` in the spool, then renamed. The uploader ignores dotted entries — never write a job straight into its final name.
- The uploader never deletes a spool job until every file's Immich checksum matches the local SHA-1 (Paperless taught us an upload API "OK" isn't proof the file is safe).
- `show_scan_log` filters the fujitsu backend's level-5 debug chatter (`read_from_buffer: nothing to do`, `buffer_isblank:`). Use it instead of a raw `cat` of the scanimage log.
- Color/grayscale detection runs in both Paperless and local modes when enabled — it reduces upload/file size.
- When `COLOR_DETECT=false`, all pages are converted to grayscale (no ImageMagick analysis).
- All dependencies are in `/usr/bin`; no Homebrew paths needed in the service file.
- `scan-button-poll` resolves the `scan` script path relative to its own location via `BASH_SOURCE`.
- `scan-button-poll` exports whatever device it finds as `SCANNER_DEVICE` before invoking `scan`, so `scan`'s own auto-detect (which also runs an untimed `scanimage -L` when `SCANNER_DEVICE` is unset) doesn't redundantly re-run on every trigger. The original user-configured value is kept separately in `USER_SCANNER_DEVICE`, which is what actually gates whether `scan-button-poll` auto-redetects on a polling error — don't confuse the two when reading the device-detection logic.

## Platform

Developed on Bluefin (Fedora Silverblue). Git commits are signed with a FIDO security key.

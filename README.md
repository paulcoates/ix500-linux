# ix500-linux

One-button scanning workflow for [Fujitsu ScanSnap iX500](https://www.fujitsu.com/global/products/computing/peripheral/scanners/scansnap/ix500/) on Linux.

Press the scanner button → get a PDF. That's it.

## Features

- **One-button scanning** - press the hardware button, get a PDF
- **Duplex A4 color** - scans both sides automatically
- **Optional blank-page skip** - off by default, see [Blank-page skip false positives](#blank-page-skip-false-positives)
- **Auto color/grayscale** - converts B&W pages to grayscale for smaller files
- **Three output modes** - upload to [Paperless-ngx](https://docs.paperless-ngx.com/) via API, write to a Paperless consume folder, or save locally with OCR
- **Clickable notifications** - open the result directly from the notification
- **Robust disconnect handling** - no crashes when scanner is unplugged
- **Photo profile** - switch to 600dpi lossless TIFF capture of photo prints for a photo library (e.g. Immich), see [Profiles](#profiles)

### Paperless-ngx API mode (recommended)
When `PAPERLESS_URL` and `PAPERLESS_TOKEN` are set, scans are uploaded directly to Paperless-ngx via its API. Paperless handles OCR, archiving, compression, and search.

### Paperless-ngx folder mode
When `PAPERLESS_CONSUME_DIR` is set, scans are written directly to the Paperless consume folder. Paperless picks them up from there.

### Local mode
Without Paperless configured, scans are processed locally with ocrmypdf (Dutch + English OCR, auto-rotate, deskew, cleanup) and saved to `~/Documents/scanner-inbox/`.

## Requirements

- **just** - task runner
- **sane-backends** (`scanimage`) - scanner driver
- **ImageMagick** (`magick`) - per-page image processing and PDF creation
- **Ghostscript** (`gs`) - concatenates the per-page PDFs into one document
- **bc** - floating point math for color detection
- **exiftool** - photo profile only: writes make/model/date EXIF tags
- **libnotify** (`notify-send`), **xdg-utils** (`xdg-open`), **xdg-terminal-exec** - desktop notifications

Local mode only:
- **ocrmypdf** - OCR and PDF creation
- **tesseract** with `nld` and `eng` language data

Paperless API mode only:
- **curl** - API upload

Run `just check` to see which dependencies are installed.

## Installation

```bash
just install
```

The interactive installer detects the scanner, asks for mode and preferences, configures settings, installs files, and activates the service.

## Usage

### One-button scanning
1. Put documents in the feeder
2. Press the blue Scan button on the scanner
3. Wait for desktop notification "Scan Complete"
4. Click the notification to open the result

### Manual scanning
```bash
scan                  # Auto-named: scan-YYYY-MM-DD-HHMMSS.pdf
scan my-document      # Custom name: my-document.pdf
```

### Profiles

The iX500 has one button, so what the button does is set by a profile,
switched with `ix500-profile`. It writes a small state file
(`/var/lib/ix500-linux/profile.env`, override with `PROFILE_FILE`) that
`scan` sources on every press, so a switch applies to the next scan without
restarting the service.

```bash
ix500-profile                                   # show the active profile
ix500-profile document                          # PDFs (Paperless / local OCR) — the default
ix500-profile photo PHOTO_BATCH=xmas-1995 PHOTO_DATE=1995-12
ix500-profile set PHOTO_ROTATE=90               # change a setting, keep the profile
ix500-profile unset PHOTO_DATE
```

#### Photo profile

For archival scans of photo prints. None of the document clean-up runs,
because each of those steps damages a photo: the `-level 0%,90%` white-point
clip blows out highlights, `--swdespeck` removes grain and fine detail,
colour detection turns sepia prints grey, and the JPEG q75 PDF loses detail
for good. Instead:

- 600dpi colour (the iX500's optical maximum, 8 bits per channel), with no
  despeckle and no blank skip. `--swcrop` still trims the background.
- The front of each print is saved as `PHOTO_OUTPUT_DIR/<batch>/NNNN.tif`,
  a deflate-compressed lossless TIFF with 600dpi and EXIF Make/Model/
  ImageDescription set, plus DateTimeOriginal if `PHOTO_DATE` is set
  (otherwise a photo library files everything under the day you scanned it).
- Backs (duplex) go to `<batch>/backs/NNNN-back.jpg` (JPEG q90, 4:4:4),
  paired with the front by number. Backs often carry a handwritten date or
  names. Exclude `**/backs/**` in your photo library to keep them out of
  the timeline.
- Nothing is discarded. Each back's measured grey standard deviation is
  logged. Once you've looked at real values, setting `PHOTO_BACK_BLANK_STDDEV`
  *moves* backs below it to `backs/blank/` for bulk deletion later.
- Numbering continues across button presses within a batch, and files are
  copied in under a dotted temporary name then renamed, so a library scan
  never sees a partial file.

| Setting | Default | |
|---|---|---|
| `PHOTO_OUTPUT_DIR` | — (required) | Where batch folders are created. Set in the service env, not the profile |
| `PHOTO_OUTPUT_REQUIRE_MOUNT` | `false` | `true` refuses to scan unless `PHOTO_OUTPUT_DIR` is a mountpoint. Set it when that dir is a bind/NFS mount, so a missing mount can't put photos on local disk |
| `PHOTO_BATCH` | today's date | Batch folder name (sanitised to `A-Za-z0-9._-`) |
| `PHOTO_DATE` | — | `YYYY`, `YYYY-MM` or `YYYY-MM-DD` → EXIF DateTimeOriginal (missing parts = 01) |
| `PHOTO_ROTATE` | `0` | `90`/`180`/`270` — lossless rotation of fronts and backs; feed a batch in one orientation |
| `PHOTO_RESOLUTION` | `600` | 50–600 |
| `PHOTO_SOURCE` | `ADF Duplex` | or `ADF Front` to skip backs |
| `PHOTO_BGCOLOR` | `Default` | `White`/`Black` — scanner background colour option; may help cropping of direct-fed prints |
| `PHOTO_OVERSCAN` | `On` | `Default`/`Off` — the backend notes overscan may conflict with bgcolor |
| `PHOTO_BACK_BLANK_STDDEV` | off | e.g. `0.02` — see above; measure first |
| `KEEP_RAW` | `false` | `true` keeps the untouched scanimage TIFFs in `$TMPDIR/ix500-raw-<ts>/` for comparing settings (newest `KEEP_RAW_COUNT`, default 3; skipped if it would leave <1GB free) |

Tips: feed one print at a time to start with. Use a carrier sleeve for
fragile or valuable prints. Note that `--swcrop` then crops to the sleeve,
not the print, and the sleeve adds haze. Clean both glass strips before a
photo session: dust shows up as thin vertical lines that text documents hide.

Memory: at 600dpi an uncropped full page is ~113MB raw. Converting one
measured ~440MB peak RSS in ImageMagick, and a cropped print is a fraction
of that. Pages are processed one at a time.

### Service management
```bash
just status    # Show service status
just logs      # Follow service logs
just restart   # Restart the service
just uninstall # Remove everything
```

## Configuration

Settings are stored in `~/.config/environment.d/scanner.conf` (managed by `just install`):

| Variable | Description |
|---|---|
| `SCANNER_DEVICE` | SANE device string (auto-detected if unset) |
| `COLOR_DETECT` | `true` (default) or `false` — auto-detect color vs grayscale per page |
| `SWSKIP` | `0` (default, disabled) — % dark-pixel threshold below which a page-side is discarded as blank. See [Blank-page skip false positives](#blank-page-skip-false-positives) before raising it |
| `PAPERLESS_URL` | Paperless-ngx base URL (API mode) |
| `PAPERLESS_TOKEN` | Paperless-ngx API token (API mode) |
| `PAPERLESS_CONSUME_DIR` | Path to Paperless consume folder (folder mode) |
| `TMPDIR` | Scratch dir for page TIFFs (default `/var/tmp`) — see [Scratch space](#scratch-space) |
| `PROFILE` | `document` (default) or `photo`. Normally set via `ix500-profile`, see [Profiles](#profiles) |
| `PHOTO_*`, `KEEP_RAW` | Photo profile settings, see [Photo profile](#photo-profile) |

### Scratch space

`scan` writes the intermediate page TIFFs to `/var/tmp` (a 300dpi colour A4
page is ~32MB of TIFF, so a big batch is hundreds of MB). It deliberately
does **not** use `/tmp`: on many systemd distros that's `tmpfs` (RAM-backed),
and on a memory-constrained host a large scan there can exhaust RAM and get
OOM-killed mid-job. Point `TMPDIR` elsewhere if `/var/tmp` isn't a good home
for transient files on your system.

### Recovering a failed scan

If `scanimage` captured pages but a later step failed (PDF assembly, upload,
consume-folder write), `scan` keeps the captured TIFFs at
`$TMPDIR/ix500-failed-<timestamp>/` instead of deleting them, and the
failure notification names the path. Re-run just the assembly + delivery
against that directory — no need to feed the paper again:

```bash
SCAN_DIR=/var/tmp/ix500-failed-2026-08-30-113346   # from the notification
for p in "$SCAN_DIR"/page-*.tiff; do
  magick "$p" -compress JPEG -quality 75 "$p.pdf"
done
gs -q -dNOPAUSE -dBATCH -dSAFER -sDEVICE=pdfwrite \
  -sOutputFile="$SCAN_DIR/recovered.pdf" "$SCAN_DIR"/page-*.tiff.pdf
```

Then move `recovered.pdf` into your consume folder (or upload it). Only the
most recent failed scan is kept; older ones are pruned automatically, and
`systemd-tmpfiles` clears `/var/tmp` after 30 days regardless.

### Blank-page skip false positives

`scan` used to hardcode `--swskip 20` (discard any page-side under 20% dark
pixels, meant to drop truly-blank duplex backsides). Confirmed on a real
document that this also drops legitimate pages: a signature page — mostly
white, just a signature and a couple of printed lines — was under 20% ink
coverage, so the SANE `fujitsu` backend discarded it *before* `scan` ever
saw an image for it. There's no captured file to recover and nothing in
the log by default — the batch just quietly ends up short, and the ADF's
subsequent attempt to keep going surfaces as a misleading "Document feeder
out of documents" once the tray is genuinely empty.

`SWSKIP` now defaults to `0` (disabled) for exactly this reason — a false
positive here is silent, unrecoverable data loss, which is worse than an
occasional true-blank backside making it into the output PDF. If you want
it back, `scan` always runs with `SANE_DEBUG_FUJITSU=5` (quiet — only the
skip decision logs at that level, not full USB traffic) and turns any
discard into a `WARNING: N page-side(s) discarded as blank ...` line that
`scan-button-poll` folds into the Apprise notification, so a bad threshold
is visible immediately instead of silent. Raise `SWSKIP` only after
measuring real ink coverage across your own documents' blank backsides —
don't guess a number.

### Scanner options (in `scan`, document profile)

| Option | Value | Purpose |
|--------|-------|---------|
| `--swskip` | `$SWSKIP` (default 0%) | Skip blank pages — see [Blank-page skip false positives](#blank-page-skip-false-positives) |
| `--swcrop` | yes | Auto-crop borders |
| `--swdespeck` | 2 | Remove small artifacts |
| `--overscan` | On | Better feed handling |
| `--prepick` | On | Pre-pick next page (faster) |
| `--buffermode` | On | Faster processing |

### OCR options (local mode only, in `scan`)

| Option | Value | Purpose |
|--------|-------|---------|
| `-l` | nld+eng | Languages (Dutch + English) |
| `--rotate-pages-threshold` | 2 | Aggressive rotation fix |
| `-O` | 3 | Maximum optimization |
| `--jpeg-quality` | 60 | Good compression |
| `--jbig2-lossy` | yes | Better text compression |

### Color detection
Pages with <10% color saturation are converted to grayscale automatically.

## How it works

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Button     │────▶│ scan-button  │────▶│ scan script     │
│  pressed    │     │ -poll        │     │                 │
└─────────────┘     └──────────────┘     └─────────────────┘
                                                  │
                    ┌─────────────────────────────┘
                    ▼
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  scanimage  │────▶│ ImageMagick  │────▶│ Paperless API / │
│  (SANE)     │     │ (PDF)        │     │ folder / OCR    │
└─────────────┘     └──────────────┘     └─────────────────┘
```

1. **Button poll service** checks scanner button every 100ms
2. **scanimage** captures duplex color TIFF pages
3. **ImageMagick** cleans up each page, detects color vs grayscale, renders it to a one-page PDF; **Ghostscript** concatenates them (done per-page to bound memory use on large scans)
4. Delivery: **Paperless API** upload, **Paperless folder** write, or local **ocrmypdf**
5. **Clickable notification** confirms completion

## Tested on

- **OS**: [Bluefin](https://projectbluefin.io/) (Fedora Silverblue based)
- **Scanner**: Fujitsu ScanSnap iX500
- **SANE**: sane-backends with fujitsu driver

Should work on any Linux with SANE support for the iX500.

## Credits

- [Rida Ayed's ix500 Linux guide](https://ridaayed.com/posts/setup_fujitsu_ix500_scanner_linux/) - scanner options and swskip threshold
- [foxey/scanbdScanSnapIntegration](https://github.com/foxey/scanbdScanSnapIntegration) - inspiration for button daemon
- [OCRmyPDF](https://ocrmypdf.readthedocs.io/) - excellent OCR tool

## License

MIT

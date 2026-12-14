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
- **Photo profile** - 600dpi capture of photo prints with sensor-line repair, uploaded to Immich as a stack (repaired / lossless original / back), see [Profiles](#profiles)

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
- **exiftool** - photo profile only: writes make/model/date EXIF tags and the sRGB ICC profile
- an **sRGB ICC profile** - photo profile only, optional (see "Tone, resolution and colour"); Debian/Ubuntu `libgs-common`, installed with Ghostscript
- **python3** with **numpy** + **Pillow** - `repair-lines` (both profiles; set `DOC_REPAIR_LINES=false` to scan documents without it) and `ix500-immich-upload`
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

For archival scans of photo prints into [Immich](https://immich.app/). None
of the document clean-up runs, because each of those steps damages a photo:
the `-level 0%,90%` white-point clip blows out highlights, `--swdespeck`
removes grain and fine detail, colour detection turns sepia prints grey, and
the JPEG q75 PDF loses detail for good.

Per print (one sheet through the ADF), `scan` writes a *job* to
`PHOTO_SPOOL_DIR/<batch>/<batch>_NNNN/`:

| File | What |
|---|---|
| `<batch>_NNNN.jpg` | **Primary**: sensor lines repaired, straightened and trimmed (see below), tone-corrected, downsampled to 300dpi and tagged sRGB (see "Tone, resolution and colour"), JPEG q95 4:4:4 (or TIFF with `PHOTO_PRIMARY_FORMAT=tiff`) |
| `<batch>_NNNN_original.tif` | The untouched 600dpi capture of the print plus a 6mm border, cropped but never resampled, no tone change, no ICC profile, lossless deflate TIFF |
| `<batch>_NNNN_back.jpg` | The back of the print (duplex), straightened and trimmed, tone, resolution and sRGB tag as the primary, JPEG q90. Often carries a handwritten date or names |
| `job.json` | Album, date, file roles, repaired column count, `gamma`, `output_resolution`, `icc` (profile name or null) |

All three get EXIF Make/Model, plus DateTimeOriginal from `PHOTO_DATE`.
The primary and back's EXIF Software names the gamma applied, e.g.
`ix500-linux scan (photo profile, gamma 1.7)`.
Without a date, Immich files the photos under the day they were scanned.
Only lossless rotation is ever applied to the original. Jobs land in the
spool via a dotted temporary dir and a rename, and numbering continues
across button presses (`<batch>/.counter`). The button press finishes once
the job is spooled and never waits on Immich.

**`ix500-immich-upload`** (systemd timer every minute, also started by
`scan` after each photo scan) then, per job:

1. uploads each file via `POST /api/assets`
2. verifies the checksum Immich stored equals the local SHA-1, so a spool
   copy is only deleted once Immich has proven it holds the exact bytes
3. stacks them in this order: primary on top, then original, then back,
   explicitly setting the primary and reading it back
4. tags the primary `date-is-wrong` (`IMMICH_UNDATED_TAG`) unless
   `PHOTO_DATE` was set, because the scan time isn't when the photo was taken
5. adds **only the primary** to the `Scanned Photos` album
   (`IMMICH_ALBUM`). People sort prints into their own albums from there.
   Immich collapses stacks in the timeline but not in album views, so the
   original and back are reached through the primary's stack instead.
6. deletes the job from the spool

Progress is saved to the job's `state.json` after every step, so a crash or
Immich outage resumes where it left off. Failures send an Apprise alert
(at most one per `IMMICH_ALERT_INTERVAL` minutes) and a "recovered" message
afterwards. Requires `IMMICH_URL` and `IMMICH_API_KEY`. The key needs asset
upload/read, stack create and album create/read/add.

**Deskew and trim (`deskew-trim`, default).** The scanner's own auto-crop is
turned off (`PHOTO_SWCROP=false`), so the print sits on the plain scanner
background. A colour-difference outline finds it roughly. That outline also
takes in the soft shadow a print casts, and the bright glint off its leading
edge, so the result is 1.5–2.5mm too big. Each side is then refined at full
resolution to the sharp brightness step where the print actually starts,
measured in 12 slices and line-fitted. The angle is corrected from those
edges, the image is rotated (sub-degree, cubic), and the crop goes 0.5mm
inside the *innermost* point of every edge line. That way a print trimmed
slightly out of square, or the small kink the trailing edge gets as it
leaves the rollers, still leaves no background. The original is just the
print's bounds plus 6mm, cropped without resampling. A white print back on
the light background often has no clear edge on one side; that side is
placed from the opposite one using the front's measured size. Any failure
falls back to the plain capture with a `WARNING` in the notification.
Measured on a 7×5 print: −0.55° outline estimate refined to −0.36°, all
four corners clean, ~21s per print on the iX500 container, 673MB peak RSS.

**Sensor-line repair (`repair-lines`).** A sheet-fed scanner reads every page
through the same fixed sensor pixels, so a scratch or film on the glass marks
the same columns of every scan. On the iX500 this was developed for, those
columns lose contrast: lighter than their neighbours on dark photos,
darker on white paper.

With deskew + trim (the default) the capture is uncropped, so the lines sit
at known distances from the paper-path centre, and the photo repair uses
the same **template** as documents (`SENSOR_LINES_FRONT`, slid up to ±4mm
as one pattern, matched only inside the print). Two things differ from
documents. Evidence is split by brightness: a line's deviation flips sign,
lighter than its neighbours in shadows and darker in highlights (measured
+12.7 levels below 30, −13.8 above 160 on the worst line), so one median
over the whole column cancels to 1.5–5 levels and free detection found only
3 of 5 lines on a test print. And because no single gain/offset follows
that deviation, each line column gets its own correction curve: its
deviation from an interpolated reference (3 good columns either side) is
measured per brightness level down the whole print, and that curve is
subtracted, at capture resolution. The column keeps its own detail;
replacing it by interpolation instead smeared edges that cross a wide line
(a beard became a ladder). The span is measured per line against
references 0.6mm away, since in highlights a line's dip is up to ~0.8mm
wide (8–14 columns at 600dpi, 2-column margin). On that test print every
line's residual dropped to within the pixel noise in both dark and bright
bands.

With `PHOTO_SWCROP=true` the print's position is unknown, so it falls back
to free detection: `repair-lines` finds narrow (≤4px) columns whose
deviation from their neighbours is systematic and brightness-correlated
along the full height. It checks the top and bottom halves independently,
keeps only local maxima (so a line's echo in neighbouring columns doesn't
also get "repaired"), and ignores a 2% edge margin. Each bad column is then
fitted as `observed = a·true + b` against its neighbours and the fit is
inverted, keeping the real detail rather than blurring it. It runs up to 3
passes for clustered lines and logs every repaired column. On an uncropped
scan it runs only inside the print (`--roi`, the print's bounds less 3mm),
because the print's own vertical edges otherwise look exactly like lines. No calibration is
needed, so it doesn't matter where the auto-crop puts the print. The
untouched capture is always kept as the original.

Documents use the same repair in **template mode** (see
[Document sensor-line repair](#document-sensor-line-repair)).

**Tone, resolution and colour.** Applied to the primary and the back only,
in this order: line repair (at capture resolution), deskew + trim, then one
`magick` call that rotates, applies `-gamma PHOTO_GAMMA`, resizes to
`PHOTO_OUTPUT_RESOLUTION` and encodes. Doing the curve and the resize in
the same call keeps them at ImageMagick's internal 16-bit depth, so the
resize averaging fills the gaps the curve opens in deep shadows. The curve
comes after the line repair, because lifting shadows makes unrepaired lines
much more visible. The back's blank-detection stddev is measured before the
curve, so `PHOTO_BACK_BLANK_STDDEV` values don't depend on the gamma.

- **Tone**: raw SANE output from this scanner is too dark in the midtones
  (flash-lit skin at L\* 31–55 instead of ~60–75), while highlights are
  fine. That's the device, not the print, so the fix is a fixed curve
  rather than auto-levels. `PHOTO_GAMMA=1.7` is an **interim** value. A
  per-channel curve measured from a grey-scale card will replace it.
- **Resolution**: prints hold no detail above ~150 cycles/inch, and a
  600→300→600 round trip differs by less than the pixel noise. Scanning at
  600dpi still helps, because the column repair is near-lossless there, but
  storing the primary at 600dpi only stores noise. The original keeps
  capture resolution.
- **Colour**: an sRGB ICC profile is *assigned* to the primary and back
  (exiftool `-ICC_Profile<=`, no pixel change). The original is left
  untagged: it's uncalibrated scanner data, and a tag would claim a colour
  space it isn't in. The profile is `SRGB_ICC`, or the first found of
  `/usr/share/color/icc/colord/sRGB.icc`,
  `/usr/share/color/icc/ghostscript/srgb.icc` and Ghostscript's
  `iccprofiles/srgb.icc`. On Debian/Ubuntu, `libgs-common` (pulled in by
  `ghostscript`) provides `/usr/share/color/icc/ghostscript/srgb.icc`.
  Without one, the scan prints a `WARNING` and goes out untagged; it never
  fails over this.

Feed prints **top edge first**, picture facing the same way as a document.
They then come out upright with no rotation, portrait or landscape. Only
prints wider than the feeder (~21cm) need to go in sideways with
`PHOTO_ROTATE`. Use a carrier sleeve only for fragile prints. `--swcrop` then
crops to the sleeve, and the sleeve adds haze and its own scratches.

| Setting | Default | |
|---|---|---|
| `PHOTO_SPOOL_DIR` | (required) | Spool for jobs. Set in the service env, not the profile |
| `PHOTO_SPOOL_REQUIRE_MOUNT` | `false` | `true` refuses to scan unless the spool is a mountpoint, so a missing bind/NFS mount can't fill local disk |
| `PHOTO_BATCH` | today's date | Immich album name (the spool dir/file names use a sanitised copy) |
| `PHOTO_DATE` | (none) | `YYYY`, `YYYY-MM` or `YYYY-MM-DD` → EXIF DateTimeOriginal (missing parts = 01) |
| `PHOTO_ROTATE` | `0` | `90`/`180`/`270`, lossless, applied to all files |
| `PHOTO_RESOLUTION` | `600` | 50–600, capture resolution (and the original's) |
| `PHOTO_OUTPUT_RESOLUTION` | `300` | 50–600 and ≤ `PHOTO_RESOLUTION`: primary and back are downsampled to this |
| `PHOTO_GAMMA` | `1.7` | 0.5–3.0 midtone lift on the primary and back (`>1` brightens, `1.0` = off). Interim, pending grey-card calibration |
| `SRGB_ICC` | (probed) | sRGB profile assigned to the primary and back. Set in the service env, not the profile |
| `PHOTO_SOURCE` | `ADF Duplex` | or `ADF Front` to skip backs |
| `PHOTO_REPAIR_LINES` | `true` | sensor-line repair on the primary |
| `PHOTO_REPAIR_THRESHOLD` | `3` | detection threshold in 0–255 levels. Real lines measured 4–19 (template mode: 4.5–22 per brightness band) |
| `PHOTO_PRIMARY_FORMAT` | `jpeg` | `tiff` for a lossless primary too |
| `PHOTO_SWCROP` | `false` | `true` = the scanner's own axis-aligned crop instead of deskew + trim |
| `PHOTO_BGCOLOR` / `PHOTO_OVERSCAN` | `Default` / `On` | scanner background/overscan options |
| `PHOTO_BACK_BLANK_STDDEV` | off | e.g. `0.02`: backs below this are parked in `<batch>/blank-backs/` and not uploaded. Every back's stddev is logged; measure first (blank backs measured ~0.015 fed directly, ~0.16 through a carrier) |
| `KEEP_RAW` | `false` | `true` keeps the raw scanimage TIFFs in `$TMPDIR/ix500-raw-<ts>/` (newest `KEEP_RAW_COUNT`, default 3; skipped below 1GB free) |

**Orientation (`ix500-immich-enhance`).** A systemd timer runs every 2 min.
For each new primary in Scanned Photos, it decides which way is up and
applies Immich's *non-destructive* rotate edit (clockwise angle; undoable
in Immich's editor). Assets someone already edited are left alone. Which way
is up takes content recognition, so the Immich preview is run through OpenCV's
YuNet face detector at 0/90/180/270. YuNet still finds clear faces when
rotated, so each orientation is scored by its lead over the weakest one.
Prints with no clear verdict are left as scanned (prints are fed top edge
first); set `IMMICH_ROTATION_TAG` to tag them instead. State is kept in
`<spool>/.enhance-state.json`. `--image FILE` prints a verdict for a local
file.

Memory: measured peaks of ~440MB (ImageMagick on an uncropped 600dpi full
page) and ~370MB (`repair-lines` on a 13MP print). They're never concurrent,
so budget about 1GB plus headroom.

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
| `PHOTO_*` | Photo profile settings, see [Photo profile](#photo-profile) |
| `DOC_REPAIR_LINES`, `DOC_REPAIR_THRESHOLD`, `SENSOR_LINES_FRONT`, `SENSOR_LINES_BACK` | Document line repair, see [Document sensor-line repair](#document-sensor-line-repair) |
| `KEEP_RAW`, `KEEP_RAW_COUNT` | `true` keeps the raw scanimage TIFFs (either profile) in `$TMPDIR/ix500-raw-<ts>/` |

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

### Document sensor-line repair

The scanner's fixed sensor lines (see "Sensor-line repair" under
[Photo profile](#photo-profile)) mark documents too. They show as faint
light or dark streaks through text and shaded areas. `scan` repairs each
front page with `repair-lines --lines` before the background clean-up,
because `-level` clips white paper and wipes out most of the evidence.

Free detection doesn't work on documents. Table rules, form boxes and chart
gridlines are narrow, full-height and systematic too. Tried on 106 real pages
from Paperless, it flagged rules on most of them. Template mode only looks
at known positions:

- `SENSOR_LINES_FRONT` / `SENSOR_LINES_BACK` hold the line positions, in mm
  from the page centre.
- The lines sit at fixed places in the paper path, but the page lands a
  millimetre or so off centre. So the whole pattern is slid as one, ±4mm,
  to find each page's offset.
- Evidence is each column's median darkening of plain paper against its
  neighbours. Text barely moves a median. A printed rule is far darker
  than any sensor line, so it's ignored (`--max-strength`).
- A page is only touched when at least 2 of the lines are evident.

- Only paper blocks count towards agreement. The repair subtracts the
  measured brightness offset from light pixels, tapering to zero when
  the darkest RGB channel reaches 180. Dark strokes are left intact.

| Setting | Default | |
|---|---|---|
| `DOC_REPAIR_LINES` | `true` | `false` skips the repair |
| `DOC_REPAIR_THRESHOLD` | `1.5` | minimum evidence (levels of paper darkening) |
| `SENSOR_LINES_FRONT` | `-56.0,-24.1,-21.8,-19.8,-11.4,27.5` | measured on this iX500 (photo and document scans agree) |
| `SENSOR_LINES_BACK` | empty | the back sensor showed nothing that recurs |

Set them in `scanner.conf` or with `ix500-profile set`. To re-measure after
cleaning the glass (or on another scanner), scan with `KEEP_RAW=true` and run
`repair-lines --dry-run` (free detection) on the kept front pages of a plain
document. Lines that recur at the same mm on every page are the sensor's.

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
3. **repair-lines** removes the scanner's fixed sensor lines (front pages, template mode)
4. **ImageMagick** cleans up each page, detects color vs grayscale, renders it to a one-page PDF; **Ghostscript** concatenates them (done per-page to bound memory use on large scans)
5. Delivery: **Paperless API** upload, **Paperless folder** write, or local **ocrmypdf**
6. **Clickable notification** confirms completion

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

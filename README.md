# camera.py — Automatic Photo/Video Import & Upload

Watches a camera's memory card (mounted as a drive letter), imports anything
new into a local archive, cleans it up, uploads it to Google Photos via
`rclone`, and safely ejects the card. Designed to be fired by Task Scheduler
when the camera is plugged in.

## What it does, in order

1. **Detect new files** on the camera (`H:\DCIM\100MEDIA`; the drive letter is
   the `CAMERA_DRIVE` constant, also used for the eject) by comparing
   size and capture time — not filename — against everything already archived
   in `originals`. This matters because SD cards get swapped/reset and cameras
   reuse filenames (e.g. `SUNP0288.JPG`); a plain name-based diff would
   silently skip a brand-new photo that happens to share a name with an old
   one. Capture times on the FAT card shift by exactly one hour across a DST
   change, so a difference of 0 or 3600 s still counts as the same file.
   Leftovers from an interrupted earlier run (`inbox`/`upload`) are resumed.
2. **Copy new files** into `inbox` (working copy) and `originals` (permanent
   local archive, untouched forever) under a collision-proof name:
   `YYYYMMDD_HHMMSS_<originalname>`, using the EXIF `DateTimeOriginal` when
   available, falling back to the file's own mtime.
3. **Convert `.AVI` videos to `.mp4`** (inbox copy only) with the correct
   `creation_time` embedded, because Google Photos reads a video's "date
   taken" from MP4/MOV container metadata and this camera's AVI files don't
   carry anything it recognizes — uploaded as-is, they'd all show today's
   date instead of when they were shot. It also writes an experimental
   `Keys:CreationDate` tag (local time + explicit offset, the same way
   iPhone videos encode it) as a low-risk attempt to also get the
   `GMT+03:00`-style label Google shows for some videos — this part is
   unproven; the `creation_time` fix is what actually guarantees the
   correct displayed time regardless of whether the experiment does
   anything.
4. **Eject the camera** as a USB device (the same as "Safely Remove
   Hardware"): the drive letter is mapped to its disk, then to the camera's
   `USB\VID_...` device node, and Windows is asked to remove it. If that
   fails or Windows vetoes it, the script falls back to the older volume
   lock/dismount/eject (which leaves the USB device present as a raw volume).
5. **Strip GPS data** from JPEGs and set the correct UTC offset tags
   (`exiftool`), so timestamps display correctly without leaking location.
   This runs in batches: one `exiftool` process per up to 100 files sharing a
   UTC offset, instead of one per file. A batch only counts as clean if
   `exiftool` exits 0 *and* reports every file updated; otherwise that batch
   is re-run file by file so the failing file can be identified. A photo whose
   GPS removal fails is held back in `inbox` (never uploaded) and retried on
   the next run.
6. **Move to `upload`**, then **upload to Google Photos** via `rclone` into
   the `vered_camera` album, 50 files per `rclone` run with parallel
   transfers, moving each chunk to **`done`** once rclone reports success.
7. **Send a push notification** via ntfy on completion, on "nothing to do",
   and on failure (upload errors, or photos held back because GPS removal
   failed). Every send has a 10 s timeout and up to 3 retries, and a failed
   notification never stops or fails the run.

## Folder layout

| Path | Purpose |
|---|---|
| `H:\DCIM\100MEDIA` | Camera's memory card (source, read-only in practice) |
| `D:\media\photos\vered\originals` | Permanent local archive — never modified after write |
| `D:\media\photos\vered\inbox` | Working copy, being processed |
| `D:\media\photos\vered\upload` | Ready to upload |
| `D:\media\photos\vered\done` | Successfully uploaded |
| `ntfy_topic.txt` (next to `camera.py`) | Your private ntfy topic; gitignored, never committed |

## Command-line options

Normally the script is run with no arguments (that is how Task Scheduler
starts it). The only options are for setup:

| Command | Effect |
|---|---|
| `python camera.py --generate-topic` | Generates a random ntfy topic (144 bits), saves it to `ntfy_topic.txt`, prints it with the subscribe URL, and exits without touching the camera. Refuses to replace an existing topic. |
| `python camera.py --generate-topic --force` | Same, but replaces an existing topic (you must re-subscribe to the new one in the ntfy app). |

## Dependencies

- Python 3 with `pywin32`, `requests`
- Windows PowerShell (built in; used by the camera eject to look up the
  disk's PnP device id)
- [`exiftool`](https://exiftool.org/) on `PATH`
- [`ffmpeg`](https://ffmpeg.org/) on `PATH` (for AVI→MP4 conversion)
- [`rclone`](https://rclone.org/) on `PATH`, configured with a `gphoto:`
  remote pointing at a **your-own `client_id`** Google Photos OAuth app
  (the shared/default rclone client_id is being retired during 2026, and
  Google's March 2025 API changes mean an app can only list/manage albums
  and media items it created itself — the `vered_camera` album must have
  been created by this same rclone remote/client_id)
- An [ntfy.sh](https://ntfy.sh/) topic for push notifications, stored as the
  only line of `ntfy_topic.txt` next to `camera.py` (gitignored); if the file
  is missing or empty, notifications are skipped.
  Generate a secure one with `python camera.py --generate-topic` (add
  `--force` to replace an existing topic), then subscribe to it in the ntfy
  app.

## Task Scheduler setup

Triggered on camera-arrival by a StorSvc device event (log
`Microsoft-Windows-Storsvc/Diagnostic`, event ID 1001). Three things to watch:

- **Trigger filter**: the trigger must match the camera's serial number *and*
  `ContainsRawVolumes` = `False`. Event 1001 fires twice per session: once
  when the card arrives (`FileSystem` FAT32, `ContainsRawVolumes` False) and
  again after the eject (`FileSystem` empty, `ContainsRawVolumes` True). Without
  the `ContainsRawVolumes` condition the second event re-launches the task
  after every run. The trigger's event query is:

  ```
  *[System[Provider[@Name='Microsoft-Windows-Storsvc'] and EventID=1001]]
  and *[EventData[Data[@Name='SerialNumber']='<camera serial>']]
  and *[EventData[Data[@Name='ContainsRawVolumes']='False']]
  ```

  To apply a task definition exported from Task Scheduler (use the same task
  name so it replaces the old one rather than creating a second task), from an
  elevated prompt: `schtasks /create /tn "Camera" /xml "Camera.xml" /f`. The
  exported XML itself is not stored in this repo (it contains account
  details); re-export it with `schtasks /query /tn "Camera" /xml > Camera.xml`.
- **Run level**: if set to "Run with highest privileges," the local
  success/failure sound (`winsound.PlaySound`) will reliably fail with
  `RuntimeError: Failed to play sound` — an elevated, event-triggered
  process often can't reach the interactive audio session even though a
  user is actively logged in. This is now caught and logged rather than
  crashing the script, but if you want the chime to actually play, try
  running at standard (non-elevated) privilege first, or drop the local
  sound entirely and rely on the ntfy push instead.
- Only elevate if the camera eject actually requires it for your hardware —
  test without it first.

## Known limitations / things to keep an eye on

- The USB-device camera eject hasn't been verified on real hardware yet. On
  the first run, the log should show `Camera USB\VID_...\... ejected (H:)`;
  if it shows `Camera eject failed (...); falling back to volume eject`, the
  message includes why (e.g. a PnP veto naming the process holding the
  device). Some cameras keep charging after a device eject, since Windows only
  drops the device node; and it's unknown whether removing the node itself
  produces another StorSvc event, which is why the `ContainsRawVolumes`
  filter above stays in place.
- Batched GPS removal relies on `exiftool`'s `N image files updated` summary
  line to confirm a batch; if a future `exiftool` version changes that wording,
  every batch will look unclean and fall back to per-file runs (slower, still
  safe).
- The chunked upload (50 files per `rclone` run, parallel transfers) replaced a
  one-`rclone`-process-per-photo loop that took ~26 s per photo. The speedup
  hasn't been measured against real Google Photos yet; if an upload run is
  still slow, or `rclone` rejects `--gphotos-batch-size`, see the upload notes
  in `CLAUDE.md`. A failed chunk stays in `upload` and is retried next run.
- A photo that can't have its GPS data removed is never uploaded; it waits in
  `inbox` until a later run succeeds. Check the log/ntfy alert if the same
  file keeps being held back (e.g. `exiftool` missing from `PATH`).
- If `ffmpeg` isn't installed or isn't on `PATH`, AVI files upload
  unconverted (and will show the upload date in Google Photos rather than
  the real capture date) — the script logs this clearly instead of failing.
- Google Photos' web search is not a reliable way to verify an upload
  landed — its search is content/AI-based, not a filename grep. Check the
  album directly, or use `rclone lsjson gphoto:album/vered_camera` to
  confirm an item exists server-side.
- Capture times for videos without EXIF come from the card's file times, which
  the script corrects for Windows' FAT/DST quirk assuming this PC's time zone
  matches `TZ` (`Asia/Jerusalem`). If the PC's zone ever changes, update `TZ`
  too, or those names/times will shift.
- Photos re-imported by the Oct 2026 DST incident (see `CLAUDE.md`) may still
  exist twice in `originals` and in the Google Photos album; the fix prevents
  new ones, but cleaning up the old copies is manual (rclone can't delete from
  Google Photos).
- The video conversion step transcodes only when a lossless remux fails
  (unsupported audio codec in the MP4 container); otherwise it's a fast,
  lossless container swap.

# Delivery — CAPTURE.Image

## Delivered 2026-11-12

From this repository's own commits (the commit message is the record):

- ARCHITECTURE: the Scanalyzer Web_Front sources this page linked were retired (5532d3c) — named, not linked (`7581197`)

## Build and test
None in this repo: no build file, no tests, no CI, and no source. The code is built and tested in `SCANALYZER_SUITE/SCANALYZER.Like.audio/` — see that repo's DELIVERY page; the APK.audio root's `.github/workflows/scanalyzer.yml` runs its suites. `.apk.scripts/smoke.py` (root) checks only that HEAD is on origin — see [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

## Where it lands
The folder is copied with the Softapps tree into the WEB.Frontend-Assets image and uploaded to `https://apk.audio/APK:Softapps/CAPTURE/CAPTURE.Image/`; the Launch Pad lists it from `display.json` as a tile whose `route` opens the OS Scanalyzer window.

## Not automated
Nothing to automate: there is no copy left to keep in step.

Repository: `https://github.com/LikeDotAudio/APK.softapp.CAPTURE.Image`

## Delivered from the 2026-10-30 audit
- **Launcher tile opens the feature, not a folder** — `display.json` is now a launcher pointer: `"route": "#/scanalyzer"` (the PLAN-3415.01 convention of HARDWARE.Bluetooth / VISUALIZER.5D-MultiVector), so the Launch Pad opens the OS Scanalyzer window where the image analyser runs; `kind` and the stale description were replaced with one that says it is a pointer. This tile is part of the APK:OS Launch Pad (WEB.OsApi walker, `place_app` honours `route`). Verified: `python3 -m json.tool display.json`, and the walker code path read (`walk_project` → `place_app`, server.py:3828).
- **Dead topic removed** — `APK.audio/Gui/Display/SCANALIZER_Extractor_Image` dropped from `display.json`; a monorepo grep found no subscriber or other reference. README/ARCHITECTURE updated.
- **Orphan mock-up replaced by a thin launcher** — the drop-zone mock-up (no script, its own inline palette) is gone; `index.html` is now a one-link launcher to the OS Scanalyzer window. It was not deleted outright because three OS files still open it (Launch Pad `app-database/build-app-database.js` `ImageScanner`, whose test checks every url is a file; `OS/system/project-apps.json`; the CenterLauncher app id) — repointing those is handed off to the root/OS owner. The README's old "nothing points at it" was wrong and is corrected.
- **PR-02 pointer holds a page** (SDK/contracts audit) — the page left is a launcher with no behaviour of its own, as above; full removal waits on the OS tiles being repointed (handoff filed).
- **WS-07 hard-coded accent** (SDK/contracts audit) — the page has no hex colours at all: `color-scheme: light dark` with system colours `Canvas`/`CanvasText`/`LinkText`.
- **End state decided** — kept as a launcher alias (reversible; not archived), recorded in README and ARCHITECTURE "End state"; the Scanalyzer `01_CAPTURES` symlink is named there as Scanalyzer's to drop (handoff filed to SCANALYZER.Like.audio).
- **No inbound symlink** (final round) — SCANALYZER.Like.audio removed `01_CAPTURES/CAPTURE.Image` (handoff done, SCANALYZER 1dc4f43); README/ARCHITECTURE no longer mention it and nothing outside this repo depends on its path.
- **PR-02 closed: the page is gone** (SDK/contracts audit, final round) — the OS tiles that opened `CAPTURE.Image/index.html` now use `route: '#/scanalyzer'` (root/OS: Launch Pad `ImageScanner`; `grep CAPTURE.Image/index.html` over OS, WEB.OsApi and WEB.Frontend-Assets finds nothing), so the thin launcher was deleted. The folder is `display.json` + docs, a pure launcher pointer; the smoke `web` check goes with it.

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-01, ROAD-3452, the owner's V2) — no SDK pin; every manifest says 2.0.0; GitHub release `v2.0.0`.

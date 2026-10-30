# Delivery — CAPTURE.Image

## Build and test
No build file here. The TypeScript originals build with Scanalyzer's `Web_Front` (Vite); the Rust original with `graphics_suite_rs` (`cargo build`). No tests or CI in this repo; `.apk.scripts/smoke.py` (root) checks HEAD is on origin and that `index.html` answers — see [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

## Where it lands
- **Browser half** — inside Scanalyzer's bundle: the APK.audio root's `.github/workflows/ci.yml` builds `Web_Front` on a push to the root's `main` and uploads it with `PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/deploy.py` → `https://apk.audio/APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html` (also https://scanalyzer.like.audio/). Without a running graphics suite it shows the fallback.
- **Rust half** — only where someone builds and runs `apkaudio_graphics_suite`; no workflow or image ships it.
- **This folder** — copied with the Softapps tree into WEB.Frontend-Assets and Storage-Portal (`DATABASE.server.SQL`) images; `https://apk.audio/APK:Softapps/CAPTURE/CAPTURE.Image/index.html` serves the mock-up.

## Not automated
Building the graphics suite; tests of the analyzer or classifier (keeping the copies identical is `SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over).

Repository: `https://github.com/LikeDotAudio/APK.softapp.CAPTURE.Image`

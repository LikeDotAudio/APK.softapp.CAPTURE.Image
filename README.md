# CAPTURE.Image

> 🔍 **Image Extractor & Analyzer** — the raster-image analysis, classification and EXIF pieces of Scanalyzer, kept as their own repository in the APK.audio Softapps suite.

---

## 🧩 Architectural Role
* **Family**: CAPTURE (Scanalyzer extractors)
* **Category**: Extractor — raster images (metrics, perceptual hash, schematic lines, title block, EXIF, type classification)
* **Pipeline Stage**: Scanalyzer `1 · Scan`, stage `10` (from `display.json`)

---

## ⚙️ Repository Overview
Four source files plus a static page. Each source file is a byte-identical copy of one compiled inside **Scanalyzer.Like.audio** (`APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/`); nothing builds here.

| File | Runs from | What it does |
|---|---|---|
| `image_analyzer.rs` | `graphics_suite_rs/src/image_analyzer.rs` | `ImageAnalyzer::analyze(img)` → size, aspect, mean RGB, luminance, contrast (luminance std-dev), RGB histograms, dHash, horizontal/vertical line segments (`detect_schematic_lines`), and a title-block guess in the drawing corner, read with the built-in OCR pass (`crate::ocr`, see `CAPTURE.OCR`). |
| `imageAnalyzer.ts` | `Web_Front/src/imageAnalyzer.ts` | Inspector panel: POSTs the file to the graphics suite's `/api/analyze-image` and renders the table; if the API is unreachable it shows a client-side fallback. Buttons hand the same file to the OCR, Image-to-SVG and Training tabs. |
| `imageClassifier.ts` | `Web_Front/src/imageClassifier.ts` | `classifyImage(file)` samples the image at 160×160 on a canvas and scores colour bins, grayscale share, edge density, luminance and contrast into `SCHEMATIC_DIAGRAM`, `TEXT_DOCUMENT`, `REAL_PHOTOGRAPH` or `VECTOR_ARTWORK`, confidence clamped 0.65–0.99. When it cannot get a canvas or decode the image it answers `UNMEASURED` with `confidence: null` and `metrics: null` (`unmeasured()`); `formatConfidence()` prints that as "not measured". |
| `imageExtractor.ts` | `Web_Front/src/imageExtractor.ts` | `extractImageMetadata(file)` — dimensions plus EXIF/IPTC via `exifreader`; `crunchAllEXIF(files)` batches 8 at a time into camera, date-range and geotag summaries. |
| `index.html` | — | A static mock-up (drop zone and an "Analyze Raster Features" button) with no script attached; it does nothing yet and `display.json` does not point at it. |

### Where the Rust half is reached
`apkaudio_graphics_suite` (Scanalyzer's local server, default `127.0.0.1:26303`): `POST /api/analyze-image` with the image bytes as body, or `apkaudio_graphics_suite analyze-image --image <file>`. `CAPTURE.FaceID`'s `photo_id.rs` builds on `ImageAnalyzer::analyze`. `cargo check` of `graphics_suite_rs` passes with these files.

`display.json` declares topic `APK.audio/Gui/Display/SCANALIZER_Extractor_Image` and no `app`; nothing here publishes on the bus.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: none of its own (no `app` key in `display.json`); the analyzer is the image inspector inside Scanalyzer.Like.audio.
* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.CAPTURE.Image
* **Also linked as**: `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.Image` (symlink). To change behaviour, edit the Scanalyzer copies, then run `python3 01_CAPTURES/sync_copies.py --write` there (the root `scanalyzer.yml` runs `--check`).

---

## 🧭 Philosophy
1. **Native first, browser as fallback.** The inspector asks the Rust micro-API and falls back to what the browser can compute when it is offline, so the panel always renders (`imageAnalyzer.ts`, `console.warn("Rust API offline, using fallback")`).
2. **One file, many tools.** The analyzer hands the same file on to OCR, vectoriser and training tabs instead of re-uploading (`imageAnalyzer.ts` `attachAnalyzerPipelineHandlers`).
3. **A reading is not a sentinel.** The title-block reader treats the OCR's `NO_TEXT` sentinel as "nothing read", after it was once stored as a drawing title (`image_analyzer.rs` `detect_title_block`).
4. **Sample small, decide fast.** Classification works on a 160×160 resample, EXIF in batches of 8 (`imageClassifier.ts`, `imageExtractor.ts`).
5. **Per-file failure is local.** A file whose dimensions or EXIF cannot be read is logged and the batch carries on (`imageExtractor.ts`).

Against doctrine: `index.html` is a page with no behaviour.

## 📚 Documentation
The wiki — principles, architecture, delivery — starts at [Documentation/README.md](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 2/2 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

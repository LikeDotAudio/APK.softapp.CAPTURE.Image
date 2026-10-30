# Principles — CAPTURE.Image

The four source files are byte-identical copies of Scanalyzer files (`graphics_suite_rs/src/image_analyzer.rs`, `Web_Front/src/imageAnalyzer.ts`, `imageClassifier.ts`, `imageExtractor.ts`; checked with `cmp`, 2026-10-30). Ecosystem rules live in the APK.audio root's `Documentation/🏛Philosophy/`.

| Principle | Kept by |
|---|---|
| **Native first, browser as fallback.** The inspector asks the graphics-suite API and, when it is offline, renders what the browser can compute. | `imageAnalyzer.ts:7` `analyzeImage`, `:62` (`Rust API offline, using fallback`), `:65` |
| **One file, many tools.** The analyzer hands the same file to the OCR, Image-to-SVG and Training tabs. | `imageAnalyzer.ts:87` `attachAnalyzerPipelineHandlers` |
| **A reading is not a sentinel.** The title-block reader treats OCR's `NO_TEXT` as "nothing read". | `image_analyzer.rs:164` (in `detect_title_block`, `:144`) |
| **Unmeasured is said, not guessed.** When the classifier cannot get a canvas or decode the image it answers `UNMEASURED` with `confidence: null`, printed "not measured". | `imageClassifier.ts:212` `unmeasured`, `:224` `formatConfidence` |
| **Sample small, decide fast.** Classification on a 160×160 resample; EXIF crunched in batches. | `imageClassifier.ts:35`, `imageExtractor.ts:126` `crunchAllEXIF` |
| **Per-file failure is local.** A file whose dimensions or EXIF cannot be read is logged and the batch continues. | `imageExtractor.ts` |

## Where it falls short
- `index.html` is a mock-up with no script; `display.json` has no `app` (Soft Apps Law 1) and its topic carries nothing.
- A measured classification's confidence is clamped to 0.65–0.99 — a score, not a calibrated probability.
- (Kept) `SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over.

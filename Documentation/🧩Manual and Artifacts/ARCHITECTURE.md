# Architecture — CAPTURE.Image

## Use
In Scanalyzer, select an image: the inspector panel (`imageAnalyzer.ts`) shows its analysis and offers OCR, Image-to-SVG and Training. The Rust half answers `POST /api/analyze-image` (image bytes as body) on `apkaudio_graphics_suite` (default `127.0.0.1:26303`), or `apkaudio_graphics_suite analyze-image --image <file>`.

## Files
| File | Original | Entry points |
|---|---|---|
| `image_analyzer.rs` | `graphics_suite_rs/src/image_analyzer.rs` | `ImageAnalyzer::analyze(img)` (line 68): size, aspect, mean RGB, luminance, contrast, RGB histograms, dHash, `detect_schematic_lines` (201), `detect_title_block` (144, via `crate::ocr`, see CAPTURE.OCR). |
| `imageAnalyzer.ts` | `Web_Front/src/imageAnalyzer.ts` | `analyzeImage(file, container)` — POST to `/api/analyze-image`, render, fallback. |
| `imageClassifier.ts` | `Web_Front/src/imageClassifier.ts` | `classifyImage(file)` → `SCHEMATIC_DIAGRAM` / `TEXT_DOCUMENT` / `REAL_PHOTOGRAPH` / `VECTOR_ARTWORK` / `UNMEASURED`. |
| `imageExtractor.ts` | `Web_Front/src/imageExtractor.ts` | `extractImageMetadata(file)` (dimensions, EXIF/IPTC via `exifreader`); `crunchAllEXIF(files)` → camera, date-range and geotag summaries. |
| `index.html` | — | Static mock-up (drop zone, button); no script. |
| `display.json` | — | Launch-grid manifest (Scanalyzer `1 · Scan`, stage 10); no `app`. |

## Data flow
file → inspector → `fetch('/api/analyze-image')` → `ImageAnalyzer::analyze` → JSON → table; on failure, canvas-side metrics. `CAPTURE.FaceID`'s `photo_id.rs` builds on `ImageAnalyzer::analyze`. Also reachable as the symlink `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.Image`.

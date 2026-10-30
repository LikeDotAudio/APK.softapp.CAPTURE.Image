# Architecture — CAPTURE.Image

## Use
There is nothing to build or run here. The functions this repository used to copy run inside the Scanalyzer:

| Was here | Lives at (under `PODS/POD.THIN/Softapps/`) | How it runs |
|---|---|---|
| `image_analyzer.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/image_analyzer.rs`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/image_analyzer.rs) | compiled into `apkaudio_graphics_suite` (`cargo build` / `cargo test` in `graphics_suite_rs`; server default `127.0.0.1:26303`) |
| `imageAnalyzer.ts` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/imageAnalyzer.ts`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/imageAnalyzer.ts) | bundled into the Scanalyzer web app (`npm run build` in `Web_Front`) |
| `imageClassifier.ts` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/imageClassifier.ts`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/imageClassifier.ts) | bundled into the Scanalyzer web app (`npm run build` in `Web_Front`) |
| `imageExtractor.ts` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/imageExtractor.ts`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/imageExtractor.ts) | bundled into the Scanalyzer web app (`npm run build` in `Web_Front`) |

## Files
| File | What it is |
|---|---|
| `display.json` | Launch-grid manifest (Scanalyzer `1 · Scan`, stage 10); no `app`. Topic `APK.audio/Gui/Display/SCANALIZER_Extractor_Image`, on which nothing publishes. |
| `index.html` | A static mock-up of its own (not a copy): a drop zone and an "Analyze Raster Features" button with no script attached. Nothing points at it. |
| `README.md` | The pointer. |

Also reachable as the symlink `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.Image`.

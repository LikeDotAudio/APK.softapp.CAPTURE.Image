# Contracts — CAPTURE.Image

← [Wiki home](../README.md)

The first table is kept by this repository. The other tables are kept by `SCANALYZER_SUITE/SCANALYZER.Like.audio` at the paths given. Paths under `lib/` and `SRC/` are relative to its `graphics_suite_rs/`.

## Launcher manifest
| Key | Value | Kept by |
|---|---|---|
| `id` | `SCANALIZER_Extractor_Image` (the spelling is in the file) | `display.json` |
| `group` / `subGroup` / `stage` | `Ingest & Capture` / `Scanners & Classifiers` / `10` | `display.json` |
| `route` | `#/scanalyzer` | `display.json` |
| `class` / `autostart` | `execution` / `false` | `display.json` |
| Absent on purpose | `topic`, `entry`, `app` | `display.json` |

## Command line
| Subcommand | Arguments | Kept by |
|---|---|---|
| `analyze-image` | `apkaudio_graphics_suite analyze-image --image <file>` | `lib/main.rs:85` |

## HTTP (server default `127.0.0.1:26303`, `lib/main.rs:50-53`)
| Route | Body | Reply | Kept by |
|---|---|---|---|
| `POST /api/analyze-image` | image bytes | `ImageAnalysisReport` JSON | `lib/server.rs:138` |

The server sends `Access-Control-Allow-Origin: *` (`lib/server.rs:65-69`) and checks no identity.

## Types and settings
| Item | Fields or value | Kept by |
|---|---|---|
| `ImageAnalysisReport` | `width`, `height`, `aspect_ratio`, `total_pixels`, `mean_red`, `mean_green`, `mean_blue`, `luminance`, `contrast`, `dhash_hex`, `histogram_summary`, `lines_detected`, `title_block` | `lib/image_analyzer.rs:49` |
| `ColorHistogram` | 16 bins each for red, green and blue | `lib/image_analyzer.rs:5` |
| `LineSegment` | ends, `length`, `orientation` | `lib/image_analyzer.rs:12` |
| `TitleBlockLocation` | `found`, box, `title_text_extracted`, `drawing_number`, `company_brand` | `lib/image_analyzer.rs:33` |

## Server options and limits

| Item | Value | Kept by |
|---|---|---|
| `serve` options | `--static-dir`, `--scan-root` (required), `--inventory` (optional), `-h` host, `-p` port | `lib/main.rs:47-64` |
| Request body | read with no size limit; an image is decoded with no size limit | `lib/server.rs:80-82` |
| Exported functions | see the types below (`lib/image_analyzer.rs`) | |

## Audit coverage

Read in full: `README.md` and `display.json` of this repository; `lib/main.rs` and `lib/server.rs` of `graphics_suite_rs`. Read in part (the cited items only): `lib/image_analyzer.rs`. Not read: the licence and the other files of the Scanalyzer. Nothing was built or run.

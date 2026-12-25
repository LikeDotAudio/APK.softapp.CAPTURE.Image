# Architecture — CAPTURE.Image

← [Wiki home](../README.md)

```
Launch Pad tile (display.json, route #/scanalyzer)
        |
        v
OS Scanalyzer window  (web app: no control for this tool today)

graphics_suite_rs (the tool code) ---> CLI · HTTP micro-API
```

## Files here
| File | What it is |
|---|---|
| `display.json` | Launcher pointer. |
| `README.md` | Where the code went. |

## Where the code is (under `PODS/POD.THIN/Softapps/`)
| Was here | Lives at |
|---|---|
| `image_analyzer.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/image_analyzer.rs`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/lib/image_analyzer.rs) |

Retired with no successor file: `imageAnalyzer.ts`, `imageClassifier.ts`, `imageExtractor.ts`. SCANALYZER commit `5532d3c` deleted the old web code on 2026-11-01.

## End state (decided 2026-10-30)
This repository stays as a launcher alias. It is not archived.

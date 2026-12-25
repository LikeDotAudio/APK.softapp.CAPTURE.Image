# Manual — CAPTURE.Image

← [Wiki home](../README.md)

## Purpose
This repository is a launcher for the Image Analyzer tool. The tool code is in SCANALYZER.Like.audio. The tool can measure one raster image: size, colour, contrast, a difference hash, straight lines and a possible title block.

## Before you start
1. Get the APK.audio monorepo with its submodules.
2. To use the command line or the server, build `graphics_suite_rs` with `cargo build`. Install Tesseract.

## What the launcher tile does
1. Open the Launch Pad.
2. Select **Image Extractor & Analyzer (opens Scanalyzer)**.
3. The OS opens the Scanalyzer window.

CAUTION: The Scanalyzer web app has no control that runs this tool. Use one of the methods below.

![Scanalyzer window that the tile opens](../%F0%9F%93%B8Shots/scanalyzer.png)

*The Scanalyzer start page, from the built web app.*

## Use the command line
1. Open a terminal in `SCANALYZER.Like.audio/graphics_suite_rs`.
2. Run this command.

```bash
apkaudio_graphics_suite analyze-image --image <file>
```

3. Read the result in the terminal.

## Use the local server
1. Start the server with `serve`, a built web folder and a folder to scan.

```bash
apkaudio_graphics_suite serve --static-dir <web folder> --scan-root <folder>
```

2. The server listens on `127.0.0.1:26303`.
3. Send the request from the table in Contracts.

WARNING: The server has no password and allows requests from any web origin. Keep the default host `127.0.0.1`.

## The result
NOTE: Without Tesseract the title block text is empty. The tool does not invent a title.

| Field | Meaning |
|---|---|
| `luminance` | 0.299 R + 0.587 G + 0.114 B of the mean colour. |
| `contrast` | The standard deviation of the pixel luminance. |
| `title_block` | A region that was located. It does not prove that the region is a title block. The text comes from OCR, and needs Tesseract. |

![Lines that expose analyze-image](../%F0%9F%93%B8Shots/Image.png)

*Output of a `grep` for the image analysis entry points.*

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| `Invalid image payload` (HTTP 400) | The body is not an image that the decoder knows. | Send PNG or JPEG bytes. |
| `title_text_extracted` is `null` | Tesseract read nothing, or Tesseract is not installed. | Install Tesseract, or read the region by eye. |

## Limits
- The analyser visits every pixel. A very large image takes a long time.
- There is no control for this tool in the current Scanalyzer web app.
- This repository has no program of its own.

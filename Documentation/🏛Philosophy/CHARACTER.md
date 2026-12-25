# Character — CAPTURE.Image

← [Wiki home](../README.md)

This repository is small. It is a signpost for the Image Analyzer tool. Its character is mostly the character of the code that it points to.

## It refuses to keep a second copy
The README records the scar: copies kept by a sync script drifted twice (`ocr.ts`, `svgConverter.ts`). The copies were removed, and the tile stayed.

## The voice of the code
These lines are from the files that this repository points to.

> A title block region was LOCATED. Not that one was recognised in it.
> — `lib/image_analyzer.rs:34`

> detect_title_block() compared against the empty string instead and stored this sentence as a drawing's title.
> — `lib/ocr.rs:54-55`

## An odd choice
The title block search looks at a fixed corner of the sheet. The reason is in the code comment at `lib/image_analyzer.rs:24`: drafting standards put the title block there.

## A scar that is still open
The `display.json` description says: "raster image analyser, classifier and metadata extractor that run in its file inspector". The current web app does not run that tool from a control. SCANALYZER commit `5532d3c` (2026-11-01) deleted the old web code.

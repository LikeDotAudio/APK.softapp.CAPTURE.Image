# 🛣 Improvements — CAPTURE.Image (from the 2026-10-30 architecture audit)

What this repo should change to meet the standard, most valuable first. Source: [🔍Audits/ARCHITECTURE-AUDIT.md](../%F0%9F%94%8DAudits/ARCHITECTURE-AUDIT.md).
← [Roadmap](INDEX.md)

Two items left, both other repos' changes.

| # | Improvement | Category | Effort (S/M/L) | Evidence |
|---|---|---|---|---|
| 1 | Scanalyzer's symlink `01_CAPTURES/CAPTURE.Image` into this folder — **Waiting on SCANALYZER.Like.audio (handoff filed)**. This repo's side is done: the README/ARCHITECTURE name the link as Scanalyzer's to drop and nothing here depends on it. | Coupling & Cohesion | S | README "Also linked as" |
| 2 | Delete the thin-launcher `index.html` once the OS tiles open `#/scanalyzer` — **Waiting on root/OS (handoff filed)** (SDK/contracts PR-02). | Change management | S | `OS/Launch Pad/app-database/build-app-database.js` `ImageScanner` |

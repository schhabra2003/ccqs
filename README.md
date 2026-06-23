# CCQS Terminal

Static web front-end for the **Composite Chart Quality Score** — an institutional
stock-scoring terminal (858 names, 0–100 score graded S/A/B/C/D/F).

Hosted on **GitHub Pages** from this repo. Live at:

```
https://schhabra2003.github.io/ccqs/
```

## How it works

This repo holds only the **front-end** (`web/index.html` + `styles.css` + `app.js`)
and the **exporter** (`web/export_data.py`). It has no data of its own.

The data is produced by the public pipeline repo
[`adfundmgmt/Composite-Chart-Quality-Score`](https://github.com/adfundmgmt/Composite-Chart-Quality-Score),
which recomputes CCQS every weekday after the close and commits a slim cache.
The deploy workflow ([`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)):

1. Clones that public repo (no token needed — it's public, and it's only read).
2. Runs `web/export_data.py` against its committed cache → builds
   `web/data/{core,detail}.json` and `web/data/history/<TICKER>.json`.
3. Publishes the static `web/` directory to GitHub Pages.

It runs daily (after the upstream pipeline commits), on every push to `main`, and
on demand via **Actions → Build & Deploy CCQS Terminal → Run workflow**.

`web/data/` (~18 MB/day) is generated in CI and is **not committed**.

## One-time setup

Enable Pages once: **Settings → Pages → Source: GitHub Actions**. (The workflow
also attempts to enable it automatically on the first run.)

## Local development

```sh
# Generate the data once (needs the adfm repo checked out alongside, or adjust
# PYTHONPATH to point at it), then serve:
python -m http.server 8780 --directory web
# open http://localhost:8780
```

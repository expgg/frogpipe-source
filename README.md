<div align="center">

![FrogPipe — Autonomous SEO Spider & Intelligence Pipeline](assets/frogpipe_banner_v2.png)

# FrogPipe

### Autonomous Screaming Frog SEO pipeline — headless crawl in, executive report out.

**One command turns a raw [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) crawl into 11 zero-loss datasets, a styled master Excel workbook, and a live, shareable Google Sheet — with an executive summary, competitor matrix, and batch lead-gen mode built in.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Screaming Frog](https://img.shields.io/badge/Screaming_Frog-Headless_CLI-8DC63F?style=for-the-badge)](https://www.screamingfrog.co.uk/seo-spider/)
[![Google Sheets](https://img.shields.io/badge/Google_Sheets-Live_Sync-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)](templates/code.gs)
[![Excel](https://img.shields.io/badge/Excel-Master_Workbook-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](#what-you-get)
[![Version](https://img.shields.io/badge/Version-v2.5.0-00C853?style=for-the-badge)](#changelog)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/expgg/frogpipe-source?style=for-the-badge&logo=github&color=00C853)](https://github.com/expgg/frogpipe-source/stargazers)

[Highlights](#highlights) · [What you get](#what-you-get) · [Quick start](#quick-start) · [Usage](#usage) · [CLI reference](#cli-reference) · [How it works](#how-it-works) · [Datasets](#the-datasets) · [Configuration](#configuration) · [Troubleshooting](#troubleshooting) · [License](#license)

</div>

---

## Highlights

| | |
|---|---|
| **Headless by default** | Drives the Screaming Frog CLI directly — no clicking through the desktop UI, with live crawl telemetry (URLs, queue, speed, memory, disk) in a Rich terminal dashboard. |
| **Zero-loss datasets** | Every crawl is normalized into 11 standard SEO artifacts with 100% column fidelity — no columns pruned, no rows dropped. |
| **Executive-ready reports** | An Executive Summary cover tab (0–100 health score, grade, triage counts) plus a competitor benchmark matrix, not just raw CSV dumps. |
| **Live Google Sheets** | Streams every tab to a formatted, color-coded Google Sheet through a Google Apps Script webhook and returns a shareable link. |
| **Offline master Excel** | The same report as a styled `.xlsx` workbook for clients who want a file, not a link. |
| **Batch / lead-gen mode** | Audit a whole list of prospect sites sequentially from one text file and get a consolidated results table. |
| **Re-sync without re-crawling** | `--sync-folder` rebuilds Excel + Sheets deliverables from an existing audit folder. |
| **Crash-proofing** | Pre-flight disk-space guard, orphaned crawl-cache sweep, trace-log error extraction in plain English, and sanitized Excel output. |

## What you get

Every audit produces, inside `audited_sites/SEO_<domain>/`:

- **11 CSV datasets** — Issues, H1, H2, Meta Description, Meta Tags, Content, Page Titles, URLs, Images, Search Console Status, Canonicals
- **`SEO_Audit_Report_<domain>.xlsx`** — multi-tab master workbook (Executive Summary + Competitors Analysis + all 11 datasets), styled with the Color Circle design system
- **A live Google Sheet** — the same tabs, streamed and formatted, with a public view link for clients
- **`audit_manifest.json`** — audit metadata and metrics for the run

## Quick start

### Prerequisites

- **Python 3.10+** — [python.org](https://www.python.org/downloads/)
- **[Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/)** installed (free tier crawls up to 500 URLs; licensed is unlimited)
- **~10 GB free disk** — Screaming Frog aborts crawls below 5 GB free; FrogPipe checks before it starts
- A **Google account** if you want live Sheets sync (optional — offline Excel works without it)
- Windows 10/11, macOS, or Linux (hardened for Windows terminals)

### 1. Clone and install

```bash
git clone https://github.com/expgg/frogpipe-source.git
cd frogpipe-source
pip install -r requirements.txt
```

Dependencies: [Rich](https://github.com/Textualize/rich) (terminal UI), [pandas](https://pandas.pydata.org/) + [openpyxl](https://openpyxl.readthedocs.io/) (Excel engine), [Requests](https://requests.readthedocs.io/) (webhook streaming). A virtual environment (`python -m venv venv`) is recommended.

### 2. Link the Screaming Frog CLI

FrogPipe auto-detects standard install paths, e.g. `C:\Program Files\Screaming Frog SEO Spider\ScreamingFrogSEOSpiderCli.exe`. If yours lives elsewhere, FrogPipe prompts on first run and saves the path to `config.json`, or set it manually — see [Configuration](#configuration).

### 3. (Optional) Deploy the Google Sheets engine

1. Open [Google Apps Script](https://script.google.com/home) → **New Project**, name it `FrogPipe Sheets Engine`.
2. Replace the default `Code.gs` with the contents of [`templates/code.gs`](templates/code.gs).
3. **Deploy → New deployment → Web app**, with **Execute as: Me** and **Who has access: Anyone**.
4. Copy the Web App URL (ends in `/exec`) into `config.json` as `sheet_webhook_url`.

Skip this step and run with `--no-sheet` for offline-only reports.

### 4. Run your first audit

```bash
python frogpipe.py --url https://example.com
```

Or just `python frogpipe.py` for interactive mode.

## Usage

```bash
# Single audit with live Google Sheets sync
python frogpipe.py --url https://example.com

# Competitor benchmark (client vs. rivals, Moz DA/PA/Spam Score matrix)
python frogpipe.py --url https://example.com -c rival1.com,rival2.com

# Batch / lead-gen mode — one target per line, # comments allowed
python frogpipe.py --file leads.txt

# Offline only — CSVs + Excel, no Google Sheets
python frogpipe.py --url https://example.com --no-sheet

# Rebuild deliverables from an existing audit folder, no re-crawl
python frogpipe.py --sync-folder audited_sites/SEO_example_com

# Custom output folder, crawl limit, spider profile, verbose logs
python frogpipe.py --url https://example.com --output ./client_reports/example --limit 500
python frogpipe.py --url https://example.com --config-file configs/ecommerce.seospiderconfig --verbose
```

A ready-to-edit batch list is in [`leads.example.txt`](leads.example.txt), and spider profile setup is documented in [`configs/README.md`](configs/README.md).

## CLI reference

```text
usage: frogpipe.py [-h] [-u URL] [-o OUTPUT] [-w WEBHOOK] [--no-sheet]
                   [-c COMPETITORS] [--config-file CONFIG_FILE]
                   [--max-sheet-rows MAX_SHEET_ROWS]
                   [--max-excel-rows MAX_EXCEL_ROWS] [-v] [--keep-temp]
                   [-f FILE] [-l LIMIT] [--sync-folder SYNC_FOLDER]
```

| Flag | Description |
|---|---|
| `-u, --url` | Target website URL or domain to audit |
| `-o, --output` | Custom output folder (default: `audited_sites/SEO_<domain>`) |
| `-w, --webhook` | Google Apps Script webhook URL for live Sheets publishing |
| `--no-sheet` | Skip Sheets sync; package CSVs + offline Excel only |
| `-c, --competitors` | Comma-separated competitor domains for the benchmark matrix |
| `--config-file` | Custom `.seospiderconfig` spider profile |
| `--max-sheet-rows` | Max rows streamed per Sheets tab (default `1500`; full data stays in Excel) |
| `--max-excel-rows` | Max rows formatted per Excel tab (default `15000`; `0` = unlimited) |
| `-v, --verbose` | Show raw Screaming Frog CLI output |
| `--keep-temp` | Keep the raw crawl dump instead of cleaning up |
| `-f, --file` | Batch mode: text file of target URLs, one per line |
| `-l, --limit` | Maximum URLs to crawl (needs a spider config profile in CLI mode) |
| `--sync-folder` | Rebuild Excel + Sheets from an existing audit folder without crawling |

## How it works

```text
[TARGET DOMAIN]
      │
      ▼
Phase 1 · Headless Spider Engine
      Screaming Frog CLI with live telemetry, pre-flight disk guard,
      orphaned-cache sweep, and plain-English fatal-error extraction
      │
      ▼
Phase 2 · Dataset Normalizer & Vault
      Raw exports normalized into 11 zero-loss artifacts,
      packaged in audited_sites/SEO_<domain>/ with an audit manifest
      │
      ▼
Phase 3 · Offline Master Excel
      Executive Summary + Competitors Matrix + 11 tabs,
      Color Circle styling, triage badges, sanitized cell values
      │
      ▼
Phase 4 · Google Sheets Live Sync
      Tabs streamed via Apps Script webhook with sticky headers,
      chromatic column identities, and a shareable public link
```

## The datasets

| Tab | Source export | What it tells you |
|---|---|---|
| **Executive Summary** | Synthesized | Health score (0–100, grade A+/A/B/C), clean-page ratio, broken links, metadata health, severity triage |
| **Competitors Analysis** | [Moz API](https://moz.com/products/api) + recon | DA, PA, Spam Score, keywords, backlinks — client vs. up to 5 rivals |
| **Issues** | `issues_overview_report.csv` | Every error, warning, and opportunity with severity |
| **H1 / H2** | `h1_all.csv`, `h2_all.csv` | Heading structure, multiples, missing tags, lengths |
| **Meta Description** | `meta_description_all.csv` | Descriptions, lengths, pixel widths, SERP previews |
| **Meta Tags** | `directives_all.csv` | Robots directives, noindex/nofollow, canonicals |
| **Content** | `content_all.csv` | Word counts, text-to-HTML ratio, thin-content flags |
| **Page Titles** | `page_titles_all.csv` | Titles with 30–60 character optimization flags |
| **URLs** | `internal_all.csv` | Full internal URL index, status codes, response times |
| **Images** | `images_all.csv` | Missing alt text, dimensions, payload sizes |
| **Search Console Status** | `search_console_all.csv` | Response codes, crawl errors, redirects, indexability |
| **Canonicals** | `canonicals_all.csv` | Self-canonical checks and mismatch issues |

### Design system

Reports use the **Color Circle Theory** palette: each column family gets a chromatic identity (URLs = sapphire, status = emerald, headings = teal, meta = violet, directives = indigo, metrics = bronze, issues = crimson, media = plum), with 2D triage badges — green/amber/red for status codes, title lengths, word counts, and issue priority — so a client can read the report at a glance. The competitor matrix highlights your domain in mint against rivals in crimson.

## Configuration

Copy [`config.example.json`](config.example.json) to `config.json` (git-ignored, never commit it):

```json
{
  "screaming_frog_cli": "C:\\Program Files\\Screaming Frog SEO Spider\\ScreamingFrogSEOSpiderCli.exe",
  "sheet_webhook_url": "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec",
  "auth_token": "",
  "spider_config_file": "",
  "moz_access_id": "",
  "moz_secret_key": "",
  "default_example_url": "https://r1fat.pages.dev"
}
```

| Key | Purpose |
|---|---|
| `screaming_frog_cli` | Path to `ScreamingFrogSEOSpiderCli.exe` (auto-detected if blank) |
| `sheet_webhook_url` | Your Apps Script `/exec` URL for live Sheets sync |
| `auth_token` | Optional shared secret checked by the Sheets engine |
| `spider_config_file` | Default `.seospiderconfig` profile |
| `moz_access_id` / `moz_secret_key` | [Moz API](https://moz.com/products/api) credentials for competitor DA/PA metrics |

Spider profiles dropped into [`configs/`](configs/README.md) (`ecommerce.seospiderconfig`, `default.seospiderconfig`) are auto-detected.

## Project structure

```text
frogpipe-source/
├── frogpipe.py              # CLI entry point — single, batch & sync modes
├── modules/
│   ├── config.py            # Config persistence, path & URL resolution
│   ├── crawler.py           # Headless CLI driver, telemetry, disk guard
│   ├── organizer.py         # Dataset normalizer & vault packaging
│   ├── google_sync.py       # Excel builder & Sheets webhook streamer
│   └── ui.py                # Rich terminal dashboard
├── templates/
│   └── code.gs              # Google Apps Script Sheets engine
├── configs/                 # .seospiderconfig profiles (see configs/README.md)
├── assets/                  # Banner & brand assets
├── config.example.json      # Copy to config.json and fill in
├── leads.example.txt        # Batch-mode target list template
└── requirements.txt
```

## Troubleshooting

- **Crawl aborts immediately** — check free disk space. Screaming Frog stops below 5 GB free; FrogPipe warns under 6 GB and sweeps orphaned crawl caches, but a full drive still needs manual cleanup.
- **CLI not found** — set `screaming_frog_cli` in `config.json` to the full path of `ScreamingFrogSEOSpiderCli.exe`.
- **Sheets sync fails** — confirm the Apps Script deployment is **Execute as: Me**, **Access: Anyone**, and that `sheet_webhook_url` ends in `/exec`. Re-deploying creates a new URL; update `config.json` to match.
- **Crawl capped at 500 URLs** — that's the Screaming Frog free tier; a licence removes the cap.
- **Something else broke** — FrogPipe extracts the exact fatal error from Screaming Frog's trace log into the console. Run with `--verbose` for raw CLI output, and open an issue with that message.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

**Proprietary — all rights reserved.** This is source-available for authorized demonstration and review only; it is not open source. No copying, redistribution, modification, or commercial use without explicit written permission from the author. See [LICENSE](LICENSE).

## Author

Built by **Al Hossain Rifat** — [r1fat.pages.dev](https://r1fat.pages.dev) · [@expgg](https://github.com/expgg)

For licensing, custom SEO tooling, or audit work, reach out through the portfolio above.

<div align="center">

*FrogPipe Production Engine v2.5.0 — crawl hard, report clean.*

</div>

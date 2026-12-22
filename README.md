# IOCLens

Client-side IOC extraction, validation, and normalisation. Paste any messy source — advisory text, a phishing header, sandbox output, a PDF copy-paste — and get clean, deduplicated, validated indicators out in the exact formats your tooling ingests.

**Live:** https://shenanigo.github.io/ioclens/

## Why

Moving indicators from an advisory into Defender and Sentinel was a manual, error-prone, twenty-minute job. IOCLens does it in one paste. It runs entirely in the browser — nothing is uploaded, no request ever leaves the page — so it can be used on restricted-classification material. Because this repo *is* the deployed artifact, you can read `index.html` and confirm that claim yourself: there is no `fetch` in it.

## What it does

- **Extracts** IPv4, IPv6, domains, URLs, emails, MD5/SHA1/SHA256, and CVE IDs
- **Refangs on input** (`hxxp`, `[.]`, `(.)`, `[at]`, `\.`) — sources are inconsistent, so all common forms are handled — and **defangs on output** via a toggle
- **Validates rather than regex-matches**: octet bounds on IPs, hash-boundary checks against GUIDs and hex runs, and an embedded IANA TLD list that rejects the noise regex alone produces (`schtasks.exe`, `Microsoft.Windows.Something`, `file.txt`)
- **Suppresses noise** you can toggle: RFC1918/reserved IPs, documentation ranges, empty-file hashes, known-good domains, plus an editable org allowlist. Suppressed items aren't deleted — they collapse into a `Suppressed (n)` panel so you can see what was dropped and why
- **Hand-prune before export**: results render as a grouped, checkbox-selectable table with live counts, because a real advisory mixes attacker C2 with the victim's IP and the vendor's own domain

## Exports

| Target | Notes |
|---|---|
| Defender for Endpoint CSV | Bulk indicator import with per-run metadata (title, action, severity, expiry, alert). Warns on MD5, escapes commas, maps `IndicatorType` per row |
| KQL block | `dynamic()` literals plus a ready-to-run hunting query skeleton |
| Copy for Word | Rich `text/html` clipboard — paste straight into a report, formatting intact |
| Markdown table | Grouped by type, for reports and issue trackers |
| Plain list | Newline-separated, defang-aware, for pasting anywhere |

## Roadmap

- STIX 2.1 bundle export (MISP / OpenCTI ingestion)
- Sentinel watchlist CSV
- KQL output modes (`externaldata()` stub, hunting-query skeleton)

## Tech

A single self-contained `index.html`. No build step, no framework, no dependencies, no backend. Hosted on GitHub Pages (deploy from `main` / root), which auto-redeploys on every push.

## Part of the Lens toolset

A set of client-side security tools — [ThreatLens](https://threatlens-pied.vercel.app/) (CTI feed aggregator), IOCLens, [SyntaxLens](https://shenanigo.github.io/syntaxlens/) (code → Word), and [LogLens](https://shenanigo.github.io/loglens/) (log triage). More at [shenanigo.github.io](https://shenanigo.github.io/).

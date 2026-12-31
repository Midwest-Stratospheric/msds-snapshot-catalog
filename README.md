# Aerostratospheric Snapshot Catalog

**Permanent, append-only catalog of open-tier scientific snapshots** from:

| Source repo | What is archived |
|-------------|------------------|
| [Unified-Open-Global-Weather](https://github.com/Midwest-Stratospheric/Unified-Open-Global-Weather) | Research summary, science package, scorecard, coverage, FAIR card, anomaly report, reports, charts |
| [aerostratospheric-defense-gir](https://github.com/Midwest-Stratospheric/aerostratospheric-defense-gir) | Manifest, exec summary, scientific scorecard, change detection, coverage, FAIR card |

## Operation Canis Major

<img src="https://www.aerostratospheric.com/images/operation-canis-major-patch.png" alt="Operation Canis Major patch" width="120" align="right">

This project is part of [Operation Canis Major](https://www.aerostratospheric.com/operation-canis-major.html), often called Project Canis: Aerostratospheric's mission objective to provide open stratospheric and atmospheric research and data, unrestricted, to the public. Learn more: https://www.aerostratospheric.com/operation-canis-major.html

## Design

- Operational repos keep overwriting `data/latest/` for convenience.
- **This catalog never erases history.** Each UTC day gets its own folder:
  - `catalog/uogw/YYYY-MM-DD/`
  - `catalog/gir/YYYY-MM-DD/`
- Index: `index/latest.json` and `index/YYYY.json`
- Daily Action **pulls** from the public source repos and **only adds** dated trees.

## Layout

```
catalog/
  uogw/YYYY-MM-DD/
  gir/YYYY-MM-DD/
index/
  latest.json
  2026.json
```

## Automation

- Workflow: [Ingest Snapshots](https://github.com/Midwest-Stratospheric/msds-snapshot-catalog/actions/workflows/ingest-snapshots.yml)
- Schedule: **10:00 UTC** daily
- Manual dispatch supported

## Policy

- Open-tier / public data only
- Research screening — not an official product
- **No automatic deletion** of prior dated folders
- Upstream licenses stay with source agencies and original repos

## Collaboration

Researchers who need a stable, dated history of UOGW packages for reproducible work are welcome to cite this catalog and to reach out about data collaboration: email space@aerostratospheric.com or book a 15 minute intro at https://calendly.com/aerostratospheric/15min. The live view of the same commons is xDataHub, our public open atmospheric data dashboard: https://www.aerostratospheric.com/msds-data-hub.html

## Curator

Aerostratospheric / Aerostratospheric  
https://www.aerostratospheric.com/

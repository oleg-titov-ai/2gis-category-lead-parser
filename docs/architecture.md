# Architecture

```text
CLI input: city + category + limit
        ↓
2GIS collector / demo collector
        ↓
Normalize records and deduplicate live results by source company ID
        ↓
Prepare enrichment hints / optional website lookup
        ↓
If --save-db: create job, upsert companies, save enrichment sources, finish job
        ↓
If CSV export enabled: export results
        ↓
Final terminal report
```

---

## Components

### CLI

Accepts:

- city;
- category;
- limit;
- demo mode / live mode.

### Category Selector

Stores allowed categories in `src/categories.py`.

### 2GIS Collector

The [collector](../src/parser_2gis.py) includes synthetic demo fixtures and an official 2GIS Catalog API path using a locally supplied key. Use `--demo` for the synthetic collector; set `ENRICHMENT_ENABLED=false` and omit `--save-db` for a network-free collection walkthrough. Set `EXPORT_CSV=false` when no output file is needed. The current CLI chooses the synthetic collector when `--demo` is set or the configured key is the demo placeholder; `APP_ENV=demo` alone does not force that path. An explicit `--demo` is preferable for portfolio checks. The live collector resolves cities against the `CITY_CENTERS` mapping (trimming whitespace and normalizing case) and rejects an unknown city before requesting catalog results. Synthetic collection does not exercise that location lookup, so a valid demo result does not establish support for that city in live mode.

### Database

PostgreSQL stores:

- parser jobs;
- companies;
- contacts;
- enrichment sources.

Database writes are optional (`--save-db`). The current company upsert uses `(source, source_company_id)`; manually verified contact records are added separately via `--add-contact`. The CLI creates and finishes the database job in separate committed operations, with company and enrichment writes between them. An interrupted write phase can leave a `running` job with partial data; `finished` is set before CSV export, so it is not evidence that the file was exported successfully.

### Enrichment

Open-source enrichment should only use public company websites and public pages.

Do not collect private personal data.

### Report

The report shows:

- requested limit;
- found companies;
- new companies;
- duplicates;
- companies with phone;
- companies with website;
- companies with email;
- enriched companies;
- CSV path.

The main terminal summary describes this run's collected records. With `--save-db`, the separate `Database save` section reports new and existing database records; the main summary's `New` and `Duplicates` fields are not database reconciliation counts.

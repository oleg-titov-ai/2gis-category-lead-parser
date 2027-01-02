# Demo Scenario

This scenario shows the project as a portfolio-ready lead research pipeline.

## Goal

Collect a small batch of companies from a selected 2GIS category, save them to PostgreSQL, prepare enrichment links, and export a CSV report.

Example category:

```text
Металлообработка
```

Example city:

```text
Москва
```

## 1. Start the Project

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
test -e .env || cp .env.example .env
```

Fill `.env` locally. Keep any existing local configuration intact; never commit real secrets.

## 2. Prepare PostgreSQL

```bash
createdb lead_parser_demo_db
psql -d lead_parser_demo_db -v ON_ERROR_STOP=1 -f sql/001_schema.sql
```

## 3. Run Synthetic Demo Parser

Confirm the effective `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, and `POSTGRES_DB` point to the same isolated demo instance used by `psql`. The parser constructs its connection URL from those settings. Run with a fresh export path to avoid replacing an existing CSV:

```bash
demo_dir=$(mktemp -d) &&
ENRICHMENT_ENABLED=false EXPORT_CSV=true EXPORT_PATH="$demo_dir/leads.csv" python src/main.py \
  --city "Москва" \
  --category "Металлообработка" \
  --limit 3 \
  --demo \
  --save-db
```

The checked-in demo collector returns up to three synthetic companies. Database insert and duplicate counts depend on prior runs. The collector uses the same three `DEMO_COMPANY_*` identifiers across cities and categories, so changing a demo search can update the existing company rows rather than create a separate fixture set. To compare independent scenarios, use separate isolated demo databases; for a repeatability check, keep city, category and limit unchanged and distinguish new from duplicate counts. Disabling enrichment prevents website requests but still prepares search hints, which are saved when `--save-db` is used. A live collection is a separate workflow and is not required for this portfolio scenario. For a terminal-only smoke check, run `ENRICHMENT_ENABLED=false EXPORT_CSV=false make demo` from the repository root. The Makefile passes `--demo` but does not override those settings itself, and does not pass `--save-db`; explicitly disabling enrichment and CSV export avoids website requests and replacing the default export.

The terminal report's `New` and `Duplicates` values describe the in-memory collector output (`len(companies)` and zero); they are not database novelty counts. For a database-backed run, use the separate `DB new` and `DB duplicates` lines to compare inserts with existing records. Phone, website and email counts can overlap, so do not sum them as a count of unique companies.

For the CSV generated in section 3, verify the header and one data row per collected synthetic company (three with the shown limit). With enrichment disabled the exporter leaves `email` empty; prepared search hints are separate from the CSV contact fields. The file is rewritten on each export, so inspect the fresh temporary file rather than an older export in `exports/`. The [current exporter](../src/exporter.py) associates enrichment by company name, with the last result for a repeated name taking precedence; distinct source IDs are not part of this join. Before exporting enriched results, add a synthetic same-name/different-ID test and require contact attribution by stable company identity in a future implementation.

## 4. Show Enrichment Queue

```bash
python src/main.py --show-enrichment-queue --limit 5
```

Illustrative output for a synthetic record (the database-assigned ID varies; the 2GIS link is blank for demo-source records):

```text
company_id: 33
company_name: Demo Metal Works
google: https://www.google.com/search?q=...
yandex: https://yandex.ru/search/?text=...
2gis:
```

## 5. Add Verified Contact

Optional synthetic demonstration only: use a company ID that belongs to a demo record in the isolated database, replacing the example ID below. Skip this step if no such record exists. The `--add-contact` command records `is_verified=true` as an operator assertion; it does not independently validate the supplied contact or source URL. Use a synthetic value in this walkthrough and distinguish the stored flag from actual contact verification.

```bash
python src/main.py \
  --add-contact \
  --company-id 33 \
  --type phone \
  --value "+7XXXXXXXXXX" \
  --source-url "https://source-url.example"
```

## 6. Check Database

```bash
psql -d lead_parser_demo_db \
  -c "SELECT 'companies' AS table_name, COUNT(*) FROM companies
      UNION ALL
      SELECT 'parser_jobs', COUNT(*) FROM parser_jobs
      UNION ALL
      SELECT 'enrichment_sources', COUNT(*) FROM enrichment_sources
      UNION ALL
      SELECT 'company_contacts', COUNT(*) FROM company_contacts
      UNION ALL
      SELECT 'job_companies', COUNT(*) FROM job_companies;"
```

## 7. Screenshots to Capture

Recommended screenshots:

1. terminal synthetic parser run using the command in section 3;
2. enrichment queue containing synthetic search hints only;
3. isolated demo PostgreSQL tables in a database client;
4. README page on GitHub;
5. CSV export folder containing synthetic exports only.

For this public walkthrough, confirm `POSTGRES_DB` targets the isolated demo database, use `ENRICHMENT_ENABLED=false` to avoid website requests, and keep `EXPORT_CSV=true` if showing a CSV. Do not mix live collection results into the demo database. The enrichment queue and manual contact commands use the configured database without filtering records to demo source, so reconfirm the target before using sections 4–6.

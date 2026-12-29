# Setup Checklist

## Local Setup

- [ ] Clone repository.
- [ ] Create local `.env` from `.env.example`.
- [ ] Fill local database credentials.
- [ ] Install Python dependencies.
- [ ] Verify setup in a clean virtual environment.
- [ ] Run PostgreSQL schema.
- [ ] Run demo mode.
- [ ] Review CSV export.
- [ ] Confirm the export directory is writable before starting a live collection run.
- [ ] Open the exported CSV in a spreadsheet app and verify UTF-8 text renders correctly.
- [ ] Confirm exported CSV headers match the documented schema before CRM import.
- [ ] Confirm exported CSV columns remain in the documented order before sharing or importing.
- [ ] Repeat the same demo command and confirm the export structure remains consistent.
- [ ] Confirm exported filenames do not expose local usernames or customer names.
- [ ] Confirm the exported row count matches the terminal summary before sharing the file.
- [ ] Verify the CSV delimiter is detected correctly by the target spreadsheet or CRM importer.
- [ ] Verify commas, quotes, and line breaks inside company fields remain intact after CSV export and re-import.
- [ ] Confirm missing optional values export as empty fields rather than literal `None` or `null` strings.
- [ ] Confirm CSV files end with a newline for consistent command-line processing.
- [ ] Reopen a demo export using an explicit UTF-8 import setting and confirm no replacement characters appear.
- [ ] Verify duplicate company IDs do not appear in a single CSV export.
- [ ] Verify CSV record separators match the target importer's requirements. The [current exporter](../src/exporter.py) uses the default Python `csv.DictWriter` dialect (CRLF record separators) with `newline=""`; LF-only output is not configured. Validate records with a CSV reader rather than counting physical lines, since fields may contain embedded newlines.
- [ ] Confirm an unexpectedly large CSV export is reviewed before sharing or importing.
- [ ] Confirm CSV headers contain no leading or trailing whitespace before import.
- [ ] Confirm the CSV encoding is detected as UTF-8 before handing the file to an automated importer.
- [ ] Review text fields beginning with `=`, `+`, `-`, or `@` before opening exports in spreadsheet software.
- [ ] Verify every exported row has the same number of fields as the header before import.
- [ ] Confirm leading and trailing whitespace in exported text fields is intentional before CRM import.
- [ ] Verify exported URLs use an expected `http` or `https` scheme before sharing the file.
- [ ] Confirm the CSV header contains no duplicate column names before import.
- [ ] Check exported text fields for unexpected control characters before CRM import.
- [ ] Reject zero-byte CSV exports before sharing or importing them.
- [ ] Confirm a new export cannot silently overwrite an unrelated existing CSV file.
- [ ] Record or review the exported file size so truncated or unexpectedly large outputs are caught early.
- [ ] Record a checksum for any CSV handed off for import so transfer corruption can be detected.
- [ ] Record the collection date with each shared export so recipients can assess data freshness.
- [ ] Spot-check the first and last exported records before handing the CSV to another system.
- [ ] Record the CSV schema version with shared exports when downstream imports depend on a fixed column layout.
- [ ] Confirm shared export filenames include a neutral project label and collection date, not customer-identifying text.
- [ ] Confirm CSV header capitalization matches the documented schema before case-sensitive imports.
- [ ] Confirm blank trailing rows are removed before importing a CSV into another system.
- [ ] Confirm the collection timestamp is present and plausible before treating an export as current.
- [ ] Confirm the export collection date is included in any handoff note so stale files are not mistaken for current data.
- [ ] Confirm each shared export identifies the public or demo source used for collection without exposing credentials.
- [ ] Confirm the export age is reviewed before using it for outreach or CRM import.
- [ ] Confirm the source label in the handoff note matches the source recorded in the export metadata.
- [ ] Confirm the export timestamp is not in the future relative to the handoff date.
- [ ] Compare the parsed CSV row count with the expected data-record count after reopening the file.
- [ ] Verify exports contain no completely empty data rows between valid records.
- [ ] Confirm the export timestamp is no older than the freshness window expected by the downstream workflow.
- [ ] Confirm a demo export can be regenerated from documented inputs without manual data edits.
- [ ] Confirm a regenerated demo export preserves the same header and row ordering when the input dataset is unchanged.
- [ ] Record the parser version or source commit alongside a shared demo export so its provenance can be reproduced later.
- [ ] Confirm the documented demo command still reproduces the published sample export after dependency updates.
- [ ] Confirm any shared export handoff note states the expected freshness window so recipients know when to regenerate it.
- [ ] Verify the checksum recorded in the handoff note matches the final CSV after any rename or transfer.
- [ ] Confirm schema version, parser commit, collection date, and checksum refer to the same final CSV artifact before handoff.
- [ ] Reopen the final handoff CSV after transfer and verify its checksum and row count still match the recorded values.
- [ ] Confirm the final handoff note references exactly one CSV artifact so recipients cannot confuse superseded exports with the current file.
- [ ] Verify spreadsheet-safety escaping is applied only during export and never changes canonical source URLs, IDs, or deduplication keys.

## Database Setup

For local demo setup, create an isolated `lead_parser_demo_db` database and confirm the local `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, and `POSTGRES_USER` settings point to it. The parser constructs its connection URL from these values rather than reading `DATABASE_URL`.

```bash
psql -d lead_parser_demo_db -v ON_ERROR_STOP=1 -f sql/001_schema.sql
psql -d lead_parser_demo_db -v ON_ERROR_STOP=1 -f sql/002_demo_data.sql
```

The commands assume the local PostgreSQL connection defaults match the demo environment; specify the appropriate local host, port, and role if needed. Never load the demo seed into a production database.

- [ ] Confirm a test backup can be restored before using non-demo data.

## Demo Run

Run from the repository root in a configured Python environment. For an offline smoke check, explicitly disable website enrichment and write to a new temporary directory:

```bash
demo_dir=$(mktemp -d) &&
ENRICHMENT_ENABLED=false EXPORT_CSV=true EXPORT_PATH="$demo_dir/leads.csv" \
  python src/main.py --city "Москва" --category "Металлообработка" --limit 3 --demo
```

This selects demo fixtures without live collection or website requests. Leave `--save-db` absent to avoid database writes. Inspect the CSV in the temporary directory; no existing export should be overwritten.

The `make demo` shortcut supplies `--demo` but does not override enrichment or export configuration. For a terminal-only offline run using that shortcut, set `ENRICHMENT_ENABLED=false EXPORT_CSV=false make demo` so website lookups and CSV writes remain disabled.

## Before Public Release

- [ ] Remove real exports.
- [ ] Confirm generated demo exports contain no local file paths or operator names.
- [ ] Remove `.env`.
- [ ] Check screenshots.
- [ ] Run secret search.
- [ ] Keep only demo data.
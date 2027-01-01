# Database Schema

This project uses PostgreSQL as a small lead-research database.

## Tables

### `parser_jobs`

Stores each parser run for which `--save-db` is enabled and reaches the persistence phase. Collection-only or CSV-only runs do not create a parser job. The CLI creates the job, saves companies, saves enrichment sources, and marks the job finished in separate database transactions; Optional CSV export follows those writes. A later error can leave a `running` job with partial saved state, or a `finished` job even if an enabled CSV export fails. Check database and file outcomes separately; failure recovery tests belong in an isolated synthetic database.

| Column | Purpose |
|---|---|
| `id` | Job ID |
| `city` | Selected city |
| `category` | Selected business category |
| `limit_requested` | Requested company limit |
| `status` | Job status |
| `found_count` | Number of companies returned by the collector |
| `new_count` | New companies inserted into the database |
| `duplicate_count` | Existing companies detected by deduplication |
| `enriched_count` | Number of saved enrichment source records |
| `started_at` / `finished_at` | Run timestamps |

### `companies`

Stores normalized company cards from either the synthetic collector or 2GIS.

Deduplication is based on:

```text
source + source_company_id
```

The [schema](../sql/001_schema.sql) enforces this key for non-null source IDs; there is no separate uniqueness constraint on name, city, and address. The collector supplies source IDs for its records. On conflict, [`save_companies_for_job`](../src/db.py) refreshes selected company fields, retains an existing phone or website when the incoming value is null, and does not update the stored latitude or longitude. A duplicate count therefore does not imply a complete replacement or a fully refreshed company card.

Important fields:

| Column | Purpose |
|---|---|
| `source` | Data source, e.g. `2gis` |
| `source_company_id` | External company ID from the source |
| `name` | Company name |
| `category` | Requested category |
| `city` | City |
| `address` | Address |
| `phone` | Phone if available from API permissions |
| `website` | Website if available from API permissions |
| `rating` | Public rating |
| `reviews_count` | Number of public reviews |
| `latitude` / `longitude` | Geo coordinates |

### `company_contacts`

Stores contact records and a verification marker. The current [`--add-contact`](../src/main.py) command sets `is_verified=true` based on the operator's action; it does not independently confirm contact ownership, validate the value, or restrict `contact_type` to the suggested labels. Review the source and verify the contact manually before recording it; use only synthetic values in the demo.

| Column | Purpose |
|---|---|
| `company_id` | Link to company |
| `contact_type` | `phone`, `website`, or `email` |
| `value` | Contact value |
| `source_url` | Where the contact was found |
| `is_verified` | Stored verification marker (not automated proof) |

Unique constraint:

```text
company_id + contact_type + value
```

For an existing key, [`add_company_contact`](../src/db.py) updates the verification marker and replaces the source URL only when the incoming URL is non-null. Repeating the same contact does not create another row; test a repeated synthetic value and confirm the row count stays unchanged while the existing source URL survives an omitted replacement.

### `enrichment_sources`

Stores enrichment hints and source links for manual or API-based research. Unlike `companies` and `job_companies`, this table has no unique constraint across its source fields; rerunning the demo can append additional hint rows. Its row count is not a count of unique companies or verified contacts.

Examples:

```text
google_search
yandex_search
2gis_card
company_website
search_query
```

### `job_companies`

Many-to-many link between parser jobs and companies.

This allows seeing which companies were returned in each run. The `(job_id, company_id)` key prevents duplicate links within one job, while `is_new` records whether the company was inserted during that job. The link refers to the current company row, not a historical snapshot of its fields. Deleting a job cascades to its links but leaves companies intact; deleting a company cascades to its links, contacts, and enrichment sources. Verify any cleanup or historical reporting assumptions using an isolated synthetic database.

## Useful Checks

Run these read-only checks only against an isolated synthetic `lead_parser_demo_db`. The first counts all rows in that database; it is not partitioned by source. The second reports contact counts for demo companies without displaying contact values or source URLs.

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

```bash
psql -d lead_parser_demo_db \
  -c "SELECT cc.contact_type, cc.is_verified, COUNT(*) AS contact_count
      FROM company_contacts cc
      JOIN companies c ON c.id = cc.company_id
      WHERE c.source = 'demo'
      GROUP BY cc.contact_type, cc.is_verified
      ORDER BY cc.contact_type, cc.is_verified;"
```

# Maintenance checklist

Before publishing a demo export, confirm the CSV opens cleanly, row counts match the run summary, and no private lead data is included.

Record the parser version and category input used for any portfolio sample so the export can be reproduced later.

Use a small fixed test category after dependency updates to catch unexpected parsing or column-order changes.

Confirm empty search results produce a valid header-only export instead of a failed or malformed CSV.

Verify UTF-8 exports preserve non-Latin company names and addresses without replacement characters.

Compare export headers against the documented schema before release so downstream imports are not broken by silent column changes.

Open one sample export with the documented delimiter settings to confirm commas inside company names or addresses remain correctly quoted.

Run the same fixed input twice and compare normalized outputs to detect unexpected nondeterministic ordering or duplicate rows.

Check duplicate source organization identifiers before export: the [CSV writer](../src/exporter.py) does not include `source_company_id` in its output columns. The display name is not a unique identifier; compare the exported data-row count to the normalized collection instead of deduplicating the CSV by name alone.

Confirm generated export filenames use a portable timestamp format without spaces or platform-specific characters.

Verify a cancelled or interrupted run leaves no partial export that could be mistaken for a complete dataset.

Confirm rate-limit or network retries do not duplicate rows in the final export.

Verify numeric and phone fields remain text-safe in spreadsheet applications so leading zeros are not lost.
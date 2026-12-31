# Enrichment Strategy

The project separates lead collection from contact enrichment.

This is intentional: public company cards and verified contacts have different reliability levels.

## Current MVP Enrichment

The current repository version does not scrape search engine result pages. [`src/enrich.py`](../src/enrich.py) prepares search links and, when enrichment is enabled and a company website is available, attempts to extract the first email-like string from the page. A failed HTTP request or missing email leaves the record unenriched; a match is not proof of contact ownership. The current extractor searches parsed page text rather than `mailto:` link attributes, and records the originally supplied website as `source_url`, not necessarily the final redirect destination. Verify the actual source separately before recording a contact; use mocked page responses to test these cases without querying real websites.

Search hints are generated even for companies with a website, including when website enrichment is disabled. Constructing the URLs does not issue a search request, but opening them sends the encoded company name, city and optional address to the selected search provider. Use only synthetic hints in public demos and distinguish unvisited links from verified sources. A 2GIS detail link is generated only for records with `source == "2gis"` and a non-empty source-company ID.

The queue supports later verification:

```text
company name + city + address
        ↓
search query
        ↓
Google search link
Yandex search link
2GIS company card link
        ↓
manual or API-based contact verification
        ↓
company_contacts
```

## Why This Design

The goal is to keep the public repository stable, clean, and portfolio-ready.

Search-engine HTML scraping is fragile because:

- result page markup changes;
- search engines may return JavaScript-only pages;
- anti-bot pages may appear;
- result quality differs by region and network;
- false positive contacts are common.

For a production system, enrichment should use permitted data sources.

## Contact Confidence Levels

### 1. API-provided contacts

Highest confidence if the data source contract allows these fields.

Example:

```text
2GIS API plan with contact field permissions
```

### 2. Company website contacts

Medium/high confidence when the source URL is the official company website.

### 3. Directory contacts

Medium/low confidence. These should be verified before outreach.

### 4. Search snippets or generic pages

Low confidence. Do not treat as verified contacts.

## Verification Model

Search hints and website lookup results may be exported or saved as enrichment sources. They are not automatically inserted as verified rows in `company_contacts`. Use the separate manual contact workflow only after reviewing the source.

The current [`save_enrichment_sources`](../src/db.py) appends source rows without deduplication, and the queue groups by company and selects URLs with `MAX`, not by most recent collection time. Repeated database-backed runs can therefore add duplicate hints even when a company is deduplicated. A missing 2GIS URL may still have a text-only source row. Do not treat the number of source rows or the displayed queue link as proof of unique, fresh or verified contacts.

Contacts in `company_contacts` have:

```text
is_verified = true/false
```

Recommended approach:

```text
auto-discovered contact → is_verified=false
human-confirmed contact → is_verified=true
```

## Production Roadmap

Possible production enrichment providers:

- official search API;
- paid 2GIS contact access;
- company website crawler with rate limits;
- manual verification dashboard;
- email validation API;
- CRM integration.

## Local Experiments

For synthetic demos, set `ENRICHMENT_ENABLED=false` to prevent website requests while still preparing search-link hints. The offline result may still contain the supplied website as `source_url`, with `email=None` and `enriched=False`; it is source metadata, not evidence that the site was fetched or verified. See the [demo scenario](demo-scenario.md).

Local scripts may be used for private experiments with public web pages, but they should not be part of the public portfolio repository unless they are stable, permitted, and documented.

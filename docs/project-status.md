# Project Status

_Implementation summary reviewed: 2026-12-25; the maintenance backlog remains proposed work._

## Current State

The repository contains an MVP with synthetic collection, optional live API integration, and optional persistence. The following scope describes the checked-in implementation, not a verified production deployment.

Implemented:

- company collection by city and category;
- safe demo mode and live 2GIS API mode;
- PostgreSQL persistence;
- parser job history;
- duplicate detection;
- enrichment source queue;
- manually verified contacts;
- CSV export;
- terminal reports;
- setup, security, architecture, and demo documentation.

The current [CSV exporter](../src/exporter.py) writes source text through `csv.DictWriter` without spreadsheet-formula escaping, uses company names to associate enrichment entries, and overwrites the selected output path. Use a fresh demo-only path and review untrusted fields before opening a live export in a spreadsheet. Formula escaping and stable source-ID-based enrichment association remain future regression criteria, not verified guarantees.

## What Is Working

The current pipeline is:

```text
city + category
      ↓
2GIS API / demo dataset
      ↓
normalization and duplicate checks
      ↓
enrichment hints / optional website lookup
      ↓
optional PostgreSQL persistence
      ↓
optional CSV export
```

## Current Limitation

Phone, website, and email fields may be unavailable when the connected 2GIS API plan does not include contact data.

The project handles this by preparing enrichment links and supporting manual verification instead of attempting aggressive scraping or bypass techniques.

## Next Practical Milestone

The next useful release should focus on improving the existing project instead of creating a separate duplicate CRM backend.

Priority:

1. add lead status management;
2. add notes for each company;
3. improve CSV import/export flow;
4. add a lightweight dashboard;
5. prepare integration with n8n and external CRM systems;
6. add automated tests for duplicate handling and database writes;
7. add an export regression test confirming spreadsheet escaping runs only after canonicalization and deduplication;
8. add a deterministic export-order regression check: repeated exports of the same canonical demo inputs should have identical row order, quoting, line endings, and CSV bytes.
9. document a dry-run export check that writes only to a temporary output path.

## Portfolio Positioning

This project demonstrates:

- Python application structure;
- PostgreSQL schema design;
- API integration;
- data normalization;
- duplicate prevention;
- enrichment workflow design;
- secure configuration practices;
- business-oriented documentation.

## Export maintenance checklist

The checks below are pending verification guidance, separate from the portfolio capabilities listed above. Record synthetic fixture inputs, observed results, and the generating commit for completed checks; do not present untested export behavior as guaranteed.

- Record the source date, demo command parameters, and generating source commit beside each portfolio CSV so examples remain traceable and reproducible; use synthetic parameters without credentials or private query values.

- Verify portfolio CSV files open consistently as UTF-8 and retain deterministic headers without machine-specific metadata.

- Verify source URL normalization is deterministic and preserves distinctions required for contact provenance.

- Verify CSV quoting preserves synthetic values containing commas, quotes, or line breaks during export and re-import; include a field containing all three, compare parsed values rather than raw line counts, and verify an embedded line break does not become an extra record.

- Document the fields removed from demo exports so portfolio samples remain free of contact data and unstable identifiers.

- Document the deterministic sort order used for demo exports so regenerated portfolio samples produce reviewable diffs.

- Document bounded retry and backoff behavior for source requests without exposing proxy or credential details.

- Document the pagination stop condition and a bounded page limit so demo runs cannot continue indefinitely.

- Document cache lifetime, cache-key inputs, and invalidation triggers using synthetic fresh, expired, and missing entries; record the fixture snapshot version separately from cache age so reproducible demos do not silently mix old cached records with refreshed pages.

- Document category-query normalization for whitespace and letter case so equivalent demo inputs remain reproducible; use synthetic leading, trailing, repeated-space, mixed-case, and non-Latin examples to define canonical query labels, cache keys, and audit values while preserving the original display input separately.

- Record an output-schema version beside published demo exports so downstream examples remain interpretable.

- Document bounded concurrency and rate-limit handling for reproducible, source-friendly demo runs.

- Validate required export columns before publishing a demo dataset so downstream examples remain reproducible.

- Document a successful zero-result export with synthetic empty input: preserve required CSV headers or the documented empty JSON structure, record zero rows and completed status, and distinguish it from source failure or interrupted pagination without inserting placeholder organizations.

- Document the audit fields recorded with each export, including query parameters, generation time, and schema version.

- Document how duplicate organizations are identified when source records contain formatting differences in names or addresses.

- Document how interrupted exports are marked so partial files cannot be mistaken for completed datasets.

- Document how source response timestamps are preserved to support freshness checks in exported datasets; use synthetic source-provided, receipt-only, missing, and invalid timestamps to define normalized UTC fields, provenance, age calculation, and an unknown-freshness marker without substituting export time for source time.

- Document how parser warnings are summarized separately from fatal errors in an export run report; use synthetic optional-field, malformed-record, and page-level failures to define category counts, exit status, completion marker, and redacted examples without including raw contact details or source payloads.

- Document how exports identify records with missing optional fields without treating them as parser failures; use synthetic absent, empty, and malformed optional values to define exported null representation, warning counts, and schema-valid completion while keeping required-field failures separate.

- Document how category aliases are normalized so repeated runs use consistent query labels.

- Document how malformed source records are counted and reported without exposing raw private contact details.

- Document how request identifiers are recorded to correlate retries without storing full source payloads; use synthetic initial, retried, and paginated requests to distinguish run, page, and attempt identifiers, specify retention and redaction, and verify logs correlate failures without URL query values or contact data.

- Document schema validation across pages using a synthetic second page with a missing required field or changed field type; define rejection or quarantine rules and mark the export incomplete when required validation fails, preserving the previous verified output instead of silently dropping invalid rows.

- Document atomic export publication so validated output replaces prior files only after a run completes successfully; use synthetic success, validation-failure, and interruption cases to specify temporary-output naming and promotion, verifying failed runs leave the previous verified export and its integrity metadata unchanged.

- Document the row count and checksum recorded after each export is published for integrity verification; use a synthetic completed export to define the checksum algorithm, byte scope, metadata format, and verification command, with mismatched or missing metadata marking the artifact unverified rather than silently regenerating evidence.

- Document how export integrity metadata is regenerated when a completed dataset is intentionally replaced.

- Document the character encoding and line-ending convention used for portable, reproducible exports; state the encoding, byte-order-mark policy, and newline sequence for each format, then round-trip synthetic non-ASCII text and embedded line breaks to verify preserved values without using real listings.

- Document locale-independent formatting for numbers, dates, and delimiters in reproducible exports; compare synthetic decimal values and timestamps under two locale settings, state the numeric precision and date format, and verify CSV delimiters and parsed values remain unchanged without real listing data.

- Document locale-independent text collation so export ordering remains stable across operating systems; name the comparison algorithm and version where applicable, then use synthetic accented and mixed-script names to verify identical order across supported environments, marking untested combinations explicitly.

- Document integrity verification for compressed exports, including checks before publication and after extraction; use synthetic valid and corrupted archives to compare file counts and content checksums, refusing publication on mismatch while preserving the previous verified artifact.

- Document deterministic handling of null, empty, and missing values so regenerated exports produce stable diffs; use synthetic null, empty-string, absent-key, zero, and false cases to define CSV and JSON representations without collapsing valid zero or false values into missing data.

- Document collision-resistant export naming when multiple reproducible runs complete within the same time window; use two synthetic runs with the same timestamp to specify unique output paths and no-overwrite behavior, keeping run identity in filenames separate from deterministic export contents.

- Document deterministic field ordering for CSV and JSON exports when the public export schema is extended; use synthetic records with shuffled input keys to define CSV column order and serialized JSON key order, checking existing field positions and schema-version handling without implying JSON consumers depend on key order.

- Document checkpoint-safe retry behavior when the map provider returns rate-limit responses during a demo export; use synthetic throttled responses to specify bounded backoff, unchanged page checkpoints until success, and explicit incomplete status when retries are exhausted without duplicating exported rows.

- Document checkpoint recovery when a pagination cursor expires before a rate-limited demo collection finishes; use a synthetic expired-cursor response to define restart or abort behavior, retain deduplication state, and mark incomplete output explicitly without repeatedly retrying the invalid cursor.

- Document source-attribution and license metadata included with each portfolio-safe demonstration export; define provenance and permission-reference fields using a clearly labelled synthetic example, marking unknown terms as unverified rather than implying a provider endorsement or redistribution permission.

- Document coordinate precision in demonstration exports to avoid implying accuracy beyond the source data; use synthetic positive, negative, and missing coordinate cases to define rounding and null representation, retaining no more decimal precision than the source supplies and never substituting zero for missing values.

- Document deterministic duplicate handling when the same listing appears on multiple paginated result pages; replay synthetic pages containing one repeated source identifier in reversed order to define field precedence and verify one exported row with consistent duplicate counts.

- Document Unicode normalization for business names before deterministic duplicate detection and export sorting; use synthetic composed and decomposed equivalents to specify the comparison form while preserving original display text, and verify equal normalized names alone never merge distinct source identifiers.

- Document UTC ISO-8601 export timestamps so artifacts remain comparable across operator timezones and locales; define the timestamp's meaning and precision, then serialize one synthetic instant from two timezone settings to verify identical UTC output with an explicit Z suffix.

- Document stable handling of listings whose category label changes between paginated source responses; use a synthetic repeated source identifier with two category labels to define label precedence and provenance while verifying the listing remains a single export row.

- Document how unavailable contact fields are distinguished from intentionally redacted values in demonstration exports; use synthetic present, unavailable, and redacted cases to specify value and status representation so a redacted field cannot be mistaken for a confirmed absence.

- Document stable export ordering when the source changes result ranking between otherwise identical requests; use two synthetic inputs with swapped source ranks to define deterministic sort keys and verify byte-equivalent row order without sourced business records.

- Document CSV encoding and delimiter guarantees so demonstration exports open consistently across locales; define encoding, delimiter, header, and BOM policy, then round-trip a synthetic non-Latin row containing a delimiter and line break without using sourced business data.

- Document source provenance fields for each demonstration export without exposing request credentials or private metadata; define provider, retrieval timestamp, category, page reference, and schema version fields, and show them with a synthetic row that omits tokens and sensitive query parameters.

- Document deterministic sorting of non-Latin business names without relying on the operator's system locale; define normalization, case handling, and a stable tie-break key, then compare synthetic Cyrillic and Latin fixtures under two locale settings while preserving original display names.

- Document an explicit incomplete-export marker when pagination stops before all expected source pages are processed; use a synthetic interrupted page sequence to specify the completion flag and processed-page count, distinguishing partial results from a successful zero-row export.

- Document canonical website URL normalization before duplicate detection and deterministic export; use synthetic URLs to specify treatment of host casing, trailing slashes, and query parameters, including distinct paths that must not be merged.

- Document deterministic address-component normalization while preserving the source-formatted address for display; use synthetic examples with whitespace, missing components, and distinct building numbers to specify normalized output without merging different premises.

- Document export row-count summaries so incomplete or unexpectedly filtered demonstration results are visible; reconcile synthetic input, duplicate, filtered, and exported counts using mutually exclusive categories, with a separate completion flag for unfinished pagination.

- Document consistent treatment of temporarily closed and permanently closed listings in demonstration exports; use synthetic open, temporarily closed, permanently closed, and unknown-status records to specify expected inclusion and exported status values.

- Document the deduplication preference when one business appears in multiple categories with conflicting metadata; add a synthetic two-category example with the same source identifier and specify the expected retained fields, category provenance, and single exported row.

- Document canonical formatting of public phone fields while preserving the source-formatted display value; use synthetic country-code, extension, ambiguous-region, and invalid cases to define normalized output and validation status, and never merge listings solely because normalized phone values match.

- Document canonicalization of public email fields while preserving the source-formatted display value; use synthetic casing, surrounding whitespace, internationalized-domain, invalid, and missing cases to define normalized output and validation status, and never merge listings solely because normalized addresses match.

- Document website redirect handling during URL validation without silently changing source provenance; use synthetic same-host, cross-host, loop, and excessive-hop redirects to define the retained source URL, resolved URL status, and validation outcome without contacting real businesses.

- Document source-schema drift handling when pagination responses add, remove, or change the type of a field; use synthetic compatible, unknown-field, missing-required-field, and wrong-type records to define tolerant parsing versus explicit incomplete status without silently coercing business data.

- Document locale-independent parsing and serialization of numeric fields such as coordinates and ratings; use synthetic dot-decimal, comma-decimal, grouped, missing, and invalid values to define accepted input and deterministic output without relying on the operator's locale.

- Document preservation and optional normalization of public opening-hours fields; use synthetic closed, all-day, split-interval, overnight, localized-text, and unknown-timezone cases to retain the source representation, mark parsing confidence, and avoid inventing a timezone or open-now status.

- Document how a changing source total during pagination affects completion status; use synthetic growing, shrinking, and stable page sets to define a snapshot boundary or explicit incomplete marker, retain deduplication, and avoid claiming full coverage from a moving dataset.

- Document latitude/longitude order and range validation for public location fields; use synthetic valid, swapped, out-of-range, missing, and zero-coordinate records to preserve source values, mark invalid geometry explicitly, and avoid silently relocating an organization.

- Document validation of truncated or partially decoded source responses before pagination state advances; use synthetic incomplete JSON, mismatched length, interrupted compression, and valid payloads to retry within bounds, retain the prior checkpoint, and mark output incomplete without duplicating rows.

- Document normalization of HTML entities and Unicode whitespace in public names and addresses; use synthetic non-breaking, narrow, zero-width, repeated, and ordinary spaces to keep display text readable, preserve the original source field for audit, and avoid unstable duplicate keys.

- Document handling of control characters and null bytes in public text fields before storage and export; use synthetic tabs, line breaks, C0 controls, nulls, and ordinary Unicode to preserve permitted formatting, reject unsafe bytes deterministically, and keep CSV row boundaries stable.

- Document cache validation when the source returns `304 Not Modified`; use synthetic present, expired, corrupt, and missing cache entries to reuse only a verified body, perform a bounded unconditional refetch when needed, and avoid advancing pagination from an absent payload.

- Document rejection of successful HTTP responses whose body is HTML, a consent page, or a challenge instead of the expected JSON schema; use synthetic content types and body signatures to avoid caching or parsing the page as business data, retry within bounds, and mark the export incomplete.

- Document handling of unexpected `206 Partial Content` responses for endpoints expected to return complete JSON pages; use synthetic valid full, correctly ranged, mismatched-range, and missing-range bodies to avoid caching partial business data, retry safely, and retain the prior pagination checkpoint.

- Document the scope of source identifiers when the same identifier can appear in different cities or regions; use synthetic same-scope duplicates and cross-scope collisions to define the composite identity, preserve location provenance, and prevent unrelated public listings from being merged into one export row.

- Document handling of source rate limits and HTTP `429` responses during pagination; use synthetic valid, missing, excessive, and malformed retry-delay values to bound backoff, preserve the last completed page checkpoint, avoid duplicate rows, and mark the export incomplete when the retry budget is exhausted.

- Document transport-failure handling for DNS, TLS, connection-reset, and timeout errors during source pagination; use synthetic failures to apply bounded retries, avoid caching an error as a valid empty page, retain the last completed checkpoint, and mark the demonstration export incomplete without duplicating rows.

- Document maximum response-body limits before decoding source pages; use synthetic ordinary, boundary, oversized-declared, oversized-streamed, and compressed-expansion payloads to abort safely, avoid caching partial public data, retain the last completed pagination checkpoint, and mark the export incomplete.

- Document response-decoding rules when source `Content-Type`, charset, and compression headers disagree with payload bytes; use synthetic valid UTF-8, mislabeled, invalid-sequence, truncated-compression, and unsupported-encoding fixtures to fail explicitly, avoid caching corrupted public data, and retain the pagination checkpoint.

- Document source-endpoint redirect handling during pagination; use synthetic same-host, allowlisted-host, cross-host, loop, downgrade, and excessive-hop redirects to preserve request identity and checkpoints, refuse credential forwarding outside the approved origin, and mark exports incomplete rather than accepting an unexpected body.

- Document JSON parser limits for nesting depth, object-member count, array length, and total scalar count; use synthetic ordinary, boundary, deeply nested, wide, and many-small-value payloads to reject pathological responses before persistence, preserve the last page checkpoint, and mark the export incomplete.

- Document pagination recovery when a source cursor or continuation token expires; use synthetic valid, expired, replayed, malformed, and replaced-token responses to restart only from a documented safe boundary, deduplicate by scoped public identifier, retain the last completed checkpoint, and mark the export incomplete if continuity cannot be proven.

- Document handling of unexpected HTTP `206 Partial Content` responses from source pages; use synthetic valid-full, unsolicited-partial, malformed-range, truncated-range, and repeated-range fixtures to reject incomplete JSON, avoid caching partial public data, retain the last completed checkpoint, and mark the export incomplete.

- Document response-length validation when `Content-Length` disagrees with bytes received; use synthetic exact, shorter, longer, missing, duplicate-header, and compressed-response fixtures to reject truncated or ambiguous JSON, avoid caching partial public data, retain the last completed checkpoint, and mark the export incomplete.

- Document pagination consistency when public source records are inserted, removed, or reordered during a run; use synthetic stable, shifted, duplicated, missing, and changed-sort snapshots to deduplicate by scoped identifier, detect continuity gaps, retain the last proven checkpoint, and mark the export incomplete rather than mixing snapshots silently.

- Document numeric parsing rules for non-finite values, exponential notation, and integers beyond the safe exact range; use synthetic ordinary, boundary, `NaN`, infinity-like, oversized-ID, and precision-loss fixtures to reject ambiguous fields or preserve identifiers as strings, avoid corrupted deduplication, and mark the export incomplete.

- Document spreadsheet-formula injection protection for CSV exports; use synthetic values beginning with `=`, `+`, `-`, `@`, tabs, line breaks, and ordinary text to preserve the original public value in a safe representation, keep row boundaries stable, and verify exports without opening them in a live spreadsheet application.

- Document the CSV byte-level output contract for UTF-8 BOM presence, line endings, final newline, and quoting; use synthetic Unicode, multiline, empty, and boundary records to produce deterministic cross-platform bytes, preserve field content, and verify fixtures without introducing locale-dependent encoding.

- Document validation of public latitude and longitude fields before export; use synthetic valid, boundary, swapped, out-of-range, excessive-precision, null, and non-numeric coordinates to preserve the documented axis order, reject ambiguous locations, avoid false deduplication, and mark affected rows or exports incomplete.

- Document parsing policy for duplicate keys in public JSON objects; use synthetic identical, conflicting, case-variant, nested, boundary-size, and escaped-key fixtures to reject ambiguous records before normalization, avoid parser-dependent last-key-wins behavior, retain the last proven checkpoint, and mark the export incomplete.

- Document handling of bidirectional Unicode controls in public names, addresses, and CSV fields; use synthetic LTR, RTL, mixed-script, isolate, override, unbalanced, and ordinary values to prevent misleading rendered order, preserve auditable source text safely, keep row boundaries stable, and mark ambiguous records incomplete.

- Document source throttling when public endpoints return `429` or rate-limit metadata; use synthetic valid, missing, malformed, excessive, and conflicting `Retry-After` fixtures to apply bounded authoritative delay with jitter, avoid parallel retry storms, retain the last proven checkpoint, and mark the export incomplete if the retry budget expires.

- Document rejection of obsolete folded, oversized, excessive, or ambiguously duplicated HTTP response headers; use synthetic ordinary, `obs-fold`, boundary-size, repeated, conflicting, and mixed-case fixtures to parse deterministically, avoid caching ambiguous public payloads, retain the last proven checkpoint, and mark the export incomplete.

- Document rejection of ambiguous HTTP message framing when `Transfer-Encoding`, `Content-Length`, chunk boundaries, or trailers conflict; use synthetic valid-chunked, dual-length, malformed-chunk, premature-end, unexpected-trailer, and oversized-body fixtures to avoid request-smuggling-style ambiguity, cache no partial public payload, retain the last proven checkpoint, and mark the export incomplete.

- Document handling of unexpected `Set-Cookie` responses from public source endpoints; use synthetic absent, session, persistent, duplicate, oversized, cross-domain, and malformed cookie fixtures to avoid storing or replaying unneeded state, preserve stateless pagination, cache no credential-bearing response metadata, and mark authentication-dependent behavior unsupported.

- Document cache-age decisions when public responses include `Date`, `Age`, `Cache-Control`, or `Expires` headers; use synthetic fresh, stale, conflicting, malformed, missing, and clock-skewed fixtures to derive one bounded freshness result, avoid reusing unverifiable bodies, retain the last proven pagination checkpoint, and mark the export incomplete when validation fails.

- Document handling of HTTP informational responses before the final public payload; use synthetic `100 Continue`, `102 Processing`, `103 Early Hints`, repeated-1xx, missing-final, and conflicting-final fixtures to ignore non-final metadata safely, accept exactly one validated terminal response, cache no hints as content, and retain the last proven checkpoint.

- Document cache-variant validation for HTTP `Vary` and content-negotiated public responses; use synthetic absent, supported-header, wildcard, malformed, compressed, language-dependent, and conflicting variants to key cached bodies by the validated request dimensions, avoid cross-variant reuse, retain the last proven checkpoint, and mark the export incomplete when variant identity is ambiguous.

- Document bounded handling of HTTP redirects from public source endpoints; use synthetic absolute, relative, same-origin, cross-origin, loop, excessive-hop, downgrade, and malformed-location fixtures to resolve targets deterministically, avoid forwarding sensitive headers, cache only the validated terminal response, retain the last proven checkpoint, and mark the export incomplete on ambiguity.

- Document conditional cache validation with `ETag`, weak validators, and `Last-Modified`; use synthetic strong-match, weak-match, changed-body, conflicting-validator, malformed-date, missing-cache, and unexpected-304 fixtures to send only appropriate conditions, reuse only a verified body, retain the last proven checkpoint, and mark the export incomplete when validation is ambiguous.

- Document TLS certificate and hostname validation for public source endpoints; use synthetic valid-chain, expired, not-yet-valid, hostname-mismatch, unknown-authority, intercepted, and clock-skew fixtures to fail closed without custom trust bypasses, cache no response from an unverified peer, retain the last proven checkpoint, and mark the export incomplete.

- Document public-endpoint DNS and resolved-address validation before each connection and redirect; use synthetic public, loopback, private, link-local, IPv4-mapped, resolution-change, and rebinding fixtures to reject non-public destinations, avoid forwarding request metadata across trust boundaries, cache no unverified response, retain the last proven checkpoint, and mark the export incomplete.

- Document rejection of source URLs containing userinfo, embedded credentials, fragments, or ambiguous Unicode hostnames; use synthetic ordinary, username-only, username-password, empty-userinfo, fragment, IDN, confusable, and percent-encoded fixtures to canonicalize only safe public targets, avoid credential propagation, cache no ambiguous response, and retain the last proven checkpoint.

- Document handling of HTTP `Content-Location` metadata on validated public responses; use synthetic absent, same-URL, relative, same-origin, cross-origin, credential-bearing, malformed, and conflicting values to treat it as non-authoritative unless explicitly supported, avoid changing pagination or cache identity silently, retain the last proven checkpoint, and mark ambiguous exports incomplete.

- Document minimization of outbound HTTP `Referer` and `Origin` headers for public source requests; use synthetic absent, same-origin, cross-origin, redirect, proxy, and client-default cases to send only explicitly required non-sensitive metadata, avoid leaking query inputs or internal URLs, preserve deterministic request behavior, and retain the last proven checkpoint on rejection.

- Document deterministic `Accept`, `Accept-Language`, and charset negotiation for public source requests; use synthetic supported, unsupported, wildcard, reordered, locale-specific, conflicting-content-type, and missing-charset fixtures to request one reviewed representation, reject ambiguous decoding, keep cache variants separate, retain the last proven checkpoint, and mark incomplete exports clearly.

- Document safe handling of compressed HTTP responses from public sources; use synthetic identity, gzip, unsupported-encoding, truncated-stream, checksum-error, compression-bomb, and nested-encoding fixtures to allow only reviewed encodings, enforce compressed and expanded size limits, reject ambiguous decoding, retain the last proven checkpoint, and mark incomplete exports clearly.

- Document crash-safe cleanup of temporary HTTP response bodies before parsing or export; use synthetic complete, partial, oversized, interrupted, retry, stale-temp, and concurrent-worker fixtures to stage data in a bounded private location, publish only validated output atomically, remove abandoned artifacts safely, retain the last proven checkpoint, and expose no request data in filenames.

- Document deterministic chunking for exports that exceed a reviewed row or byte limit; use synthetic empty, exact-boundary, multi-chunk, oversized-record, interrupted, resumed, and duplicate-page fixtures to keep headers and ordering stable, publish only complete chunks atomically, preserve deduplication across boundaries, retain the last proven checkpoint, and mark partial export sets clearly.

- Document a non-sensitive export manifest for each completed export set; use synthetic empty, single-file, multi-chunk, resumed, schema-changed, checksum-mismatch, and missing-chunk fixtures to record schema version, file ordering, row counts, byte sizes, and content hashes without source URLs or request data, publish the manifest only after all chunks validate, and mark incomplete sets clearly.

- Document pagination-completeness checks for public source collection; use synthetic empty, single-page, duplicate-page, missing-page, overlapping-page, cursor-loop, reordered, and terminal-page fixtures to preserve deterministic deduplication, detect silent gaps, bound requests, retain the last proven checkpoint, and mark incomplete exports clearly without exposing source query details.

- Document a source-policy review before enabling collection from a public endpoint; use synthetic allowed, disallowed, ambiguous, changed-policy, rate-limited, authentication-required, and unavailable-policy cases to record the reviewed access basis and request limits without bypassing controls, issuing live probes, storing policy text unnecessarily, or exposing source query details.

- Document deterministic address normalization for deduplication without overwriting the public source value; use synthetic abbreviation, punctuation, whitespace, Unicode-normalization, building-unit, ambiguous, and missing-field fixtures to store a separate reviewed comparison key, preserve the original export text, avoid inventing address components, retain stable ordering, and mark uncertain matches explicitly.

- Document deterministic phone-number normalization for deduplication without replacing the public source value; use synthetic international, national, extension, punctuation, leading-zero, invalid, and missing cases to store a separate reviewed comparison key, avoid guessing country codes, preserve the original export text, prevent false merges, retain stable ordering, and mark uncertain matches explicitly.

- Document deterministic website-URL canonicalization for deduplication without replacing the public source value; use synthetic scheme, host-case, default-port, trailing-slash, fragment, tracking-parameter, international-domain, and invalid cases to store a separate reviewed comparison key, avoid following redirects or guessing equivalence, preserve original export text, prevent false merges, and mark uncertain matches explicitly.

- Document versioned category-taxonomy mapping when a public source renames, merges, or splits categories; use synthetic unchanged, renamed, merged, split, retired, conflicting, and unknown-version fixtures to preserve the original source category, store one reviewed canonical mapping separately, avoid silently reclassifying prior exports, keep deduplication stable, and mark unresolved records clearly.

- Document preservation of source-provided geocoding confidence or accuracy metadata in exports; use synthetic high, low, missing, contradictory, stale, out-of-range, and text-only location cases to keep the original value separate from normalized coordinates, avoid inventing precision or acceptance thresholds, preserve stable deduplication keys, and mark uncertain locations explicitly.

- Document preservation of source-provided parent-organization and branch identifiers for multi-location businesses; use synthetic standalone, two-branch, renamed-branch, moved-branch, duplicate-name, missing-parent, and conflicting-parent fixtures to keep each public location distinct, avoid inferring chain membership from names alone, preserve source identifiers separately, and mark unresolved relationships explicitly.

- Document rating-scale and review-count semantics for public listing exports; use synthetic unrated, single-review, low-count, high-count, changed-scale, missing-count, and contradictory records to preserve source values separately, avoid treating ratings from different scales as equivalent, prevent unsupported ranking claims, and mark incomplete evidence explicitly.

- Document typed handling of public messenger and social-contact fields in exports; use synthetic website, email, Telegram, WhatsApp, generic-messenger, malformed, duplicate, and unknown-provider records to preserve the source label and value separately, avoid coercing one provider into another, prevent contact fields from becoming deduplication keys, and mark unsupported types explicitly.

- Document postal-code handling as text with explicit country context in public listing exports; use synthetic leading-zero, alphanumeric, spaced, localized, missing, conflicting-country, and malformed records to preserve the source value, avoid numeric coercion or unsupported reformatting, keep postal codes out of deduplication keys, and mark validation uncertainty explicitly.

- Document administrative-area hierarchy in public address exports; use synthetic country, region, city, district, municipality, missing-level, conflicting-level, and renamed-area records to preserve each source component separately, avoid flattening distinct levels into one label, keep stable source identifiers where available, and mark unresolved hierarchy explicitly without inferring geography from free text.

- Document preservation of source-language codes and original localized labels in public exports; use synthetic single-language, translated, mixed-language, missing-code, unsupported-code, changed-label, and conflicting-locale records to retain original text separately from any reviewed normalized label, avoid guessing language from script alone, keep deduplication stable, and mark uncertain mappings explicitly.

- Document separate handling of public legal, trade, brand, and short organization names when a source provides them; use synthetic identical, distinct, renamed, missing-legal, missing-brand, conflicting, and mixed-language records to preserve each source field, choose a reviewed display label without overwriting originals, avoid name-only deduplication, and mark unresolved conflicts explicitly.

- Document address subpremise fields such as entrance, floor, unit, suite, or office when provided by a public listing source; use synthetic separate, combined, localized, missing, conflicting, renamed, and malformed records to preserve each source component without guessing a canonical address, keep display formatting distinct from deduplication, avoid treating access details as contact data, and mark unresolved structure explicitly.

- Document public accessibility attributes such as wheelchair entrance, accessible restroom, elevator, or step-free access when a listing source provides them; use synthetic explicit-yes, explicit-no, unknown, partial, conflicting, renamed, and stale records to preserve each source claim and timestamp separately, avoid inferring accessibility from category or photos, keep the fields out of deduplication keys, and mark uncertainty clearly.

- Document public payment-option fields such as cash, card, transfer, or contactless payment when a listing source provides them; use synthetic supported, unsupported, conditional, mixed, localized, conflicting, and stale records to preserve each source claim separately, avoid inferring acceptance from category or brand, keep payment options out of deduplication keys, and mark conditions or uncertainty explicitly.

- Document public service-area or delivery-zone fields separately from a branch's physical address; use synthetic same-area, multi-area, radius, polygon-label, city-list, missing, conflicting, and stale records to preserve the source representation without inventing geometry, avoid treating service coverage as a branch location or deduplication key, and mark uncertainty or unsupported shapes explicitly.

- Document public reservation, appointment, or online-booking links separately from general website URLs; use synthetic valid, redirected, localized, duplicate, tracking-parameter, unsupported-scheme, conflicting, and stale records to preserve the source URL and reviewed normalized form, avoid following links during parsing, keep booking URLs out of deduplication keys, and mark validation status explicitly.

- Document public price-range or average-check fields with explicit currency and source context; use synthetic exact-range, open-ended, localized-format, missing-currency, changed-currency, conflicting, promotional, and stale records to preserve raw and reviewed normalized values separately, avoid inferring currency from location alone, keep price fields out of deduplication keys, and mark uncertainty explicitly.

- Document public parking attributes such as on-site, street, paid, free, accessible, or time-limited parking when a listing source provides them; use synthetic explicit, conditional, multiple-option, localized, unknown, conflicting, and stale records to preserve each source claim and condition separately, avoid inferring availability from maps or category, keep parking fields out of deduplication keys, and mark uncertainty explicitly.

- Document public amenity flags such as Wi-Fi, restroom, outdoor seating, pet-friendly access, or takeaway when a listing source provides them; use synthetic explicit-yes, explicit-no, conditional, multiple, localized, unknown, conflicting, and stale records to preserve each source claim independently, avoid inferring amenities from reviews or category, keep flags out of deduplication keys, and mark uncertainty clearly.

- Document sanitization of public business-description text and markup from listing sources; use synthetic plain-text, allowed-line-break, HTML-like, script-like, malformed-entity, oversized, localized, and conflicting records to preserve the original source value separately from a reviewed display-safe form, avoid executing or following embedded content, keep descriptions out of deduplication keys, and mark truncation or rejection explicitly.

- Document public menu, catalog, or price-list URLs separately from a business's general website and booking links; use synthetic valid, localized, PDF, redirected, tracking-parameter, unsupported-scheme, conflicting, and stale records to preserve the source URL and reviewed normalized form, avoid following or downloading linked content during parsing, keep these URLs out of deduplication keys, and mark validation status explicitly.

- Document public brand, franchise, or network affiliation separately from a branch's legal and display names; use synthetic independent, franchisee, shared-brand, renamed-brand, multiple-brand, missing, conflicting, and stale records to preserve each source claim and identifier separately, avoid merging branches solely because they share a brand, keep affiliation out of primary deduplication keys, and mark uncertainty explicitly.

- Document public delivery or online-ordering links separately from general websites, menus, and booking URLs; use synthetic first-party, marketplace, localized, redirected, tracking-parameter, unsupported-scheme, conflicting, and stale records to preserve the source URL and reviewed normalized form, avoid following links or placing orders during parsing, keep ordering links out of deduplication keys, and mark validation status explicitly.

- Document source-provided relocation relationships between a moved listing and its previous or successor branch record; use synthetic unchanged, moved-once, moved-twice, stale-predecessor, duplicate-successor, conflicting-link, missing-target, and reopened-old-location cases to preserve each public source identifier and address separately, avoid merging records from name similarity alone, keep relocation metadata out of primary deduplication keys, and mark unresolved chains explicitly.

- Document public category hierarchy and primary-versus-secondary category fields from listing sources; use synthetic single-category, parent-child, multiple-secondary, moved-category, duplicate-label, missing-parent, conflicting-primary, and stale records to preserve source identifiers and localized labels separately, avoid inferring hierarchy from text alone, keep categories out of primary deduplication keys, and mark unresolved relationships explicitly.

- Document source-provided sponsored, promoted, or advertising status separately from ordinary listing content; use synthetic organic, sponsored, promoted-category, expired-campaign, conflicting-flags, missing-label, duplicate-record, and stale records to preserve the source claim and observation time explicitly, avoid treating prominence as quality or verification, keep promotional state out of deduplication keys, and prevent it from changing ranking silently.

- Document source-provided claimed, verified, or owner-confirmed listing badges separately from factual business fields; use synthetic unclaimed, claimed, verified, expired, conflicting-badges, missing-label, duplicate-record, and stale records to preserve the exact source claim and observation time, avoid treating a badge as proof that every field is current, keep verification state out of deduplication keys, and mark uncertainty explicitly.

- Document public photo, rating, and review-count summary fields as time-bound source observations rather than verified quality measures; use synthetic zero, positive, missing, decreased, reset, conflicting, promoted, and stale records to preserve each raw value with its observation time and reviewed normalized type, avoid fetching individual media or reviews, keep counts out of deduplication and ranking keys, and mark uncertainty explicitly.

- Document public transit references such as nearest station, stop name, route label, or walking-distance text when a listing source provides them; use synthetic explicit, multiple-options, localized, distance-only, missing, conflicting, relocated, and stale records to preserve each source claim separately, avoid geocoding or inferring accessibility from names alone, keep transit fields out of deduplication keys, and mark uncertainty explicitly.

- Document payment-method claims such as cash, bank card, online payment, or invoice only when a listing source states them; use synthetic explicit, multiple-method, localized, ambiguous-icon, missing, conflicting, recently-changed, and stale records to preserve each source claim and observation time separately, avoid inferring acceptance from category or branding, keep payment fields out of deduplication keys, and mark uncertainty explicitly.

- Document appointment or reservation requirements only when a listing source states them; use synthetic required, recommended, walk-in-accepted, channel-specific, localized, missing, conflicting, and recently-changed records to preserve the exact source claim and observation time separately, avoid inferring availability from category or opening hours, keep booking fields out of deduplication keys, and mark uncertainty explicitly.

- Document minimum-order and price-threshold claims only when a listing source states them; use synthetic fixed-amount, category-specific, delivery-only, localized-currency, range, missing, conflicting, and recently-changed records to preserve the exact source text, normalized currency when explicit, and observation time separately, avoid estimating affordability or acceptance, keep commercial thresholds out of deduplication keys, and mark uncertainty explicitly.

- Document delivery or service-area claims only when a listing source states them; use synthetic named-district, radius-text, postal-code-list, map-link-only, localized, missing, conflicting, and recently-changed records to preserve the exact source claim and observation time separately, avoid geocoding or inferring coverage from an address, keep service-area fields out of deduplication keys, and mark uncertainty explicitly.

- Document spoken or supported service languages only when a listing source states them; use synthetic single-language, multiple-language, localized-name, interpreter-available, interface-only, missing, conflicting, and recently-changed records to preserve the exact source claim and observation time separately, avoid inferring staff fluency from reviews or location, keep language fields out of deduplication keys, and mark uncertainty explicitly.

- Document temporary or seasonal closure claims only when a listing source states them; use synthetic renovation, holiday, seasonal, emergency, reopening-date, open-again, missing, and conflicting records to preserve the exact source wording and observation time separately, avoid converting uncertainty into permanent closure, keep closure fields out of identity and deduplication keys, and require a fresh source observation before clearing a prior status.

- Document branch, parent-organization, and chain relationships only when a listing source states them; use synthetic headquarters, branch, franchise, shared-brand-only, relocated-branch, missing-parent, conflicting, and recently-changed records to preserve each source claim and observation time separately, avoid inferring legal ownership from names or logos, keep relationship fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document age restrictions or audience limits only when a listing source states them; use synthetic explicit-minimum, adult-only, guardian-required, event-specific, localized, missing, conflicting, and recently-changed records to preserve the exact source wording and observation time separately, avoid inferring restrictions from category, imagery, or reviews, keep restriction fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document online consultations or remote-service availability only when a listing source states it; use synthetic video, phone, chat, asynchronous, appointment-only, localized, missing, conflicting, and recently-changed records to preserve the exact source claim and observation time separately, avoid inferring remote availability from a website or category alone, keep service-mode fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document price ranges, average checks, or starting-price claims only when a listing source states them; use synthetic exact-range, from-price, average-check, category-specific, localized-currency, missing, conflicting, and recently-changed records to preserve the exact source wording, explicit currency, and observation time separately, avoid estimating affordability or converting currencies silently, keep price fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document stated service duration, preparation time, or expected wait only when a listing source provides it; use synthetic exact-duration, range, queue-dependent, appointment-specific, delivery-only, localized-unit, missing, conflicting, and recently-changed records to preserve the exact source wording and observation time separately, avoid predicting live wait from static text, keep timing fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document entrance, floor, intercom, or landmark instructions only when a listing source states them; use synthetic street-entrance, courtyard, floor-suite, intercom, accessible-entrance, temporary-route, missing, conflicting, and recently-changed records to preserve the exact source wording and observation time separately, avoid inferring access from map geometry or photos, keep navigation fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document temporary relocation and return-to-original-address claims only when a listing source states them; use synthetic moved-temporarily, reopening-date, shared-premises, old-address-still-active, missing-date, conflicting, recently-changed, and permanent-move records to preserve exact source wording and observation time separately, avoid predicting a return date, keep relocation fields out of identity and deduplication keys, retain both addresses with provenance, and mark uncertainty explicitly.

- Document parking availability, fees, validation, or vehicle restrictions only when a listing source states them; use synthetic free, paid, validated, customer-only, height-limited, time-limited, unavailable, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring parking from map imagery, keep parking fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document loyalty programs, membership discounts, cashback, or stamp-card claims only when a listing source states them; use synthetic free-membership, paid-tier, app-required, limited-time, branch-specific, discontinued, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid calculating savings or inferring eligibility, keep loyalty fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document accepted insurance plans or reimbursement claims only when a listing source states them; use synthetic named-plan, public-program, reimbursement-only, referral-required, branch-specific, expired, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring coverage or eligibility, keep insurance fields out of identity and deduplication keys, avoid storing patient information, and mark uncertainty explicitly.

- Document deposits, prepayment, cancellation fees, or refundable-hold requirements only when a listing source states them; use synthetic fixed-deposit, percentage, refundable, nonrefundable, appointment-only, recently-waived, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid calculating totals or inferring terms, keep payment-policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document hearing-assistance, sign-language, captioning, or other communication-accessibility claims only when a listing source states them; use synthetic hearing-loop, interpreter-by-request, captioned-service, text-contact, appointment-required, unavailable, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring accessibility from category or photos, keep these fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document service guarantees, warranties, free-redo, or satisfaction claims only when a listing source states them; use synthetic time-limited, product-only, service-only, conditional, branch-specific, discontinued, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid evaluating enforceability or inferring coverage, keep guarantee fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document air conditioning, outdoor seating, private rooms, or similar venue-amenity claims only when a listing source states them; use synthetic available, seasonal, reservation-only, shared-space, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring amenities from photos or reviews, keep amenity fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document smoking, vaping, smoke-free, or designated-area policies only when a listing source states them; use synthetic fully-smoke-free, outdoor-only, designated-room, event-specific, age-restricted, temporarily-changed, conflicting, and recently-updated records to preserve exact source wording and observation time separately, avoid inferring policy from category, photos, or reviews, keep policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document pet-friendly, service-animal, restricted-area, or no-pets policies only when a listing source states them; use synthetic pets-allowed, outdoor-only, carrier-required, size-limited, service-animals-only, temporary-restriction, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring policy from category, photos, or reviews, keep policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document gift-card, voucher, certificate, or stored-value claims only when a listing source states them; use synthetic available, digital-only, physical-only, branch-limited, expiry-stated, temporarily-unavailable, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring redemption terms or monetary value, keep offer fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document dress-code, footwear, protective-equipment, or other visitor-attire requirements only when a listing source states them; use synthetic formal, casual, protective-gear, venue-supplied, event-specific, temporarily-relaxed, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring requirements from category, photos, or reviews, keep policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document reservation, cancellation, no-show, or advance-booking policies only when a listing source states them; use synthetic walk-in, reservation-required, deposit-backed, free-cancellation, deadline-limited, no-show-fee, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring enforceability or calculating fees, keep policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document high chairs, changing tables, play areas, stroller access, or other child-friendly facility claims only when a listing source states them; use synthetic available, age-limited, reservation-only, temporarily-unavailable, branch-specific, seasonal, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring suitability or safety from category, photos, or reviews, keep facility fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document delivery, pickup, curbside, or takeaway availability only when a listing source states it; use synthetic delivery-only, pickup-only, both, area-limited, minimum-order-stated, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring coverage, price, or timing, keep fulfillment fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document waitlist, virtual-queue, walk-in, or callback-queue policies only when a listing source states them; use synthetic no-waitlist, in-person-only, app-required, callback-available, capacity-limited, temporarily-disabled, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid predicting wait times or inferring priority, keep queue fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document quiet-hour, low-sensory, reduced-lighting, or similar visitor-accommodation claims only when a listing source states them; use synthetic scheduled, request-only, room-specific, event-specific, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring medical suitability, accessibility, or noise levels from category, photos, or reviews, keep accommodation fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document electric-vehicle charging, bicycle charging, or other customer charging-station claims only when a listing source states them; use synthetic available, connector-limited, customer-only, paid, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring compatibility, price, power, or availability from category, photos, or reviews, keep charging fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document public-holiday, seasonal, event-day, or one-off opening-hours exceptions only when a listing source states them; use synthetic holiday-closed, shortened-hours, extended-hours, appointment-only, date-range, recurring-season, conflicting, and recently-changed records to preserve exact source wording, effective dates, and observation time separately, avoid extrapolating future schedules or replacing canonical weekly hours, keep exception fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document coat-check, cloakroom, storage-locker, or luggage-storage claims only when a listing source states them; use synthetic available, staffed-only, paid, size-limited, event-specific, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring security, liability, capacity, or price from category, photos, or reviews, keep storage fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document security-screening, bag-check, prohibited-item, or visitor-identification requirements only when a listing source states them; use synthetic screening-required, bag-size-limited, item-prohibited, ID-required, event-specific, temporarily-relaxed, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid evaluating legality or inferring restrictions from category, photos, or reviews, keep policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document bicycle-parking, rack, indoor-storage, or guarded-cycle-parking claims only when a listing source states them; use synthetic rack-available, indoor-only, guarded, paid, customer-only, capacity-limited, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring security, capacity, price, or accessibility from category, photos, or reviews, keep bicycle-parking fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document customer power-outlet, charging-socket, or workspace-power claims only when a listing source states them; use synthetic available, table-specific, shared-only, paid, adapter-required, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring voltage, compatibility, safety, capacity, or accessibility from category, photos, or reviews, keep power-access fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document accepted payment-method claims only when a listing source states them; use synthetic cash-only, card-only, cashless, QR-payment, mobile-wallet, invoice, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring brands, fees, currencies, eligibility, or transaction success from category, photos, or reviews, keep payment fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document drinking-water, bottle-refill, water-fountain, or customer-water claims only when a listing source states them; use synthetic free, paid, tap-only, filtered, bottle-refill-only, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring potability, filtration, temperature, accessibility, or health suitability from category, photos, or reviews, keep water-service fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document valet-parking, parking-attendant, key-handover, or vehicle-retrieval claims only when a listing source states them; use synthetic available, event-only, paid, reservation-required, key-handover, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring security, liability, capacity, price, or accessibility from category, photos, or reviews, keep valet fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document shower, changing-room, locker-room, or towel-service claims only when a listing source states them; use synthetic shower-only, changing-room-only, lockers-available, towels-paid, customer-only, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring hygiene, privacy, security, capacity, price, or accessibility from category, photos, or reviews, keep facility fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document spoken-language, multilingual-service, interpretation, or sign-language-support claims only when a listing source states them; use synthetic one-language, multiple-languages, appointment-only, interpreter-available, sign-language, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording and observation time separately, avoid inferring staff identity, nationality, fluency, accessibility, or service quality from names, category, photos, or reviews, keep language fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document minimum-age, adult-only, child-entry, guardian, or event-specific age claims only when a listing source states them; use synthetic unrestricted, minimum-age, adult-only, guardian-required, time-window, event-specific, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, effective context, and observation time separately, avoid inferring legality, identity, suitability, or family-friendliness from category, photos, or reviews, keep age-policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document admission-price, entry-fee, ticket, day-pass, or membership-required claims only when a listing source states them; use synthetic free-entry, fixed-fee, price-range, day-pass, membership-only, reservation-bundled, temporarily-waived, branch-specific, conflicting, and recently-changed records to preserve exact source wording, currency context, effective conditions, and observation time separately, avoid inferring taxes, eligibility, availability, or total cost from category, photos, or reviews, keep admission fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document booking-deposit, cancellation, refund, no-show, or rescheduling claims only when a listing source states them; use synthetic no-deposit, refundable-deposit, nonrefundable-deposit, cancellation-window, no-show-fee, one-time-reschedule, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, currency context, effective conditions, and observation time separately, avoid inferring enforceability, eligibility, exceptions, or final cost from category, photos, or reviews, keep policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document cover-charge, service-fee, minimum-spend, mandatory-gratuity, or tax-inclusion claims only when a listing source states them; use synthetic no-fee, fixed-cover, percentage-service, minimum-spend, mandatory-gratuity, tax-included, event-specific, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, currency context, effective conditions, and observation time separately, avoid inferring legality, optionality, exemptions, or final cost from category, photos, or reviews, keep fee fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document parking height, vehicle-size, motorcycle, oversized-vehicle, or access-gate restrictions only when a listing source states them; use synthetic no-limit-stated, height-limit, length-limit, motorcycle-only, oversized-prohibited, permit-required, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, units, effective conditions, and observation time separately, avoid inferring compatibility, security, capacity, price, or accessibility from category, photos, or reviews, keep restriction fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document reservation channels such as phone, website, app, messaging, in-person, or walk-in-only service only when a listing source states them; use synthetic phone-only, website-only, app-required, messaging-allowed, in-person-only, walk-in-only, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, channel target, effective conditions, and observation time separately, avoid contacting channels or inferring availability, priority, fees, or confirmation from category, photos, or reviews, keep reservation-channel fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document maximum occupancy, party-size, group-size, seating-capacity, or per-booking-limit claims only when a listing source states them; use synthetic fixed-capacity, range, room-specific, event-specific, reservation-only, temporarily-reduced, branch-specific, conflicting, and recently-changed records to preserve exact source wording, units, effective conditions, and observation time separately, avoid inferring legal occupancy, availability, safety, accessibility, or suitability from category, photos, or reviews, keep capacity fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document private-room, meeting-room, party-room, event-space, or exclusive-use claims only when a listing source states them; use synthetic available, capacity-stated, reservation-required, paid, minimum-spend, event-only, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, effective conditions, and observation time separately, avoid inferring privacy, sound isolation, accessibility, equipment, availability, or total cost from category, photos, or reviews, keep room fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document dress-code, footwear, uniform, protective-clothing, or entry-attire requirements only when a listing source states them; use synthetic no-code-stated, formal, smart-casual, footwear-required, protective-clothing, event-specific, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, effective conditions, and observation time separately, avoid judging people or inferring enforcement, legality, suitability, identity, or accessibility from category, photos, or reviews, keep attire fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document equipment, gear, protective-item, towel, or accessory-rental claims only when a listing source states them; use synthetic included, paid-rental, deposit-required, size-limited, reservation-required, customer-only, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, currency context, effective conditions, and observation time separately, avoid inferring safety, quality, hygiene, fit, liability, availability, or total cost from category, photos, or reviews, keep rental fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document photography, video-recording, tripod, flash, or commercial-filming policies only when a listing source states them; use synthetic allowed, personal-only, flash-prohibited, tripod-prohibited, permit-required, commercial-fee, event-specific, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, effective conditions, and observation time separately, avoid inferring legality, privacy, consent, enforcement, or suitability from category, photos, or reviews, keep recording-policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document allergen-information, dietary-option, gluten-free, halal, kosher, vegetarian, or vegan claims only when a listing source states them; use synthetic allergen-list-available, option-available, dedicated-menu, preparation-area-shared, certification-stated, request-only, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, certification context, effective conditions, and observation time separately, avoid inferring medical safety, absence of cross-contact, religious compliance, certification validity, or suitability from category, photos, or reviews, keep dietary fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document lost-and-found, item-retention, pickup, identification, and disposal policies only when a listing source states them; use synthetic desk-available, contact-channel-stated, short-retention, long-retention, proof-required, fee-stated, branch-specific, temporarily-changed, conflicting, and recently-changed records to preserve exact source wording, effective conditions, and observation time separately, avoid inferring custody, liability, item availability, identity requirements, or recovery likelihood from category, photos, or reviews, keep policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document public Wi-Fi, guest-network, internet-access, login, time-limit, and fee claims only when a listing source states them; use synthetic free-access, paid-access, customer-only, registration-required, time-limited, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, effective conditions, and observation time separately, avoid inferring speed, security, privacy, reliability, coverage, or suitability from category, photos, or reviews, keep connectivity fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document mobile-network, cellular-signal, carrier, indoor-coverage, and emergency-calling claims only when a listing source states them; use synthetic carrier-stated, strong-signal, weak-signal, outdoor-only, basement-unavailable, emergency-only, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, effective conditions, and observation time separately, avoid inferring coverage, speed, reliability, safety, carrier support, or suitability from category, photos, reviews, or public Wi-Fi, keep connectivity fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document hearing-loop, sign-language, captioning, assistive-listening, or other hearing-accessibility claims only when a listing source states them; use synthetic permanent-loop, portable-device, request-required, interpreter-available, captioned-event, temporarily-unavailable, branch-specific, event-specific, conflicting, and recently-changed records to preserve exact source wording, effective conditions, and observation time separately, avoid inferring accessibility, staff capability, compatibility, availability, or suitability from category, photos, or reviews, keep accessibility fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document wheelchair, stroller, walker, or other mobility-aid rental and loan claims only when a listing source states them; use synthetic free-loan, paid-rental, deposit-required, reservation-required, limited-quantity, temporarily-unavailable, branch-specific, event-specific, conflicting, and recently-changed records to preserve exact source wording, eligibility, effective conditions, and observation time separately, avoid inferring availability, fit, safety, maintenance, accessibility, or suitability from category, photos, or reviews, keep mobility-aid fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document Braille signage, tactile labels, raised lettering, or Braille-menu claims only when a listing source states them; use synthetic entrance-signage, elevator-controls, room-labels, menu-available, request-required, partial-coverage, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, coverage, effective conditions, and observation time separately, avoid inferring accessibility, language, standards compliance, readability, availability, or suitability from category, photos, or reviews, keep accessibility fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document accessible, reserved, permit-only, van-width, and time-limited parking claims only when a listing source states them; use synthetic designated-space, permit-required, paid-space, free-space, van-accessible, drop-off-only, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, eligibility, effective conditions, and observation time separately, avoid inferring legal compliance, availability, dimensions, enforcement, accessibility, or suitability from category, photos, maps, or reviews, keep parking fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document service-animal, guide-dog, assistance-animal, and relief-area policies only when a listing source states them; use synthetic service-animal-allowed, documentation-requested, designated-relief-area, limited-area, advance-notice, temporarily-changed, branch-specific, event-specific, conflicting, and recently-changed records to preserve exact source wording, jurisdiction context, effective conditions, and observation time separately, avoid inferring legality, disability, eligibility, animal status, accessibility, enforcement, or suitability from category, photos, or reviews, keep policy fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document wheelchair spaces, companion seating, transfer seats, reserved rows, and accessible-viewing claims only when a listing source states them; use synthetic wheelchair-space, companion-seat, transfer-seat, removable-seat, reservation-required, limited-quantity, temporarily-unavailable, event-specific, conflicting, and recently-changed records to preserve exact source wording, eligibility, effective conditions, and observation time separately, avoid inferring availability, dimensions, sightlines, comfort, accessibility, legal compliance, or suitability from category, photos, maps, or reviews, keep seating fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document lowered, seated-use, wheelchair-accessible, induction-loop-equipped, or alternative service-counter claims only when a listing source states them; use synthetic lowered-counter, seated-service, accessible-ticket-window, alternate-desk, request-required, temporarily-unavailable, branch-specific, event-specific, conflicting, and recently-changed records to preserve exact source wording, coverage, effective conditions, and observation time separately, avoid inferring dimensions, reachability, staff assistance, queue access, legal compliance, accessibility, or suitability from category, photos, maps, or reviews, keep counter fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document accessible-queue, priority-service, seated-waiting, virtual-queue, and staff-assistance claims only when a listing source states them; use synthetic priority-queue, seated-waiting, virtual-ticket, staff-assistance, request-required, eligibility-stated, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, eligibility, effective conditions, and observation time separately, avoid inferring wait time, disability, legal entitlement, availability, enforcement, accessibility, or suitability from category, photos, maps, or reviews, keep queue fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document sensory-friendly hours, quiet sessions, reduced-light periods, low-audio events, and sensory-room claims only when a listing source states them; use synthetic recurring-session, one-off-event, reservation-required, limited-capacity, reduced-light, reduced-audio, separate-room, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, schedule, eligibility, effective conditions, and observation time separately, avoid inferring clinical suitability, accessibility, staff training, guaranteed conditions, or availability from category, photos, maps, or reviews, keep sensory fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document lighting-level, reduced-light, bright-light, flicker-free, adjustable-light, or daylight claims only when a listing source states them; use synthetic normal-lighting, reduced-light-session, bright-task-light, adjustable-lighting, daylight-area, flicker-free-stated, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, schedule, effective conditions, and observation time separately, avoid inferring sensory suitability, accessibility, medical safety, brightness, flicker rate, or availability from category, photos, maps, or reviews, keep lighting fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document quiet-area, background-noise, amplified-sound, acoustic-treatment, or sound-level claims only when a listing source states them; use synthetic quiet-area, low-background-noise, amplified-event, hearing-assistance-zone, acoustic-treatment-stated, outdoor-noise, temporarily-changed, event-specific, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, schedule, effective conditions, and observation time separately, avoid inferring decibel levels, sensory suitability, accessibility, hearing safety, privacy, or availability from category, photos, maps, or reviews, keep acoustic fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document fragrance-free, scent-reduced, perfume-restricted, strong-odor, or chemical-sensitivity accommodation claims only when a listing source states them; use synthetic fragrance-free-policy, scent-reduced-session, perfume-request, cleaning-product-notice, strong-odor-warning, outdoor-only, temporarily-changed, event-specific, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, schedule, effective conditions, and observation time separately, avoid inferring medical safety, allergen absence, enforcement, sensory suitability, accessibility, or availability from category, photos, maps, or reviews, keep scent fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document elevator controls, button reach ranges, tactile markings, audible floor announcements, and door timing only when a listing source states them; use synthetic reachable-controls, high-controls, tactile-buttons, Braille-buttons, audible-announcements, visual-indicators, extended-door-time, key-operated-access, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, effective conditions, and observation time separately, avoid inferring wheelchair access, independent use, regulatory compliance, safety, or availability from elevator presence, photos, maps, or reviews, keep elevator-control fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document drinking-fountain, bottle-refill, potable-water, chilled-water, filtered-water, and accessibility claims only when a listing source states them; use synthetic drinking-fountain, bottle-filling-station, potable-water-stated, non-potable-warning, filtered-water-stated, accessible-height-stated, seasonal-shutdown, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, usage conditions, and observation time separately, avoid inferring water quality, safety, filtration performance, accessibility, cost, or availability from category, photos, maps, or reviews, keep water-facility fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document ventilation, air-filtration, outdoor-air, HEPA-filter, window-opening, and indoor-air-quality claims only when a listing source states them; use synthetic mechanical-ventilation, natural-ventilation, HEPA-stated, filtered-air-stated, operable-windows, outdoor-service-area, maintenance-outage, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, operating conditions, and observation time separately, avoid inferring infection control, allergen removal, medical safety, filtration efficiency, regulatory compliance, or availability from category, photos, maps, or reviews, keep air-quality fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document emergency-exit, evacuation-route, refuge-area, evacuation-chair, visual-alarm, audible-alarm, and assistance-plan claims only when a listing source states them; use synthetic marked-exit, step-free-route, refuge-area-stated, evacuation-chair-stated, visual-alarm-stated, audible-alarm-stated, staff-assistance-stated, temporary-route-change, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, applicable conditions, and observation time separately, avoid inferring emergency readiness, regulatory compliance, independent evacuation, staff availability, safety, or accessibility from category, photos, maps, or reviews, keep emergency fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document automatic-door, power-assisted-door, revolving-door, manual-door, opening-force, clear-width, and hold-open claims only when a listing source states them; use synthetic automatic-sliding, powered-swing, push-button-operated, manual-light-force, manual-heavy-force, revolving-only, alternate-accessible-door, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, entrance location, operating conditions, and observation time separately, avoid inferring step-free access, wheelchair access, independent use, regulatory compliance, safety, or availability from category, photos, maps, or reviews, keep door fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document entrance and interior door thresholds, lips, level changes, mats, and small ramps only when a listing source states them; use synthetic flush-threshold, stated-low-threshold, measured-threshold, raised-lip, loose-mat, fixed-mat, short-ramp, alternate-entrance, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, measurement basis, units, operating conditions, and observation time separately, avoid inferring wheelchair access, trip safety, regulatory compliance, independent use, or availability from category, photos, maps, or reviews, keep threshold fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document stair count, stair width, handrails, contrasting nosings, tactile warnings, landings, and alternate routes only when a listing source states them; use synthetic few-steps, full-flight, handrail-one-side, handrails-both-sides, contrasting-nosings, tactile-warning-stated, intermediate-landing, stair-free-alternate-route, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, measurement basis, units, route conditions, and observation time separately, avoid inferring accessibility, fall safety, regulatory compliance, independent use, or availability from category, photos, maps, or reviews, keep stair fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document fixed-ramp, portable-ramp, slope, rise, width, landing, handrail, edge-protection, and staff-deployment claims only when a listing source states them; use synthetic fixed-ramp, portable-ramp-on-request, measured-slope, stated-gentle-slope, narrow-ramp, level-landing, handrails-both-sides, no-edge-protection-stated, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, measurement basis, units, deployment conditions, and observation time separately, avoid inferring wheelchair access, independent use, load capacity, regulatory compliance, safety, or availability from category, photos, maps, or reviews, keep ramp fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document route-surface, paving, firmness, stability, slip-resistance, unevenness, gaps, longitudinal slope, and cross-slope claims only when a listing source states them; use synthetic smooth-paved, firm-stable, loose-gravel, grass, cobblestone, uneven-surface, stated-slip-resistant, measured-gradient, cross-slope-stated, temporarily-changed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, route segment, measurement basis, units, conditions, and observation time separately, avoid inferring wheelchair access, trip safety, weather performance, regulatory compliance, or availability from category, photos, maps, or reviews, keep surface fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document rest points, benches, leaning supports, resting intervals, shelter, and route-side seating only when a listing source states them; use synthetic bench-at-entrance, benches-along-route, leaning-support, sheltered-rest-area, stated-distance-between-seats, no-seating-stated, seasonal-seating, temporarily-removed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, route segment, quantity or interval basis, conditions, and observation time separately, avoid inferring accessibility, seat dimensions, load capacity, comfort, weather protection, or availability from category, photos, maps, or reviews, keep rest-point fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document curb cuts, dropped kerbs, street-crossing ramps, detectable warnings, gutter gaps, crossing islands, and signal assistance only when a listing source states them; use synthetic flush-curb-cut, steep-curb-ramp, tactile-warning-stated, gutter-gap, refuge-island, audible-signal, visual-signal, construction-detour, temporarily-blocked, branch-specific, conflicting, and recently-changed records to preserve exact source wording, crossing location, measurement basis, units, operating conditions, and observation time separately, avoid inferring route continuity, wheelchair access, crossing safety, regulatory compliance, or availability from category, photos, maps, or reviews, keep crossing fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document wayfinding signs, directional arrows, room numbering, high-contrast text, tactile maps, landmark instructions, and staff-assisted navigation only when a listing source states them; use synthetic directional-signs, high-contrast-signage, tactile-map-stated, large-print-directory, color-coded-route, landmark-directions, staff-guidance-on-request, temporarily-missing-sign, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, format, availability conditions, and observation time separately, avoid inferring accessibility, language coverage, independent navigation, staff availability, or regulatory compliance from category, photos, maps, or reviews, keep wayfinding fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document route continuity from parking, public-transport stops, taxi or drop-off points, and property boundaries to the relevant entrance only when a listing source states it; use synthetic parking-to-entrance, stop-to-entrance, dropoff-to-entrance, continuous-step-free-route, route-with-stairs, route-with-curb-gap, indoor-outdoor-transition, construction-detour, temporarily-blocked, branch-specific, conflicting, and recently-changed records to preserve exact source wording, route endpoints, segment conditions, and observation time separately, avoid inferring wheelchair access, crossing safety, independent travel, public-right-of-way conditions, or availability from category, photos, maps, or reviews, keep continuity fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document public-transport stop and boarding accessibility claims only when a listing source states them; use synthetic low-floor-service, boarding-ramp-stated, level-boarding, wheelchair-space-stated, driver-assistance, accessible-stop-platform, service-by-request, route-specific, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, stop or route scope, operating conditions, schedule context, and observation time separately, avoid inferring vehicle availability, independent boarding, staff assistance, regulatory compliance, route continuity, or current service from category, photos, maps, or reviews, keep transit-access fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document passenger loading zones, taxi or ride-hailing pickup points, accessible drop-off areas, curb height, transfer space, shelter, and time restrictions only when a listing source states them; use synthetic signed-loading-zone, curb-level-dropoff, raised-curb-dropoff, transfer-space-stated, sheltered-zone, booking-required, time-limited, temporarily-relocated, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, dimensions or restrictions, operating conditions, and observation time separately, avoid inferring wheelchair transfer, route continuity, staff assistance, parking rights, safety, or availability from category, photos, maps, or reviews, keep drop-off fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document adult changing tables, Changing Places-style facilities, hoists, height-adjustable benches, privacy screens, baby-changing tables, and access restrictions only when a listing source states them; use synthetic adult-changing-table, height-adjustable-bench, hoist-stated, privacy-screen-stated, baby-changing-only, key-required, staff-access-required, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, facility location, equipment scope, access conditions, and observation time separately, avoid inferring compatibility, load capacity, clinical safety, independent use, restroom accessibility, or availability from category, photos, maps, or reviews, keep changing-facility fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document entrance canopies, covered approaches, rain shelters, wind screens, and weather-exposure conditions only when a listing source states them; use synthetic full-canopy, partial-canopy, covered-dropoff, sheltered-queue, wind-screen-stated, no-cover-stated, seasonal-cover, temporarily-removed, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, coverage scope, operating conditions, and observation time separately, avoid inferring dryness, thermal comfort, route safety, accessibility, regulatory compliance, or availability from category, photos, maps, or reviews, keep shelter fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document hearing loops, induction-loop service counters, hearing-aid compatibility, visual queue displays, and staff communication assistance only when a listing source states them; use synthetic fixed-loop, portable-loop, loop-at-counter, hearing-aid-compatible-stated, visual-queue-display, written-communication-on-request, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, equipment scope, access conditions, and observation time separately, avoid inferring effectiveness, device compatibility, staff training, accessibility, regulatory compliance, or availability from category, photos, maps, or reviews, keep hearing-support fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document communication boards, pictogram menus, symbol-based instructions, easy-read materials, text-based assistance, and augmentative-communication support only when a listing source states them; use synthetic fixed-board, portable-board, pictogram-menu, easy-read-guide, text-chat-on-request, staff-assisted-use, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, format, language scope, access conditions, and observation time separately, avoid inferring compatibility, literacy level, staff training, accessibility, regulatory compliance, or availability from category, photos, maps, or reviews, keep communication-support fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document service-animal and assistance-animal access statements, relief areas, water provision, seating accommodations, and advance-contact requirements only when a listing source states them; use synthetic service-animal-welcome, assistance-animal-policy, relief-area-stated, water-available, designated-seating, advance-contact-required, temporary-restriction, branch-specific, conflicting, and recently-changed records to preserve exact source wording, jurisdictional context, location, access conditions, and observation time separately, avoid inferring legal status, certification requirements, animal suitability, staff training, accessibility, or availability from category, photos, maps, or reviews, keep animal-access fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document quiet rooms, low-stimulation spaces, sensory-break areas, reduced-noise hours, dimmable lighting, and advance-booking requirements only when a listing source states them; use synthetic dedicated-quiet-room, shared-break-space, reduced-noise-hours, dimmable-lighting-stated, booking-required, staff-access-required, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, schedule, environmental claims, access conditions, and observation time separately, avoid inferring clinical suitability, guaranteed quiet, sensory accessibility, staff training, regulatory compliance, or availability from category, photos, maps, or reviews, keep sensory-space fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document audible and visual alarms, emergency call points, evacuation chairs, refuge areas, assembly points, and assisted-evacuation procedures only when a listing source states them; use synthetic audible-alarm, flashing-alarm, combined-alarm, call-point-stated, evacuation-chair, refuge-area, named-assembly-point, assistance-on-request, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, activation or access conditions, and observation time separately, avoid inferring emergency readiness, device coverage, staff training, evacuation safety, regulatory compliance, or availability from category, photos, maps, or reviews, keep emergency-support fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document family restrooms, companion-care rooms, all-gender restrooms, child seats, adult assistance space, and access restrictions only when a listing source states them; use synthetic family-restroom, companion-care-room, all-gender-restroom, child-seat-stated, assistance-space-stated, key-required, staff-access-required, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, facility location, equipment scope, access conditions, and observation time separately, avoid inferring accessible dimensions, transfer suitability, privacy, safeguarding, regulatory compliance, or availability from category, photos, maps, or reviews, keep restroom fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document infant-feeding rooms, nursing or lactation spaces, privacy screens, seating, power outlets, sinks, refrigeration claims, and access restrictions only when a listing source states them; use synthetic dedicated-feeding-room, shared-family-room, privacy-screen, seating-stated, outlet-stated, sink-stated, refrigeration-stated, key-required, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, facility location, equipment scope, access conditions, and observation time separately, avoid inferring hygiene, food safety, privacy, clinical suitability, regulatory compliance, or availability from category, photos, maps, or reviews, keep feeding-room fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document ticket, payment, check-in, and queue kiosks, reachable controls, screen height, tactile keys, audio output, contactless operation, and staff-assisted alternatives only when a listing source states them; use synthetic payment-kiosk, ticket-machine, check-in-terminal, reachable-controls-stated, tactile-keys, audio-output, contactless-only, staff-alternative, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, device scope, payment or access conditions, and observation time separately, avoid inferring accessibility, payment acceptance, privacy, independent use, regulatory compliance, or availability from category, photos, maps, or reviews, keep kiosk fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document lockers, staffed coat checks, bag storage, reachable compartments, key or token systems, fees, size limits, and retrieval restrictions only when a listing source states them; use synthetic self-service-locker, staffed-coat-check, bag-storage, reachable-compartment-stated, key-required, token-required, fee-stated, time-limited, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, storage scope, access conditions, and observation time separately, avoid inferring security, insurance, accessibility, privacy, independent use, or availability from category, photos, maps, or reviews, keep storage fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document priority seating, companion seating, waiting-area layout, queue displays, called-number audio, seating reservations, and standing-only conditions only when a listing source states them; use synthetic priority-seating, companion-space, movable-chair, fixed-bench, visual-queue-display, audible-number-call, reservation-required, standing-only, temporarily-reconfigured, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, quantity or layout scope, access conditions, and observation time separately, avoid inferring seat dimensions, transfer suitability, guaranteed priority, staff enforcement, accessibility, or availability from category, photos, maps, or reviews, keep waiting-area fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document public charging outlets, USB ports, wireless charging pads, device lockers, fees, connector availability, and access restrictions only when a listing source states them; use synthetic mains-outlet, USB-A-port, USB-C-port, wireless-pad, charging-locker, fee-stated, customer-only, time-limited, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, connector or equipment scope, electrical or access conditions, and observation time separately, avoid inferring voltage safety, charging speed, device compatibility, accessibility, supervision, or availability from category, photos, maps, or reviews, keep charging fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document customer-service desks, help points, text or relay contact options, sign-language assistance, appointment requirements, and service hours only when a listing source states them; use synthetic staffed-desk, help-point, text-contact, relay-contact, sign-language-assistance, appointment-required, limited-hours, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, channel scope, language or access conditions, and observation time separately, avoid inferring response time, staff qualification, accessibility, guaranteed assistance, regulatory compliance, or availability from category, photos, maps, or reviews, keep support-contact fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document public telephones, courtesy phones, emergency-only phones, text telephones, relay access, charges, and calling restrictions only when a listing source states them; use synthetic public-phone, courtesy-phone, emergency-only, text-telephone, relay-supported, free-call, paid-call, local-calls-only, staff-access-required, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, device or service scope, calling conditions, and observation time separately, avoid inferring operability, accessibility, privacy, emergency response, regulatory compliance, or availability from category, photos, maps, or reviews, keep telephone fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document public computers, internet terminals, printing, scanning, copying, time limits, fees, and staff-assisted alternatives only when a listing source states them; use synthetic public-computer, internet-terminal, printing-service, scanning-service, copying-service, account-required, time-limited, fee-stated, staff-assisted, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, equipment or service scope, access conditions, and observation time separately, avoid inferring device security, network privacy, document confidentiality, accessibility, software availability, or operability from category, photos, maps, or reviews, keep workstation fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document parcel pickup, parcel drop-off, courier desks, self-service collection lockers, identity-check requirements, size limits, fees, and service hours only when a listing source states them; use synthetic staffed-pickup, staffed-drop-off, courier-desk, collection-locker, identity-check-stated, size-limit-stated, fee-stated, customer-only, limited-hours, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, service or carrier scope, access conditions, and observation time separately, avoid inferring carrier support, parcel security, identity requirements, accessibility, insurance, or availability from category, photos, maps, or reviews, keep parcel-service fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document reservations, appointments, waitlists, walk-in availability, booking channels, deposits, cancellation windows, and capacity limits only when a listing source states them; use synthetic reservation-accepted, appointment-required, walk-in-accepted, waitlist-only, phone-booking, online-booking, deposit-stated, cancellation-window, capacity-limited, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, service scope, booking conditions, and observation time separately, avoid inferring availability, guaranteed acceptance, refund terms, queue position, accessibility, or current capacity from category, photos, maps, or reviews, keep booking fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document returns desks, exchanges, warranty intake, repair reception, receipt requirements, return windows, fees, and appointment conditions only when a listing source states them; use synthetic returns-desk, exchange-service, warranty-intake, repair-reception, receipt-required, return-window-stated, fee-stated, appointment-required, purchase-location-only, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, product or service scope, eligibility conditions, and observation time separately, avoid inferring legal rights, refund approval, warranty coverage, repair quality, turnaround time, or availability from category, photos, maps, or reviews, keep after-sales fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document virtual queues, digital tickets, online check-in, remote arrival confirmation, estimated waits, notification channels, and expiry conditions only when a listing source states them; use synthetic virtual-queue, digital-ticket, online-check-in, arrival-confirmation, estimated-wait-stated, SMS-notification, app-notification, ticket-expiry, account-required, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, service scope, access conditions, and observation time separately, avoid inferring real-time capacity, guaranteed wait, notification delivery, priority, accessibility, or availability from category, photos, maps, or reviews, keep queue fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document memberships, subscriptions, day passes, trial access, renewal terms, cancellation conditions, joining fees, and guest access only when a listing source states them; use synthetic membership-plan, monthly-subscription, annual-subscription, day-pass, trial-access, joining-fee, auto-renewal-stated, cancellation-window, guest-pass, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, service scope, pricing or eligibility conditions, and observation time separately, avoid inferring total cost, automatic renewal, refund rights, transferability, guaranteed access, or availability from category, photos, maps, or reviews, keep membership fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document gift cards, vouchers, prepaid balances, promotional codes, purchase channels, expiry terms, fees, and redemption restrictions only when a listing source states them; use synthetic physical-gift-card, digital-voucher, prepaid-balance, promo-code, online-purchase, in-store-purchase, expiry-stated, fee-stated, branch-only-redemption, nonrefundable-stated, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, product scope, purchase or redemption conditions, and observation time separately, avoid inferring remaining value, transferability, refund rights, automatic expiry, fraud protection, or availability from category, photos, maps, or reviews, keep voucher fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document home delivery, same-day delivery, scheduled delivery, curbside pickup, collection windows, delivery zones, minimum orders, and fees only when a listing source states them; use synthetic home-delivery, same-day-delivery, scheduled-slot, curbside-pickup, collection-window, zone-limited, minimum-order, fee-stated, free-threshold-stated, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, product or service scope, geographic or timing conditions, and observation time separately, avoid inferring delivery speed, coverage, inventory, carrier quality, accessibility, or availability from category, photos, maps, or reviews, keep fulfillment fields out of identity and deduplication keys, and mark uncertainty explicitly.

- Document recycling drop-off, battery collection, electronic-waste take-back, clothing donation, accepted materials, quantity limits, fees, and service hours only when a listing source states them; use synthetic mixed-recycling, battery-collection, e-waste-take-back, clothing-donation, accepted-material-list, quantity-limit, fee-stated, customer-only, staffed-drop-off, temporarily-unavailable, branch-specific, conflicting, and recently-changed records to preserve exact source wording, location, material or service scope, access conditions, and observation time separately, avoid inferring environmental certification, hazardous-material handling, data destruction, donation destination, regulatory compliance, or availability from category, photos, maps, or reviews, keep recycling fields out of identity and deduplication keys, and mark uncertainty explicitly.

### Bicycle service evidence

Represent bicycle pumps, public repair stands, staffed repair desks, supported repair types, and any usage fee only when the source states them explicitly. Keep self-service tools distinct from commercial repair services, and avoid inferring availability from a nearby bike shop or generic cycling category.

### Family amenity evidence

Record baby-changing tables, nursing rooms, stroller parking, and stroller access only when the source explicitly describes the amenity and its branch-specific availability. Keep these facts separate from generic family-friendly labels, avoid inferring accessibility or supervision, and preserve stated restrictions, fees, and observation time.

### On-site assistance evidence

Record first-aid points, lost-and-found desks, and item-recovery contact procedures only when the source explicitly states the service for that branch. Keep emergency assistance distinct from medical care, avoid inferring staffed availability from venue size, and preserve stated hours, eligibility, fees, and temporary closures.

### Luggage storage evidence

Record staffed luggage storage, self-service lockers, accepted item sizes, access hours, and fees only when the source explicitly states them for the branch. Keep parcel lockers and coat checks as separate services, avoid inferring security or insurance, and preserve temporary closures and customer-only restrictions.

### Printing and copying evidence

Record document printing, photocopying, scanning, supported formats, page limits, and fees only when the source explicitly states the service for that location. Keep customer self-service equipment separate from staffed business services, and avoid inferring availability from a public computer or office-supply category.

### Financial terminal evidence

Record ATMs, cash-deposit machines, currency exchange, payment terminals, supported operations, access hours, and stated fees only from explicit branch evidence. Keep bank-operated and venue-operated machines distinct, avoid inferring card networks or cash availability, and preserve temporary outages and customer restrictions.

### Ticket-machine evidence

Record ticket machines, supported ticket types, accepted payment methods, operating hours, and stated fees only when the source explicitly describes the machine at that location. Keep transport, parking, queue, and event kiosks distinct, and avoid inferring live availability, change-making, or staffed assistance.

### Drinking-water evidence

Record drinking fountains, bottle-refill stations, water temperature options, access hours, and fees only when the source explicitly states them for that location. Keep free water, retail beverages, and staff-only dispensers distinct, and avoid inferring potability, filtration, accessibility, or live availability.

### Coat-check evidence

Record staffed coat checks, self-service cloakrooms, accepted item types, seasonal hours, fees, and claim-token requirements only when the source explicitly states them for the location. Keep luggage storage and lockers separate, and avoid inferring security, insurance, supervision, or current capacity.

### Wi-Fi evidence

Record public Wi-Fi, access conditions, login requirements, time limits, and stated fees only when the source explicitly describes the service for that location. Keep customer, guest, staff, and municipal networks distinct, and never collect passwords or infer security, speed, reliability, or current availability.

### Device-charging evidence

Record wall outlets, USB ports, cable loans, charging lockers, and power-bank rental only when the source explicitly states the service for that location. Keep free power, paid rental, and retail accessories distinct, and avoid inferring connector types, electrical safety, compatibility, security, or current availability.

## Evidence note — defibrillator availability

Record an automated external defibrillator (AED) only when a source explicitly states that one is available at the location. Keep public access, staff-only access, temporary unavailability, and unknown status distinct; do not infer readiness, maintenance, operating hours, training, or emergency-response capability, and keep AED fields out of identity and deduplication keys.

## Evidence note — pet water amenities

Record pet drinking-water stations or water bowls only when a source explicitly states that the amenity is provided at the location. Keep complimentary, paid, seasonal, request-only, and unavailable service distinct; do not infer cleanliness, refilling frequency, pet access rules, bowl material, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — mobility-equipment loans

Record wheelchair, mobility-scooter, walker, or other mobility-aid rental or loan only when a source explicitly states the service for that location. Keep complimentary, paid, deposit-required, reservation-only, staff-assisted, and unavailable states distinct; do not infer fit, safety, inventory, accessibility, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — sensory and quiet rooms

Record a sensory room, quiet room, low-stimulation area, or sensory-break space only when a source explicitly states that the facility exists at the location. Keep public, appointment-only, staff-assisted, age-limited, temporarily unavailable, and unknown access distinct; do not infer clinical suitability, supervision, equipment, privacy, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — assistive-listening systems

Record hearing loops, infrared or radio assistive-listening systems, receiver loans, or captioning devices only when a source explicitly states the service for that location. Keep installed, request-only, deposit-required, staff-assisted, temporarily unavailable, and unknown status distinct; do not infer compatibility, coverage, maintenance, privacy, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — service-animal relief areas

Record a service-animal relief area, waste station, or designated water point only when a source explicitly states that it is available at the location. Keep indoor, outdoor, access-restricted, request-only, temporarily unavailable, and unknown status distinct; do not infer cleanliness, accessibility, supplies, pet policy, maintenance, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — audio-description services

Record audio description, descriptive narration, or compatible receiver availability only when a source explicitly states the service for that location or event type. Keep scheduled, on-request, device-loan, app-based, language-specific, temporarily unavailable, and unknown status distinct; do not infer coverage, quality, compatibility, staffing, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — tactile signage and maps

Record tactile signs, raised-letter labels, Braille signage, or tactile maps only when a source explicitly states that the feature is present at the location. Keep permanent, portable, request-only, partial-area, temporarily unavailable, language-specific, and unknown status distinct; do not infer standards compliance, coverage, readability, maintenance, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — real-time captions

Record CART, live transcription, speech-to-text captions, or venue-provided real-time caption displays only when a source explicitly states the service for that location or event type. Keep scheduled, request-only, device-based, app-based, language-specific, temporarily unavailable, and unknown status distinct; do not infer accuracy, latency, staffing, privacy, compatibility, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — accessible parking

Record designated accessible parking bays, permit requirements, loading zones, or step-free routes from parking only when a source explicitly states them for the location. Keep public, customer-only, permit-controlled, paid, time-limited, temporarily unavailable, and unknown status distinct; do not infer dimensions, enforcement, surface condition, route safety, legal compliance, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — sign-language interpretation

Record sign-language interpreters, video remote interpreting, signed tours, or signed event sessions only when a source explicitly states the service for that location or event type. Keep scheduled, request-only, advance-booking, remote, language-specific, temporarily unavailable, and unknown status distinct; do not infer interpreter qualification, privacy, coverage, staffing, or current availability, and keep these fields out of identity and deduplication keys.

## Evidence note — wheelchair seating spaces

Record designated wheelchair seating, companion seating, transfer seats, or removable-seat areas only when a source explicitly states the arrangement for that location or event type. Keep permanent, reservation-only, staff-assisted, limited-view, temporarily unavailable, and unknown status distinct; do not infer dimensions, sightlines, route accessibility, safety, legal compliance, or current availability, and keep these fields out of identity and deduplication keys.

## Entrance clear-width evidence

When a source explicitly provides entrance accessibility details, record doorway clear width, threshold height, and automatic-door availability as separate evidence fields. Preserve whether each value was measured, stated by the venue, or reported by a third party, and keep the source timestamp. Do not infer legal compliance or wheelchair suitability from a single dimension or an accessibility label.

## Accessible service-counter evidence

Record service-counter height, knee clearance, and an available seated service option only when a source states them explicitly. Preserve whether each detail was measured, venue-provided, or third-party reported, along with the observation date. Keep these fields separate from entrance and restroom accessibility, and do not infer overall compliance from a single accessible counter.

## Elevator dimension evidence

Record elevator door clear width, cabin width and depth, control height, and stated capacity as separate fields only when a source provides them explicitly. Preserve whether each value was measured, venue-provided, or third-party reported, plus the observation date. Do not infer wheelchair usability or building-wide accessibility from the presence of an elevator or one favorable dimension.

## Stair accessibility evidence

Record step count, riser height, tread depth, handrail height, landing availability, and visual edge contrast only when a source states or measures them explicitly. Preserve the evidence type and observation date for each value, and keep stairs separate from ramp, lift, and entrance records. Do not infer overall route accessibility or regulatory compliance from one favorable stair feature.

## Door opening-force evidence

Record measured door opening force, closer timing, hold-open behavior, and test direction only when a source provides them explicitly. Preserve the measurement method, units, evidence type, and observation date, and keep these values separate from clear width, threshold, and automatic-door fields. Do not infer accessibility compliance or independent usability from one favorable force measurement.

## Curb-ramp evidence

Record curb-ramp running slope, cross slope, clear width, landing size, tactile warning, and obstruction status only when a source states or measures them explicitly. Preserve units, measurement method, evidence type, and observation date, and keep curb ramps separate from building ramps and entrances. Do not infer route continuity or regulatory compliance from a single favorable curb cut.

## Boarding-gap evidence

Record platform height, horizontal gap, vertical step, bridge-plate availability, and boarding-assistance requirements only when a source states or measures them explicitly. Preserve units, vehicle or platform context, evidence type, and observation date, and keep boarding details separate from station entrance accessibility. Do not infer step-free travel across an entire route from one favorable platform measurement.

## Accessible-shower evidence

Record shower entry type, threshold height, clear floor area, fixed or folding seat, grab-bar layout, control reach, and handheld shower availability only when a source states them explicitly. Preserve evidence type and observation date, and keep shower details separate from toilet and general room accessibility. Do not infer transfer safety or regulatory compliance from a single favorable feature.

## Accessible-pool evidence

Record pool-lift availability, lift capacity, transfer-wall details, sloped or zero-depth entry, handrail configuration, and aquatic-wheelchair availability only when a source states them explicitly. Preserve evidence type and observation date, and keep pool entry separate from changing-room, shower, and general venue accessibility. Do not infer safe independent use or regulatory compliance from one access feature.

## Accessible-playground evidence

Record step-free route, resilient surfacing, transfer platforms, supported swings, ground-level activities, sensory features, and accessible seating only when a source states them explicitly. Preserve evidence type and observation date, and keep playground access separate from nearby parking, toilets, and general park accessibility. Do not infer inclusive independent use from one accessible-looking play element.

## Accessible-bed evidence

Record bed height, clear transfer space at each side and the foot, under-bed clearance, adjustable features, and reachable controls only when a source states or measures them explicitly. Preserve units, evidence type, room category, and observation date, and keep bed details separate from bathroom and general room accessibility. Do not infer safe transfer or regulatory compliance from one favorable dimension.

## Service-animal relief evidence

Record a service-animal relief area only when a source explicitly describes or locates it. Capture route accessibility, surface, dimensions, waste-disposal facilities, lighting, operating hours, access restrictions, evidence type, and observation date separately; do not infer availability from a general pet-friendly policy or nearby landscaping. Keep unknown fields explicit and avoid claiming legal compliance from amenity presence alone.

## Changing Places toilet evidence

Use the label `Changing Places` only when a source explicitly confirms the facility or documents the required equipment. Record room location, step-free route, adult-sized changing bench, hoist type and coverage, clear transfer space, privacy provisions, opening hours, access method, evidence type, and observation date separately. Do not infer this designation from a standard accessible toilet or baby-changing table, and preserve unknown fields without claiming compliance.

## Wheelchair charging-point evidence

Record a wheelchair charging point only when a source explicitly describes a designated, publicly usable facility. Capture connector or outlet type, voltage where stated, reachable height, clear approach space, indoor or outdoor location, operating hours, access restrictions, evidence type, and observation date separately. Do not infer availability from a general wall outlet, and preserve unknown compatibility without claiming suitability for every mobility device.

## Accessible drinking-fountain evidence

Record an accessible drinking fountain only when a source explicitly describes or measures the unit. Capture spout height, knee and toe clearance, clear approach space, operating force, reachable controls, bottle-filler availability, route accessibility, evidence type, and observation date separately. Do not infer accessibility from the presence of a standard fountain, and preserve unknown dimensions without claiming compliance.

## Accessible ticket-machine audio evidence

Record accessible audio guidance for a ticket or payment machine only when a source explicitly describes the feature or a verified observation confirms it. Capture headphone or speaker output, connector type and location, volume control, tactile activation, screen-reader synchronization, supported languages, operating hours, evidence type, and observation date separately. Do not infer accessibility from audible alerts alone, and preserve unknown privacy or compatibility details.

## Service-counter hearing-loop evidence

Record a hearing loop at a service counter only when a source explicitly confirms the system or a verified observation identifies the standard loop symbol and working equipment. Capture counter location, fixed or portable type, test status, staff availability, operating hours, evidence type, and observation date separately. Do not infer coverage from a generic accessibility claim, and keep unknown maintenance or compatibility details explicit.

## Quiet-room evidence

Record a quiet or sensory-rest room only when a source explicitly describes a designated space. Capture location, step-free route, booking or access rules, occupancy, lighting and sound controls, seating, supervision requirements, operating hours, evidence type, and observation date separately. Do not infer availability from a generally quiet area, prayer room, or first-aid room, and preserve unknown suitability details.

## Accessible-locker evidence

Record an accessible locker only when a source explicitly describes or measures the unit. Capture control and handle height, operating force, clear floor space, knee clearance where applicable, key or digital access method, aisle width, location, evidence type, and observation date separately. Do not infer accessibility from a lower locker alone, and preserve unknown reach, privacy, and assistance requirements.

## Wheelchair-scale evidence

Record a wheelchair-accessible scale only when a source explicitly describes or measures the equipment. Capture platform dimensions, weight capacity, flush or ramped approach, display and control height, unit precision, location, assistance requirements, evidence type, and observation date separately. Do not infer accessibility from a standard floor scale, and preserve unknown calibration or compatibility details without claiming clinical suitability.

## Accessible shower-seat controls

Record shower-seat controls only when a source explicitly describes or measures the feature. Capture seat type and height, folding force, reachable latch or support controls, clear transfer space, grab-rail relationship, weight capacity where stated, evidence type, and observation date separately. Do not infer independent usability from the presence of a seat alone, and preserve unknown maintenance or assistance requirements.

## Accessible pool-lift controls

Record pool-lift controls only when a source explicitly describes or verifies the equipment. Capture control location and height, operating force, independent operation from deck and water, seat and restraint details, transfer space, weight capacity, staff-assistance rules, evidence type, and observation date separately. Do not infer usability from the presence of a lift alone, and preserve unknown maintenance or availability status.

## Accessible vending-machine evidence

Record an accessible vending machine only when a source explicitly describes or measures the unit. Capture product-selection and payment-control height, display readability, tactile or audio guidance, operating force, clear floor space, delivery-slot reach, payment methods, evidence type, and observation date separately. Do not infer accessibility from contactless payment alone, and preserve unknown stock or assistance requirements.

## Accessible-intercom evidence

Record an accessible entrance intercom only when a source explicitly describes or measures the unit. Capture control height, tactile markings, visual and audible call status, two-way communication, camera or privacy behavior, clear approach space, operating hours, evidence type, and observation date separately. Do not infer accessibility from the presence of a call button alone, and preserve unknown assistance procedures.

## Accessible checkout-counter evidence

Record an accessible checkout or payment counter only when a source explicitly describes it. Capture counter height, clear knee space, approach width, reachable payment terminal and receipt controls, queue route, staff-assistance conditions, evidence type, and observation date separately. Do not infer accessibility from a generic service desk, self-checkout icon, category, photo, or review, and preserve unknown fields without claiming compliance.

## Platform-gap evidence

Record a boarding platform gap or step only when a source explicitly describes the measured or stated condition. Capture transport mode, stop or platform location, horizontal gap, vertical step, boarding-aid availability, operating conditions, evidence type, and observation date separately. Do not infer level boarding from vehicle type, route category, accessibility icons, photos, or reviews, and preserve unknown or variable measurements without claiming compliance.

## Boarding-ramp slope evidence

Record a boarding-ramp slope only when a source explicitly states a measurement or documents the deployed ramp and operating conditions. Capture transport mode, stop or entrance location, slope or rise and run, ramp type, clear width, edge protection, assistance requirements, evidence type, and observation date separately. Do not infer usability from an accessibility icon, vehicle type, generic ramp mention, photo, or review, and preserve unknown or variable conditions without claiming compliance.

## Curb-drainage evidence

Record drainage conditions at a curb crossing only when a source explicitly describes the gutter, channel, grate, ponding, or other obstruction. Capture crossing location, drainage feature, opening dimensions where stated, surface condition, clear route width, evidence type, weather context, and observation date separately. Do not infer safety from curb-ramp presence, category, map imagery, photos, or reviews, and preserve unknown or seasonal conditions without claiming compliance.

## Tactile warning-surface contrast evidence

Record visual or tactile contrast for a detectable warning surface only when a source explicitly describes the colors, luminance relationship, texture, or measured contrast. Capture warning type, location, adjacent surface, stated contrast method, lighting conditions, evidence type, and observation date separately. Do not infer contrast from category, accessibility icons, edited photos, maps, or reviews, and preserve unknown or variable conditions without claiming compliance.

## Snow-clearance evidence

Record snow or ice clearance only when a source explicitly describes the maintained route, responsible operator, service frequency, or recent observed condition. Capture entrance or path location, treatment method, operating window, weather context, evidence type, observation date, and temporary restrictions separately. Do not infer winter accessibility from category, general maintenance claims, maps, photos, or reviews, and preserve seasonal or unknown conditions without claiming continuous availability.

## De-icing-material evidence

Record salt, grit, heated surfaces, or other de-icing treatment only when a source explicitly describes the material, method, route, or service condition. Capture entrance or path location, treatment type, application schedule, responsible operator, weather context, evidence type, observation date, and temporary restrictions separately. Do not infer winter safety or accessibility from category, general maintenance claims, maps, photos, or reviews, and preserve unknown effectiveness without claiming continuous availability.

# Testing Guide

## Scope

The current automated tests focus on parser behavior that can be verified without calling the real 2GIS API and without connecting to PostgreSQL.

Covered scenarios:

- demo mode respects the requested limit;
- generated `CompanyLead` objects serialize into dictionaries correctly;
- duplicate company IDs are removed during live collection;
- the live MVP rejects limits above 30 companies per run.

## Run Tests

From the repository root, with the dependencies in [`requirements.txt`](../requirements.txt) already installed in your local Python environment:

```bash
python3 -m unittest discover -s tests -v
```

For local reproduction of CI, prefer Python 3.12, the version configured by the [Tests workflow](../.github/workflows/tests.yml), and record the actual interpreter version (`python3 --version`) with the test result. A local pass on a different Python version is useful but does not establish the CI result for the same commit; see [CI notes](ci.md).

The test command itself needs no API key or database connection. Dependency installation is a separate setup step and may require network access.

Example output (the test count and names may change as coverage grows):

```text
test_company_lead_to_dict_contains_expected_fields ... ok
test_demo_mode_respects_limit ... ok
test_live_collection_removes_duplicate_company_ids ... ok
test_live_mode_rejects_limit_above_mvp_cap ... ok
```

Treat the run as successful only when discovery finds the expected tests, the test runner reports `OK`, and the command exits with status 0. An empty test run is not evidence that parser behavior passed.

## Why the Tests Are Offline

The four current tests are in [`tests/test_parser_2gis.py`](../tests/test_parser_2gis.py). The duplicate-ID test patches `requests.get` and stubs `_fetch_company_details`, asserting that the two unique records came from one mocked list request. It does not exercise the details endpoint, verify live API response formats, or cover deduplication across multiple pages. The limit test checks rejection above 30; the current tests do not test CSV export or database persistence.

The tests mock external API calls so that they are:

- reproducible;
- fast;
- safe for CI;
- independent of API keys;
- independent of network availability;
- free from rate-limit side effects.

## Future Test Coverage

Recommended next tests:

1. PostgreSQL integration test for inserting a new company;
2. PostgreSQL integration test for detecting an existing company;
3. enrichment-source persistence tests;
4. CSV export tests;
5. CLI argument validation for the collection path: accept positive limits from 1 to 30 and reject zero or negative values; currently `args.limit or config.default_limit` makes an explicit zero fall back to the default, and the CLI checks only the upper bound;
6. CLI action selection: invoke `--list-categories`, `--show-enrichment-queue` and `--add-contact` separately. The current CLI checks them in that order and exits on the first match; it does not reject mixed action flags. `--demo` only changes the collection path, so mock database access for the queue and contact commands;
7. malformed API response handling and pagination: mock two nonempty pages with an overlapping company ID, followed by an empty page below the requested result limit; verify unique IDs and termination without real API requests. The current collector stops at the requested unique count or an empty page, but has no explicit page cap for indefinitely repeated nonempty pages; include bounded repeated-page handling as a future test;
8. retry and timeout behavior, including the details-request stage: the current collector retains the base record after an HTTP error, but a timeout is not handled by that fallback. Mock both outcomes and define the desired partial-result behavior without contacting the live API.

## Security

Tests must never contain real API keys, real company exports, private contact data, or production database credentials.

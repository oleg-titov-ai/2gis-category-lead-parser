# Useful SQL Queries

Run these read-only queries against the isolated database described in the [demo scenario](../docs/demo-scenario.md). The company and contact examples are limited to `source = 'demo'`; job summaries are not source-filtered because `parser_jobs` has no source column. Do not capture live contact values, private exports, or unrelated job records for the portfolio.

## Latest Jobs

```sql
SELECT *
FROM parser_jobs
ORDER BY started_at DESC
LIMIT 20;
```

## Companies by City and Category

```sql
SELECT
    name,
    city,
    category,
    address,
    phone,
    website,
    rating,
    reviews_count
FROM companies
WHERE source = 'demo'
  AND city = 'Москва'
  AND category = 'Металлообработка'
ORDER BY created_at DESC;
```

## Contacts

```sql
SELECT
    c.name,
    cc.contact_type,
    cc.value,
    cc.source_url,
    cc.is_verified
FROM company_contacts cc
JOIN companies c ON c.id = cc.company_id
WHERE c.source = 'demo'
ORDER BY cc.created_at DESC;
```

## Job Summary

```sql
SELECT
    city,
    category,
    limit_requested,
    status,
    found_count,
    new_count,
    duplicate_count,
    enriched_count,
    started_at,
    finished_at
FROM parser_jobs
ORDER BY started_at DESC
LIMIT 10;
```

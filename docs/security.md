# Security Rules

## Never Commit

- `.env` files;
- real API keys;
- cookies;
- session files;
- private headers;
- production exports;
- real lead CSV files;
- database dumps;
- screenshots with private data.

## Safe Placeholders

```text
DEMO_DGIS_API_KEY
DEMO_COMPANY_ID
DEMO_PHONE
DEMO_EMAIL
CHANGE_ME_LOCALLY
```

## Local Check Before Push

```bash
git status
git diff --cached
```

Before publishing a synthetic export, inspect the CSV as plain text and compare its full header with the [exporter](../src/exporter.py). Check for unintended columns, local paths, internal IDs, and private contact data. The current exporter does not include dedicated source-ID or provenance columns; record the synthetic collection command, reviewed source commit, and intended demo source separately so readers can trace the file without exposing internal lookup metadata. Verify the documented column set stays stable and that any published URLs point only to intended public pages without private endpoints or query tokens.

Use neutral export filenames that do not contain client names, account names, or local usernames.

## Secret Search

```bash
grep -RniE "token|secret|password|api_key|api_secret|cookie|session|authorization|bearer|chat_id|user_id|webhook" . \
  --exclude-dir=.git \
  --exclude=.env.example
```

## If a Secret Was Committed

1. Revoke or rotate it.
2. Remove it from code.
3. Review Git history before making the repository public.

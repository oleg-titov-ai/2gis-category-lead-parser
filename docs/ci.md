# Continuous Integration

The repository uses GitHub Actions to run automated tests on pushes to `main` and on pull requests targeting `main`. The checked-in trigger has no path filter, so a documentation-only push to `main` also qualifies for the workflow; check the result for that specific revision rather than citing a previous run.

## Workflow

The [Tests workflow](../.github/workflows/tests.yml) runs the `unit-tests` job on `ubuntu-latest`. It performs these steps:

1. checks out the repository;
2. installs Python 3.12;
3. restores the pip cache when available (dependency installation still runs; this is not a frozen environment);
4. upgrades pip and installs dependencies from `requirements.txt`;
5. runs the unit test suite.

## Test Command

```bash
python -m unittest discover -s tests -v
```

The repository's `make test` target runs the same discovery command with `python3`. For comparison with CI, ensure both commands resolve to the intended Python 3.12 environment and record the actual interpreter version; a successful local run is not a recorded GitHub Actions result.

## Why CI Matters

Continuous integration helps detect regressions before changes are merged. A successful run demonstrates the current offline unit-test scope on the configured Python runner, not live API or PostgreSQL integration. Dependency installation may use the network; the test suite itself uses demo fixtures and mocked API calls. Review the Actions result for the exact commit before reporting CI as passed. If a job fails, distinguish checkout, interpreter setup, or dependency-installation failures from a failed unit-test assertion; when the test step never ran, record the test result as unverified. The job summary alone is not evidence that tests executed.

## Current Coverage

The workflow currently validates:

- demo-mode limits;
- company serialization;
- duplicate company ID handling;
- live-mode limit validation.

## Future Improvements

- PostgreSQL service container for integration tests;
- code coverage report;
- linting and formatting checks;
- dependency vulnerability scanning;
- test matrix for multiple Python versions.

## Submission

This is a new submission of harbouR 1.0.0.

## Test environments

* Ubuntu 26.04.1, x86_64, R 4.6.2: full `R CMD build` and
  `R CMD check --as-cran`, 16 December 2026 UTC, including examples,
  tests, vignette rebuilding and PDF/HTML manuals. All suggested packages
  were available.
* The full test coverage run with `NOT_CRAN=true` passed: 97.52% coverage.
  Spelling was also checked directly against the source with no findings.

## R CMD check results

0 errors | 0 warnings | 1 note

* New submission.

The earlier unpublished-DOI and API-rate-limit URL findings are absent from
this check. The reserved DOI remains plain text in the README.

## Notes

* Examples that need a SeaTable server and an API token are wrapped in
  `\dontrun{}`, because they need credentials and many of them would
  change that base. Each such block starts with a comment saying so.
  Offline examples, ordinary tests and vignettes use the bundled
  synthetic `.dtable` fixture or mocked HTTP responses and run on CRAN.
* CRAN tests, examples and vignettes require no external server. Tests that
  open a local socket skip on CRAN. Live integration tests run only outside
  CRAN when `HARBOUR_TEST_SERVER` and `HARBOUR_TEST_TOKEN` name a
  disposable test base.
* SeaTable is a trademark of SeaTable GmbH. This package is independent
  and unofficial, and is not affiliated with or endorsed by that
  company; the Description says so.

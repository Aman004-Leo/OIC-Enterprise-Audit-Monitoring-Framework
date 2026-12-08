# Testing and verification

## Evidence status

The two supplied expected-result images were generated as illustrations earlier in the portfolio preparation. They are not actual OIC run screenshots. The images are explicitly labeled as simulated, and the email and instance identifiers have been redacted.

| Test | Scenario | Expected behavior | Actual verification |
| --- | --- | --- | --- |
| AUDIT_TC_001 | Single failed record | Return one matching record with failure metadata | Simulated; not verified |
| AUDIT_TC_002 | Multiple failed records | Return two separate records without overwriting | Simulated; not verified |
| AUDIT_TC_003 | Earlier actual audit request | Return matching integration and available error details | HTTP 200 observed, but returned integration did not match request and failure fields were empty |
| AUDIT_TC_004 | No matching failures | Empty records array or documented no-results outcome | Not tested in supplied evidence |
| AUDIT_TC_005 | Error-detail invocation fault | Log and rethrow to higher handler | Configured workflow visible; runtime not verified |

## Simulated expected results

### AUDIT_TC_001 — Single failure

![Simulated single-record expected result](simulated-results/01_single_failure_simulated.webp)

Illustrative ERP error code 500. The intended audit HTTP status is 200, separate from the underlying monitored failure.

### AUDIT_TC_002 — Multiple failures

![Simulated multiple-record expected result](simulated-results/02_multiple_failures_simulated.webp)

Illustrative ERP 500 and HCM 404 records. Treat these as independent synthetic fixture scenarios, not results from one fixed dataset (the date ranges overlap). Generated image formatting may contain errors; use the valid JSON fixtures in [API examples](../api-payloads/README.md).

## Verification notes

The earlier actual response completed at HTTP 200 but returned a different integration and blank failureDate, errorCode and errorDetails. This does not establish correct filtering or error mapping. The actual screenshot is not published. There are no verified passed functional cases in the supplied testing set.

Further verification in an authorized environment should compare the requested integration with monitoring records, check each available failure field, confirm multiple-record accumulation, and exercise the configured rethrow path. No confidential runtime payloads, credentials or identifiers are required for this portfolio.

[Download the test case matrix (CSV)](test-cases.csv).

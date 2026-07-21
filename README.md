# SAP Job Scheduling Service OpenAPI Validation Findings

This repository contains two OpenAPI 3.0.3 specifications for the SAP Job Scheduling Service REST API.

## Files

| File | Purpose |
| --- | --- |
| `sap-btpjss-admin-v1.json` | Original specification with OpenAPI validation issues. |
| `sap-btpjss-admin-v1-updated.json` | Corrected specification. |

## Key Differences

- Replaces the ambiguous `/jobs/{name}` path with `/jobs/by-name/{name}`.
- Simplifies global security to `OAuth2ClientCredentials` without the undefined `Viewer` scope.
- Removes the `JWTAuth` and `BearerAuth` security schemes.
- Fixes nullable schema branches, required request-example properties, and invalid date-time and UUID examples.

## Validation

The original definition has five errors and seventeen warnings when validated with Redocly CLI. The corrected definition is valid with one remaining non-blocking path-overlap warning involving `/jobs/by-name/{name}` and `/jobs/{jobId}/schedules`.

```powershell
npx --yes @redocly/cli lint .\sap-btpjss-admin-v1.json
npx --yes @redocly/cli lint .\sap-btpjss-admin-v1-updated.json
```
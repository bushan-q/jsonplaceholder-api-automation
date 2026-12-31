# JSONPlaceholder | API Automation Practice

Postman and JavaScript assertion practice for the public [JSONPlaceholder](https://jsonplaceholder.typicode.com/) REST API.

**Tester:** Rushan · **Practice dates:** December 24–25, 2026 (KST)  
**Tools:** Postman, JavaScript, Collection Runner, environment variables.

## Practice coverage

- Manual GET, POST, PUT, PATCH and DELETE requests, including negative cases.
- HTTP status, response time and Content-Type checks.
- JSON field presence, data types and equality assertions.
- Array length, filtering and empty results.
- Dynamic comparison of request and response values.
- Request chaining: store post ID in the environment and reuse it in a subsequent GET.

## Recorded collection run

| Metric | Observed |
|---|---:|
| Requests listed | 7 |
| Tests | 22 |
| Passed | 22 |
| Failed | 0 |
| Errors | 0 |
| Iterations | 1 |
| Total duration | 3.284 s |
| Average response time | 299 ms |

The run summary showed 13 tests for GET post 1, 4 for GET user 3 posts, 4 for GET nonexistent user posts, and 1 for POST. PUT, PATCH and DELETE had no saved assertions in that run. This is not complete CRUD automation.

## Files and reproduction

- [Reconstructed Postman collection](collection.json)
- [Environment template](environment.json)
- [Practice notes and improvement plan](test-summary.md)

Import both JSON files, choose the JSONPlaceholder environment and run the **Recorded run reconstruction** folder in Collection Runner with one iteration. It contains seven requests and 22 named tests. The **Request chaining practice** folder is separate. The collection is reconstructed from the practice discussion and historical run screenshot, not the original export; this reconstructed version has not been executed against the live API. The demonstration request payload is representative.

JSONPlaceholder simulates POST, PUT, PATCH and DELETE responses but does not persist these mutations. Do not use a later GET to assert persistent deletion or creation. Response-time checks use a 2000 ms training threshold, not an official SLA.

## Three-step chaining practice — December 27, 2026

Observed Collection Runner sequence with user 7:

1. GET /users/7 — 200, 442 ms; save user_id.
2. GET /posts?userId=7 — 200, 151 ms; save first post_id (61).
3. GET /posts/61 — 200, 149 ms.

Recorded result: 3 requests, 2 passed assertions, 0 failed, 0 errors; 247 ms average, 1.348 s duration. The final request had no saved tests at the time of the screenshot. An earlier run failed with an empty request URL; after correcting/saving the requests, the chain completed. The tester enabled autosave.

To reproduce the expanded example, import collection.json and environment.json, select the environment and run **User to posts to post (three-step chain)** in order. Change target_user_id from 7 to 3 to exercise dynamic chaining without editing tests. This reconstructed folder includes 11 assertions (2 + 5 + 4), including extra coverage that was not present in the recorded run. It has not been executed against the live API. The earlier seven-request run and two-step example are preserved.

## Advanced API testing — December 29, 2026

The tester's Collection Runner recorded **27/27 passing checks** across six read-only requests, zero failed or skipped tests and zero execution errors (211 ms average response time; 2.261 s duration). Coverage includes cross-endpoint consistency, negative filtering, dynamic request chaining, unique IDs, `every()`, `map()`, `Set`, and JSON Schema validation.

- [Actual exported advanced collection](advanced-collection-2026-12-29.json)
- [Advanced environment template](advanced-environment.json)
- [Execution report and limitations](advanced-run-2026-12-29.md)

Import the new collection and environment, select **JSONPlaceholder 2.0**, and run the six requests in order for one iteration. Original request URLs and scripts were preserved; account-specific export metadata was removed. Static review confirmed 27 test blocks and valid JavaScript syntax. The published export has not been independently rerun against the live API. Earlier collections and results remain unchanged.

## Dynamic data and data-driven testing — December 30, 2026

Recorded **9/9 PASS** across three CSV iterations of the Data Driven POST request, zero errors, 413 ms average response time. The collection now contains nine populated requests and 40 named test blocks, including the earlier 27 GET assertions and five restored reusable-function checks. This is not a confirmed full-collection run.

- [Postman collection (sanitized export with restored GET)](advanced-collection-2026-12-30.json)
- [Environment template](dynamic-environment-template.json)
- [CSV test data](post_test_data.csv)
- [Run report, reproduction and limitations](advanced-run-2026-12-30.md)

Run the CSV request separately with three iterations. The unsaved GET placeholder was restored from the tester's code in the practice discussion; the other eight request scripts are unchanged. The restored request has been syntax-checked, not run against the live API. See the report for the exact scope of the export.

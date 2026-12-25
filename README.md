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

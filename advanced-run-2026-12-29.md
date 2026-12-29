# Advanced API Testing — December 29, 2026 (KST)

**Tester:** Rushan  
**Target:** JSONPlaceholder public training API  
**Tools:** Postman, JavaScript, Collection Runner

## Execution evidence

The tester's Collection Runner screenshot (19:24:39 KST) shows one iteration using JSONPlaceholder 2.0.

| Metric | Observed |
|---|---:|
| Requests in exported collection | 6 |
| Named tests | 27 |
| Passed | 27 |
| Failed | 0 |
| Skipped | 0 |
| Execution errors | 0 |
| Average response time | 211 ms |
| Total duration | 2.261 s |

## Scenario order and coverage

| Request | Assertions | Coverage |
|---|---:|---|
| FIRST GET — GET /posts?userId={{user_id}} | 8 | Status, array, count, user filtering, numeric positive IDs, non-empty titles/bodies, unique IDs; save first post ID |
| GET /posts?userId=99999 | 3 | Successful empty collection response |
| GET /posts/{{post_id}} | 5 | Status, object shape, post and user IDs, non-empty title and body |
| GET /posts/{{post_id}}/comments | 6 | Status, array, count, post relationship, unique comment IDs, email substring; save serialized comments |
| GET /comments?postId={{post_id}} | 4 | Status, array, count and deep equality against previous endpoint |
| GET /posts/{{post_id}} (schema validation) | 1 | Four required fields and their JSON types |
| Total | 27 | |

The recorded run used user 3 and selected post 21 dynamically.

## Reproduction

Import [advanced-collection-2026-12-29.json](advanced-collection-2026-12-29.json) and [advanced-environment.json](advanced-environment.json). Select JSONPlaceholder 2.0 and run all six requests in their original order, one iteration. The first request populates `post_id`; the comments request populates `expected_comments`. Both are blank in the environment template.

## Learning outcomes

- Array validation with `every()`, type checks and `trim()`.
- Projection with `map()` and unique identifiers with `Set`.
- Request chaining using environment variables; `JSON.stringify()` and `JSON.parse()`.
- Cross-endpoint consistency using deep equality.
- JSON Schema validation using `required` and `properties`.

## Limitations

- The collection is the tester's actual export; request order and scripts were preserved. Account-specific export identifiers and collection link were removed. The environment is a reconstructed template, not the tester's export.
- Static review verified six scripts compile as JavaScript and contain 27 named test blocks. The sanitized export was not independently rerun in Postman.
- Exact counts refer to the public training fixture. Deep equality assumes identical array ordering; sort copies by ID if order is not a contract requirement.
- The email check tests only a substring, not complete email validity. The schema checks required fields and types, not all business rules, nor extra-field rejection.
- The learner's first-request ID extraction assumes a nonempty array. The post ID comparison assumes a numeric runtime environment value; normalize it explicitly if a different client represents it as a string.
- This is a read-only API practice suite, not evidence of persistence, payment behavior or asynchronous server processing.

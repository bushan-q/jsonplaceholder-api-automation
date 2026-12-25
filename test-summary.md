# Test summary and practice notes

## Historical run (reported from Collection Runner)

| Request | Passed | Failed |
|---|---:|---:|
| GET /posts/1 | 13 | 0 |
| GET /posts?userId=3 | 4 | 0 |
| GET /posts?userId=999 | 4 | 0 |
| POST /posts | 1 | 0 |
| PUT /posts/1 | 0 | 0 |
| PATCH /posts/1 | 0 | 0 |
| DELETE /posts/1 | 0 | 0 |

7 listed requests, 22 passed, 0 failed, 0 errors, duration 3.284 s, average response 299 ms. These numbers describe the original historical run, not the reconstructed collection.

## Additional exercises

- GET nonexistent post: 404 response reported.
- POST: 201 reported with ID 101; status, headers, field type and value checks practiced.
- PUT/PATCH: successful simulated changes; DELETE: simulated deletion does not persist.
- Dynamic request/response comparison: passed after changing the request.
- Save post ID into an environment variable and retrieve a post using that variable; tested IDs 7, 15, 50 and 100 were reported successful.
- Negative filter: a non-existing user ID returns an empty array with status 200, not 404.

## Lessons

- A passing assertion is not proof of complete requirement coverage.
- Checking an array with forEach when it is empty can yield a false sense of coverage.
- Exact values, field presence and types answer different questions.
- An HTTP success status alone is insufficient to verify persistence.
- The public service is not stateful for simulated mutations.

## Next practice

- Add assertions for PUT, PATCH and DELETE.
- Restore/export the original Postman collection and environment; run the reconstructed version independently first.
- Add schema validation and data-driven tests.
- Run via Newman or Postman CLI, then add CI integration.

# Dynamic data and CSV-driven API testing — December 30, 2026 (KST)

## Observed execution (tester screenshot)

| Metric | Value |
|---|---:|
| Request | Create Post — Data Driven |
| Iterations | 3 |
| Tests passed | 9 |
| Failed | 0 |
| Errors | 0 |
| Duration | 3.760 s |
| Average response time | 413 ms |

The saved collection contains 9 populated requests with 40 named test blocks (27 previous GET checks, 5 restored function-based GET checks, 5 dynamic POST checks, 3 data-driven POST checks). The 9/9 result is the CSV request alone, not a full collection run.

## Reproduce
1. Import advanced-collection-2026-12-30.json and dynamic-environment-template.json, then select the environment.
2. For the read-only and ISO date POST scenarios, run the first eight requests in their saved order without iteration data.
3. In a separate Collection Runner run select **only Create Post — Data Driven**, load post_test_data.csv and set three iterations. Expected result: 9/9 passing assertions.

## Provenance and limitations
The collection comes from the tester's Postman export. Account-specific export metadata was removed. The empty placeholder request (Validate Posts Using Function, no URL or scripts in the export) was restored from the tester's original practice code and the instructed GET URL in the chat. All eight other populated requests retain their original URLs and scripts. In this export the dynamic POST uses an ISO timestamp; random name and UUID are generated in its after-response script but are not sent in its current body. The random-data variant was practiced in chat but is not present as a separate runnable scenario. The reusable validation request is restored with the five practiced assertions; its live execution is not evidenced by the CSV screenshot. The environment template and CSV are reconstructed from the previously saved template and supplied exercise data, not original exports. JavaScript syntax was checked locally; this published version has not been independently run against the live API. JSONPlaceholder simulates writes and does not persist them.

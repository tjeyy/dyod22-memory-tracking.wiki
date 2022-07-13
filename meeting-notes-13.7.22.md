- hash map ideas to get a different hash map (other than bytell) merged (this is needed because bytell does not support allocators)
  - try another server to benchmark usage of new hash map
  - use robin map

- mention in PR description
  - maybe add addtional column to track operator steps: enable better group bys

- think about cleanup until presentation

- in tests:
```
/**
 * Test that free was called by using mock
 *   (expect that was called exactly once with right pointer)
 * necessary test (not just nice-to-have)
 */

/**
for concurrency tests:
- example stress_tests.cpp server_test_runner.cpp
- marcel will follow up from hyrise dev meeting
- this is likely nice-to-have
*/
```
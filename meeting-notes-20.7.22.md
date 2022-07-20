- concurrency tests -> std::thread is good

- hash map change: we are using the robin map now. looks good in benchmarks. robin map seems to have a slight advantage compared to the bytell map. This change can be part of our normal PR. We need to provide performance measurements that show that the hash map change has a non-negative performance impact. (also: robin map is better maintained than bytell map)

- memory stats benchmark output. this is an open todo. dump raw data in its own json file for now. see how large the file gets and if we maybe need to output data at e.g. 1second time intervals during benchmark execution.

- `auto` parameters in write_output_chunks are not supported in CI. possible solutions: (1) update CI clang/gcc versions or (2) use templated function that contains the main logic (-> auto type deduction can help us simplify call sites).

- presentation
  - motivation
  - discuss high level implementation (which components did we touch and why)
  - show code snippets and explain design decisions (design decisions esp. alloc, storing timestamps vs online querying, .. maybe have this in its own section)
  - main downside: using memory tracking needs relatively large code changes in operators (-> `alloc`, "better ideas?")
  - mention hash map change -> we may have sped up the hash join in general
  - show temp memory usage over time for tpch benchmark
  - show percentages of temp memory usage attributed to the different data structures
  - show benchmark, how much performance impact does the tracking have (hyrise master vs fork master w/o mem trackign AND hyrise master vs fork master w/ memory tracking)

- we can send presentation draft to marcel to get feedback (soft deadline monday noon)

- alternative solution to polymorphic allocators: pegasus -> tracking allocations in a scope. BUT: we want to track usage on a data structure basis, not on a "code scope" basis
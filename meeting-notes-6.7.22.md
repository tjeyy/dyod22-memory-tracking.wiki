- initial PR by 19.7.22 (core tracking functionality)
- operator data structure as string is good!
  - discuss in presentation design choices: (1) template parameter vs alloc function (alloc function allows for extensibility to support e.g. query or operator identification), (2) enum vs string
- moved OperatorType to types.hpp to resolve compile error, this has added benefit of increasing the enum's visibility accross the entire project
- cleanup still open question... (e.g. how to clean up concurrent_vector)
- dont work on all operators, only some
  - prioritization based on operator runtimes in benchmark: hash join, aggregate hash, table scan, projection, sort
  - in hash join: bytell hash map problematic, can't give allocator directly. possible solution: use different hash map (based on hashmap benchmarks, use robin_map or sparse_map which are already used in hyrise -> need to evaluate performance impact of hash map switch through benchmarking)
    - this is interesting for the presentation


## tasks
- exchange hash map: tobias (includes benchmarking old map vs new map, starting from hyrise master branch)
- use tracking in hash join: Jan, Tobias
- testing: Tom

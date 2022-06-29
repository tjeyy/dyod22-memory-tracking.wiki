- timestamps: use system_clock to obtain human readable timestamp (as we already are, check PR (https://github.com/hyrise/hyrise/pull/2423) to see if we use it in the same way as other parts of the code base)

- debugging: try to build with clang on VM -> if works, check gcc/clang feature support mismatches (e.g. enum as template parameter, default template parameter values, ..)

- when using tracking vectors in operators: start by substituting existing pmr_vectors

- prioritize operators when it comes to actually using tracking vectors. Not all operators are equally interesting -> next meeting

- for presentation: show plot of temp data over time for some operator

- enums: 
-> use existing OperatorType enum for operator type. 
-> for operator data structure: existing OperatorSteps enum is likely not sufficiently fine-grained for us. Better: add enums OperatorDataStructure in operator header files (specific for each operator). Open question: how do we define the TrackingAllocator template parameters if different operators should use different enum classes?

- memory manager resource lookup by purpose not actually needed -> don't use map, store memory resources in vector instead. This solves the issue of how to "name" the memory resources for concurrently existing operator instances.

- possible experiment: test overhead introduced by using atomic types. (if no time: just use one memory resource per operator instance)

- use lock free data structure for memory manager (to have thread-safety when adding new memory resources): tbb::concurrent_vector

- important additional TODO: add flag to benchmark runner to activate or deactivate tracking. One option: check benchmark runner to see how we can set flags (we need binary flag `memory_tracking`). this requires changes to the benchmark runner and the benchmark configuration and the cli config parser (see overview below). How to deactivate tracking if we use tracking_vector everywhere: return default memory resource in memory resource manager if tracking is deactivated.

```
- [ ] flag in the benchmark runner to enable/disable the tracking
	+ [ ] `benchmark_runner.cpp` -> `cli_options.add_options()`
	+ [ ] `benchmark_config.hpp/cpp`
	+ [ ] `cli_config_parser.cpp`
```

- open question: when do we clean up statistics? if only used for benchmarks: cleanup not necessarily needed. if used in actual hyrise deployment: need lifetime management for memory statistics. simplest approach: just clean up after a certain time period. This might be beyond the scope of our project.

- presentation: don't focus on complete tracking for all operators (too much effort for too little time, can't achieve completeness). Better: *focus on tooling*, show how our tools can be used. mention differenc components and their interactions. explain how developers can conveniently use our work. Question might come up: what happens if I'm running a hyrise server? -> memory tracking plugin with user-callable function -> users can enable/disable tracking and query statistics using SQL command. (optional work)
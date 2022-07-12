# Agenda 13.7.22

## Achievements of the past week
- new hash map: https://github.com/tjjordan/dyod22-memory-tracking/issues/24
- new hash map performance benchmarking: https://github.com/tjjordan/dyod22-memory-tracking/issues/25
- testing: https://github.com/tjjordan/dyod22-memory-tracking/issues/5
- main thing: use tracking in hash join: https://github.com/tjjordan/dyod22-memory-tracking/issues/4

## Questions
- Track scheduling / job queue size?
- naming of data structures for tracked memory resources? (show our suggestions, ask for feedback)
- Where to run the benchmarks?

## Next steps (tentative)
- self-review
- flag to activate/deactivate: https://github.com/tjjordan/dyod22-memory-tracking/issues/20

# Agenda 6.7.22
## Achievements of the past week
- `tracking_vector`: https://github.com/tjjordan/dyod22-memory-tracking/issues/15
- separate operator_type and operator_data_structure fields (use existing `OperatorType` enum): https://github.com/tjjordan/dyod22-memory-tracking/issues/2
- memory manager thread safety (use `concurrent_vector` and vend new `TrackingMemoryResource`s for all callers): https://github.com/tjjordan/dyod22-memory-tracking/issues/3
- rename MetaMemoryTable -> MetaTemporaryMemoryUsageTable: https://github.com/tjjordan/dyod22-memory-tracking/issues/17
- make use of timestamps consistent with `MetaLogTable`: https://github.com/tjjordan/dyod22-memory-tracking/issues/23

## follow-ups from last week:
- data structure enums: do we really want to use enums for operator_data_structure or are plain strings maybe better? (more flexibility, less overhead, but at the cost of compile-time consistency checks)
- prioritize operators when it comes to actually using tracking vectors. Not all operators are equally interesting

## Next Steps (tentative)
- testing: https://github.com/tjjordan/dyod22-memory-tracking/issues/5
- really use memory tracking in hash join: https://github.com/tjjordan/dyod22-memory-tracking/issues/4

-----------

# Agenda 29.6.22
## Achievements of the past week
- https://github.com/tjjordan/dyod22-memory-tracking/issues/13
- (almost there, see point Debugging below) https://github.com/tjjordan/dyod22-memory-tracking/issues/15

## Debugging
Why do we see the build error we are seeing? 
```
In file included from /usr/include/c++/11/ext/alloc_traits.h:34,
                 from /usr/include/c++/11/bits/basic_string.h:40,
                 from /usr/include/c++/11/string:55,
                 from /home/Tom.Wollnik/dyod22-memory-tracking/src/lib/all_parameter_variant.hpp:3,
                 from /home/Tom.Wollnik/dyod22-memory-tracking/cmake-build-debug/src/lib/CMakeFiles/hyrise_impl.dir/cmake_pch.hxx:5,
                 from <command-line>:
/usr/include/c++/11/bits/alloc_traits.h: In substitution of ‘template<class _Alloc, class _Up> using __alloc_rebind = typename std::__allocator_traits_base::__rebind<_Alloc, _Up>::type [with _Alloc = opossum::TrackingAllocator<opossum::RowIDPosList, opossum::HashJoinMaterialization>; _Up = opossum::RowIDPosList]’:
/usr/include/c++/11/bits/alloc_traits.h:213:8:   required by substitution of ‘template<class _Alloc> template<class _Tp> using rebind_alloc = std::__alloc_rebind<_Alloc, _Tp> [with _Tp = opossum::RowIDPosList; _Alloc = opossum::TrackingAllocator<opossum::RowIDPosList, opossum::HashJoinMaterialization>]’
/usr/include/c++/11/ext/alloc_traits.h:120:65:   required from ‘struct __gnu_cxx::__alloc_traits<opossum::TrackingAllocator<opossum::RowIDPosList, opossum::HashJoinMaterialization>, opossum::RowIDPosList>::rebind<opossum::RowIDPosList>’
/usr/include/c++/11/bits/stl_vector.h:87:21:   required from ‘struct std::_Vector_base<opossum::RowIDPosList, opossum::TrackingAllocator<opossum::RowIDPosList, opossum::HashJoinMaterialization> >’
/usr/include/c++/11/bits/stl_vector.h:389:11:   required from ‘class std::vector<opossum::RowIDPosList, opossum::TrackingAllocator<opossum::RowIDPosList, opossum::HashJoinMaterialization> >’
/home/Tom.Wollnik/dyod22-memory-tracking/src/lib/operators/join_hash/join_hash_steps.hpp:759:41:   required from here
/usr/include/c++/11/bits/alloc_traits.h:79:11: error: no type named ‘type’ in ‘struct std::__allocator_traits_base::__rebind<opossum::TrackingAllocator<opossum::RowIDPosList, opossum::HashJoinMaterialization>, opossum::RowIDPosList, void>’
   79 |     using __alloc_rebind
      |           ^~~~~~~~~~~~~~
In file included from /usr/include/c++/11/vector:67,
                 from /usr/include/c++/11/functional:62,
                 from /usr/include/c++/11/pstl/glue_algorithm_defs.h:13,
                 from /usr/include/c++/11/algorithm:74,
                 from /usr/include/boost/iterator/iterator_concepts.hpp:26,
                 from /usr/include/boost/range/concepts.hpp:20,
                 from /usr/include/boost/range/size_type.hpp:20,
                 from /usr/include/boost/range/size.hpp:21,
                 from /usr/include/boost/range/functions.hpp:20,
                 from /usr/include/boost/range/iterator_range_core.hpp:38,
                 from /usr/include/boost/lexical_cast.hpp:30,
                 from /home/Tom.Wollnik/dyod22-memory-tracking/src/lib/all_parameter_variant.hpp:5,
                 from /home/Tom.Wollnik/dyod22-memory-tracking/cmake-build-debug/src/lib/CMakeFiles/hyrise_impl.dir/cmake_pch.hxx:5,
                 from <command-line>:
/usr/include/c++/11/bits/stl_vector.h: In instantiation of ‘class std::vector<opossum::RowIDPosList, opossum::TrackingAllocator<opossum::RowIDPosList, opossum::HashJoinMaterialization> >’:
/home/Tom.Wollnik/dyod22-memory-tracking/src/lib/operators/join_hash/join_hash_steps.hpp:759:41:   required from here
/usr/include/c++/11/bits/stl_vector.h:474:20: error: ‘_M_allocate’ has not been declared in ‘std::vector<opossum::RowIDPosList, opossum::TrackingAllocator<opossum::RowIDPosList, opossum::HashJoinMaterialization> >::_Base’
  474 |       using _Base::_M_allocate;
```

## Enums
- Regarding the use of enums: should we just copy the `OperatorSteps` enum? Should we directly use `join_hash.cpp`'s enum? Should we move the enum to e.g. `types.hpp`
- Same for the `OperatorType` enum: where should it live?
- should the `operatorDataStructure` field be called `operatorSteps` instead?

## Multiple `TrackingMemoryResource` instances for same operator and step?
- our suggestion: add unique (random?) identifier to map that stores `TrackingMemoryResources` in `MemoryResourceManager`. Also add the id to the `MetaMemoryTable` to enable group bys by operator instance.
  - in this case: should we somehow ensure that the steps for the same operator instance have the same id?

## Next Steps (tentative)
- fix current error, finalize `tracking_vector` call site simplification
- enums: https://github.com/tjjordan/dyod22-memory-tracking/issues/2
- thread safety for memory manager and multiple memory resources for concurrent operators: https://github.com/tjjordan/dyod22-memory-tracking/issues/3
- (week after: testing https://github.com/tjjordan/dyod22-memory-tracking/issues/5)
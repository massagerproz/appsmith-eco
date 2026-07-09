## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.
## 2024-05-18 - [Optimizing Container Child Retrieval O(C*N^2) to O(C*N)]
**Learning:** Found an $O(N^2)$ (or $O(C \times N)$) operation in Redux selectors where iterating over all widgets in the application state to filter children for a container caused poor performance on complex pages.
**Action:** When filtering child widgets inside containers, always iterate over `containerWidget.children` directly and check existence in the `widgets` object instead of filtering `Object.keys(widgets)` against the `children` array.

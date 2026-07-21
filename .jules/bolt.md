## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.

## 2024-07-20 - [Redux Anti-pattern: Array Filtering inside useSelector]
**Learning:** Found an anti-pattern in workspace settings components where `useSelector(getFetchedWorkspaces).filter(...)` was used. This causes the component to re-render anytime *any* workspace in the array changes, not just the current workspace. It also runs an O(n) array filter on every render unnecessarily.
**Action:** Use parameterized selectors (`useSelector(state => getWorkspaceFromId(state, workspaceId))`) instead. This selects exactly what the component needs and prevents wasteful re-renders. Always remember to update the corresponding Jest mock for `useSelector` as it might have assumed an array output for the inline filter.

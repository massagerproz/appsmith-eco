## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.

## 2024-07-01 - [Avoid extracting entire arrays via useSelector]
**Learning:** Extracting an entire list via `useSelector` and then calling `.filter` (e.g. `useSelector(getFetchedWorkspaces).filter(...)`) forces components to re-render whenever ANY item in the list changes. Furthermore, using `.filter()[0]` iterated through the entire array needlessly.
**Action:** Always prefer a parameterized selector (e.g., `useSelector(state => getWorkspaceFromId(state, workspaceId))`) so components only re-render if the specific object they depend on changes. Additionally, update selectors to use `.find()` for better efficiency when fetching a single element from an array.

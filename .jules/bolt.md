## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.

## 2024-07-22 - [Avoid Extracting Global Lists in useSelector]
**Learning:** Extracting an entire list via `useSelector` and then filtering/finding items inline (e.g., `useSelector(getFetchedWorkspaces).filter(w => w.id === id)`) causes unnecessary re-renders in React components anytime *any* item in that list changes, even if the result of the filter remains the same.
**Action:** Always prefer parameterized selectors like `useSelector(state => getWorkspaceFromId(state, id))` that return exactly the single object the component needs to guarantee components only re-render when their specific data dependencies change.

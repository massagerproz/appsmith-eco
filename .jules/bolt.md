## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.
## 2026-07-28 - [Redux list filtering with useSelector]
**Learning:** Extracting an entire list from Redux using `useSelector` and applying `.filter()` or `.find()` inline during render (e.g., `useSelector(getFetchedWorkspaces).filter(...)[0]`) triggers unnecessary re-renders when unrelated list items change because Redux creates a new array reference.
**Action:** Use parameterized selectors that extract only the specific item needed by ID (e.g., `getWorkspaceFromId`), thus avoiding re-renders unless the specific item changes.

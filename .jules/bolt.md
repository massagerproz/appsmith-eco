## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.

## 2024-07-11 - [Inline array filters in useSelector]
**Learning:** Extracting an entire array using `useSelector(getFetchedWorkspaces)` and then doing `.filter` or `.find` outside the selector will trigger re-renders of the component any time ANY item in the array changes, or if a new array reference is returned from `getFetchedWorkspaces`, even if the specific item we are interested in hasn't changed.
**Action:** Use inline selector functions like `useSelector(state => getWorkspaceFromId(state, id))` so that the `useSelector` strict equality check occurs on the specific object, rather than the array, preventing unnecessary re-renders.

## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.

## 2024-07-13 - [useSelector array extraction]
**Learning:** Extracting an entire list via `useSelector` and filtering it inline (e.g., `useSelector(getFetchedWorkspaces).filter(...)`) is a common anti-pattern in the codebase that causes components to re-render whenever *any* item in the list changes, even if the target item remains identical.
**Action:** Replace inline filtering with parameterized selectors (e.g., `useSelector(state => getWorkspaceFromId(state, workspaceId))`) to restrict re-renders strictly to changes in the target item. Ensure associated test mocks are updated to return single objects instead of arrays.

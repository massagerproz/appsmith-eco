## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.

## 2026-07-14 - [Use Parameterized Selectors Over Inline Filtering]
**Learning:** Extracting an entire list via `useSelector` and filtering inline (e.g., `useSelector(getList).filter(...)`) causes unnecessary re-renders when other unrelated elements in the list change. Parameterized selectors (e.g. `getWorkspaceFromId(state, id)`) can return specific items, avoiding creating new arrays and filtering on every render.
**Action:** Use parameterized selectors for extracting specific items from a list instead of inline filtering in components. Remember to update Jest tests mocking `useSelector` to return the item directly instead of a list when this refactor is done.

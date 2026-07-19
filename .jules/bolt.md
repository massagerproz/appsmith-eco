## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.

## 2026-07-19 - Optimize useSelector hook to prevent unnecessary re-renders
**Learning:** In React/Redux applications, extracting an entire array via `useSelector` and then filtering it locally (e.g., `useSelector(getList).filter(...)`) creates an anti-pattern. The component subscribes to the entire array and will re-render whenever *any* item in that array changes, not just the item it cares about.
**Action:** Use parameterized selectors (e.g., `useSelector((state: AppState) => getItemById(state, id))`) so that components only subscribe to the specific slice of state they depend on. Remember to update any Jest tests that mock the `useSelector` return value, as the return type changes from an array to a single object.

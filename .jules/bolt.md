## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.

## 2024-07-18 - [Redux List Filtering Anti-Pattern]
**Learning:** Found a common anti-pattern where components extract full array lists using `useSelector(getList)` and then filter them inline (e.g., `.filter(item => item.id === id)[0]`). This binds the component to updates on *any* item in the array, causing massive unnecessary re-renders.
**Action:** Always prefer using or creating parameterized selectors like `getItemById(state, id)` to subscribe only to the single specific item the component actually needs. Ensure to update associated Jest test mocks which might be returning arrays instead of single items.

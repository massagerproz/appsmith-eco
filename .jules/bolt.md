## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.
## 2024-07-10 - [O(N^2) Container Children Lookup in editorSelectors]
**Learning:** `editorSelectors.tsx` was using an $O(N^2)$ algorithm to find children of a container (`Object.keys(widgets).filter(...)`) instead of directly iterating over `container.children` ($O(N)$). This was causing layout calculation overhead proportional to the square of total widgets on a page.
**Action:** Always favor explicit relationships (like `children` arrays) over full-collection scans when querying state relationships to avoid $O(N^2)$ bottlenecks.

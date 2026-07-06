## 2024-06-30 - [Memoizing useFilteredLogs]
**Learning:** `useFilteredLogs` hook previously ran expensive string manipulation (`JSON.stringify()`, `toUpperCase()`) over the entire logs array during every render, which became a severe bottleneck because log arrays can be large and the UI filters trigger frequent re-renders. Additionally, pulling constants out of the `.filter` loop (like `query.toUpperCase()`) avoids string allocations on every iteration.
**Action:** Use `useMemo` for any complex list filtering logic to ensure operations run only when their dependencies change. Extract invariant values out of internal loops.

## 2024-07-25 - Redux useSelector Mapping Anti-pattern
**Learning:** Found an anti-pattern in React functional components mapping directly over redux arrays within `useSelector()`. In `app/client/src/pages/Editor/Explorer/Actions/MoreActionsMenu.tsx`, this triggered unnecessary re-renders every time the component state updated, since `.map()` returns a new array reference every time.

**Action:** Replace inline `.map()` calls within `useSelector()` with memoized reselect selectors to preserve array references between renders, reducing unnecessary component updates.

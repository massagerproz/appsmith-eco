## 2025-02-27 - [Redux Selector Parameterization]
**Learning:** Found instances where lists were extracted from Redux using `useSelector(getFetchedWorkspaces)` and then inline filtered (`.filter(...)[0]` or `.find(...)`) inside components. This triggers re-renders on ANY workspace change instead of just the one the component cares about.
**Action:** Replaced these with parameterized selectors `useSelector((state: AppState) => getWorkspaceFromId(state, workspaceId || ""))`. Will look out for inline filtering on `useSelector` returns.

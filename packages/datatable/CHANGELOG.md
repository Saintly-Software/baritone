# @saintly-software/baritone-datatable

## 1.0.0-alpha.12

### Minor Changes

- f4b0af4: `DataTable` can expand or collapse a group together with every group beneath it, and exposes its group expansion state.

  - Option/Alt+click (or Alt+Enter / Alt+Space) on a group toggle expands the group and all of its nested groups, or collapses them all if the group is already expanded. A plain click is unchanged and still toggles one level. The toggle keeps its `Expand X` / `Collapse X` name and gains a `title` hint when the group has nested groups.
  - New `expanded` and `onExpandedChange` props make expansion controlled, following `selectedRowIds` / `onSelectionChange`. `expanded` is TanStack's `ExpandedState`: `true` for every group, or a record of expanded group row ids. `onExpandedChange` also fires in uncontrolled mode. `defaultExpanded` keeps working.
  - In controlled mode the table no longer resets expansion when `data` or `grouping` change.

### Patch Changes

- @saintly-software/baritone@1.0.0-alpha.12

## 1.0.0-alpha.11

### Major Changes

- f84fd3d: The TanStack integrations moved out of the core into their own packages, so the `@saintly-software/baritone/datatable` and `@saintly-software/baritone/form` subpaths are gone.

  **Breaking:** install the package for the integration you use and update its imports. The packages version in lockstep with the core.

  - `@saintly-software/baritone/datatable` → `@saintly-software/baritone-datatable`. Also import `@saintly-software/baritone-datatable/styles.css` next to the core stylesheet; DataTable's styles are no longer in `@saintly-software/baritone/styles.css`.
  - `@saintly-software/baritone/form` → `@saintly-software/baritone-form`.

### Patch Changes

- Updated dependencies [30af58d]
- Updated dependencies [d690e14]
- Updated dependencies [f84fd3d]
  - @saintly-software/baritone@1.0.0-alpha.11

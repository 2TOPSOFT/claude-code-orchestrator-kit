# Tasks: Universal Gantt Chart Component

**Feature**: `001-gantt-chart-component`
**Input**: `specs/001-gantt-chart-component/`
**Prerequisites**: plan.md ✓, spec.md ✓, research.md ✓, data-model.md ✓, contracts/ ✓, quickstart.md ✓

**Stack**: React 19, TypeScript 5.9 strict, Vite 7 library mode, Tailwind CSS 4
**Dependencies**: `@dnd-kit/core` v8, `date-fns` v4, `@tanstack/virtual` v3

---

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to
- Tests are **not** requested in spec — no test tasks generated

---

## Phase 0: Planning (Executor Assignment)

**Purpose**: Analyze tasks, create missing agents, assign executors.

- [ ] P001 Analyze all tasks and identify required agent types and capabilities
- [ ] P002 Create missing agents using meta-agent-v3 (launch N calls in single message, 1 per agent), then ask user to restart
- [ ] P003 Assign executors to all tasks: MAIN (trivial only), existing agents (100% match), or specific agent names
- [ ] P004 Resolve research tasks: simple (solve with tools now), complex (create prompts in research/)

**Rules**:
- **MAIN executor**: ONLY for trivial tasks (1-2 line changes, single npm install)
- **Existing agents**: ONLY if 100% capability match
- **After P002**: Must restart claude-code before proceeding to P003

---

## Phase 1: Setup (Project Infrastructure)

**Purpose**: Install dependencies and verify build configuration.

- [ ] T001 Install peer dependencies `@dnd-kit/core@^8` `date-fns@^4` `@tanstack/virtual@^3` in `/home/denis/Develop/aviastra-gantt`
- [ ] T002 Verify `vite.config.ts` library mode — entry: `src/index.ts`, formats: `['es','cjs']`, externalise React

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Establish the single source of truth for all TypeScript types. Nothing else can be typed-checked without this.

**⚠️ CRITICAL**: All user story phases depend on this completing first.

- [ ] T003 Update `src/types/index.ts` with all public types from data-model.md: `GanttTask`, `GanttSlot`, `GanttConfig`, `GanttCallbacks<T>`, `GanttRenderProps<T>`, `GanttChartProps<T>`, `TaskBarDefaultProps`, `SidebarRowDefaultProps`, `GanttTaskType`, `GanttViewMode`, `GanttLocale`, `GanttSlotConflictMode`

**Checkpoint**: Types compile cleanly — `pnpm tsc --noEmit` passes ✓

---

## Phase 3: US1 + US2 — Core Rendering (Priority: P1) 🎯 MVP

**Goal**: Render tasks, milestones, project groups, and airport slots on a scrollable timeline. View mode (hour/day/week/month/year) switches without data reload.

**Maps to**: User Stories 1 & 2 — "Display Tasks on Timeline" + "Switch Timeline View Mode"
**Also establishes**: US7 (Theming) via CSS custom properties in T016

**Independent Test**: Pass 3 tasks with different `start`/`end` dates and `viewMode: 'week'`; verify 3 bars appear at correct positions. Change to `viewMode: 'month'` via prop update; verify header and bar positions recalculate.

### Implementation

- [ ] T004 [P] [US1] Implement `useGanttScale` hook in `src/hooks/useGanttScale.ts` — accepts `viewMode: GanttViewMode`, returns `{ columnWidth: number, unitType: string, getPixelOffset(date): number }`
- [ ] T005 [P] [US1] Implement `src/utils/dateHelpers.ts` — `formatHeader(date, viewMode, locale)`, `getVisibleRange(tasks, slots)`, wrapping `date-fns` functions: `format`, `addDays`, `differenceInDays`, `startOfDay/Week/Month`
- [ ] T006 [US1] Implement `src/utils/layoutEngine.ts` — `taskToRect(task, scale): { x, width, row }` using `date-fns` arithmetic; handle edge case `end < start` (zero-width, console.warn)
- [ ] T007 [P] [US1] Implement `GanttBar` in `src/components/GanttBar/GanttBar.tsx` — renders task bar with progress fill; applies `data-status` attribute from `task.status`; uses `TaskBarDefaultProps` interface
- [ ] T008 [P] [US1] Implement `GanttMilestone` in `src/components/GanttMilestone/GanttMilestone.tsx` — diamond SVG marker positioned at `task.start`; triggered when `task.type === 'milestone'` or `start === end`
- [ ] T009 [P] [US1] Implement `GanttSlot` in `src/components/GanttSlot/GanttSlot.tsx` — fixed non-draggable container; visually distinct background (`--gantt-slot-bg`); supports parallel task rows inside; applies `--gantt-slot-conflict-bg` when conflict flag is set
- [ ] T010 [P] [US1] Implement `GanttEmptyState` in `src/components/GanttEmptyState/GanttEmptyState.tsx` — shown when `tasks.length === 0`; timeline grid still visible behind it
- [ ] T011 [P] [US1] Implement `GanttHeader` in `src/components/GanttHeader/GanttHeader.tsx` — scrollable time header rendering day/week/month labels using `dateHelpers.formatHeader`; synced to timeline scroll position
- [ ] T012 [P] [US1] Implement `GanttSidebar` in `src/components/GanttSidebar/GanttSidebar.tsx` — fixed left panel; renders task name labels row-aligned to timeline; uses `SidebarRowDefaultProps` interface
- [ ] T013 [US1] Implement `useGanttScroll` in `src/hooks/useGanttScroll.ts` — synchronises sidebar vertical scroll with timeline vertical scroll using shared `scrollTop` ref
- [ ] T014 [US1] Implement `GanttTimeline` in `src/components/GanttTimeline/GanttTimeline.tsx` — scrollable canvas composing `GanttHeader` + grid + `GanttBar` list + `GanttSlot` list + `GanttMilestone` markers; reads layout from `layoutEngine`
- [ ] T015 [US1] Wire `GanttChart` root in `src/components/GanttChart/GanttChart.tsx` — compose `GanttSidebar` + `GanttTimeline`; pass `config`, `tasks`, `slots`; expose `className` and `style` props on root `div`; render `GanttEmptyState` when `tasks.length === 0`
- [ ] T016 [P] [US1] Write CSS custom property defaults in `src/components/GanttChart/GanttChart.css` — define all variables from data-model.md CSS reference: `--gantt-bar-color`, `--gantt-slot-bg`, `--gantt-slot-conflict-bg`, `--gantt-bar-color-planned`, `--gantt-bar-color-committed`, `--gantt-milestone-color`, `--gantt-arrow-color`, `--gantt-row-height: 40px`, `--gantt-header-height: 48px`, `--gantt-sidebar-width: 240px`, `--gantt-font-size: 13px`, `--gantt-grid-color`

**Checkpoint**: `GanttChart tasks={tasks} config={{ viewMode: 'day' }}` renders bars. Changing `viewMode` prop recalculates positions. Empty state shows for `tasks={[]}`. ✓

---

## Phase 4: US8 — Source Panel & Slot Scheduling (Priority: P1)

**Goal**: Dispatcher drags work packages (or any `sourceItems<T>`) from a side panel onto the timeline into airport slots. Slot conflict detection applies. Consumer receives `onTaskCreate(sourceItem, droppedAt)` to build and commit the task.

**Maps to**: User Story 8 — "Schedule Planning from Source Entities"
**Requires**: Phase 3 complete (GanttTimeline, GanttSlot, GanttChart wired)

**Independent Test**: Pass `sourceItems` with 2 work packages and `slots` with 1 slot. Drag a work package onto the slot time range; verify `onTaskCreate(sourceItem, droppedAt)` fires. Drop an oversized package with `slotConflictMode: 'block'`; verify item returns to source panel.

### Implementation

- [ ] T017 [US8] Implement `useGanttDrag` in `src/hooks/useGanttDrag.ts` — wraps `@dnd-kit/core` `DndContext`; constrains to horizontal axis only; snaps delta to grid unit from `useGanttScale`; dispatches drop events with `droppedAt: Date` calculated from pixel offset
- [ ] T018 [US8] Implement `GanttSourcePanel` in `src/components/GanttSourcePanel/GanttSourcePanel.tsx` — renders `sourceItems: T[]` list; each item is a `@dnd-kit/core` `Draggable`; calls `renderSourceItem(item)` if provided, else renders item `id` as fallback; marks item as scheduled after `onTaskCreate` fires
- [ ] T019 [US8] Implement `src/utils/conflictDetector.ts` — `isTaskOutsideSlot(task: GanttTask, slot: GanttSlot): boolean` using `date-fns` `isWithinInterval`
- [ ] T020 [US8] Implement `useSlotConflict` in `src/hooks/useSlotConflict.ts` — on drop event, calls `conflictDetector.isTaskOutsideSlot`; dispatches based on `slotConflictMode`: `'allow'` → no-op; `'warn'` → set conflict flag + call `onSlotConflict(task, slot)`; `'block'` → cancel drop, return item to source panel
- [ ] T021 [US8] Wire `onTaskCreate` and slot drop handler into `GanttChart.tsx` — wrap `GanttTimeline` in `@dnd-kit/core` `DndContext` from `useGanttDrag`; on source item drop, resolve `droppedAt` and call `callbacks.onTaskCreate(sourceItem, droppedAt)`
- [ ] T022 [US8] Wire `onSlotConflict` and visual conflict highlight in `GanttChart.tsx` — pass conflict state to `GanttSlot`; `GanttSlot` applies `--gantt-slot-conflict-bg` CSS variable when conflict flag is active; fire `callbacks.onSlotConflict(task, slot)` once per drop

**Checkpoint**: Source panel visible alongside timeline. Drag from panel creates task via callback. Conflict modes `warn`/`block`/`allow` behave per spec. ✓

---

## Phase 5: US3 — Drag-and-Drop Task Rescheduling (Priority: P2)

**Goal**: End user drags an existing task bar left/right to change its dates. Snap to view mode grid. `onTaskChange` fires with updated task.

**Maps to**: User Story 3 — "Drag-and-Drop Task Rescheduling"
**Requires**: Phase 4 complete (`useGanttDrag` infrastructure available)

**Independent Test**: Render with `readonly: false`, drag task bar 2 columns right; verify `onTaskChange` called with new `start`/`end`. Set `readonly: true`; verify no drag occurs.

### Implementation

- [ ] T023 [US3] Wire `onTaskChange` callback for existing task bar drag in `GanttChart.tsx` — make `GanttBar` a `@dnd-kit/core` `Draggable`; on drop, compute new `start`/`end` from pixel delta using `useGanttScale`; call `callbacks.onTaskChange({ ...task, start, end })`
- [ ] T024 [US3] Wire `onTaskClick` handler in `GanttChart.tsx` — attach click handler to `GanttBar` and `GanttSidebar` rows; call `callbacks.onTaskClick(task)`; no-op when `config.readonly` is true
- [ ] T025 [US3] Enforce `readonly: true` guard — when `config.readonly === true` disable all `@dnd-kit/core` drag sensors and suppress all click callbacks in `GanttChart.tsx`; no interactions occur

**Checkpoint**: Task bar drag fires `onTaskChange`. Click fires `onTaskClick`. `readonly: true` disables both. ✓

---

## Phase 6: US4 — Task Dependencies (Priority: P2)

**Goal**: Arrow connectors drawn between tasks that declare `dependencies`. SVG overlay layer above bars.

**Maps to**: User Story 4 — "Task Dependencies with Visual Connectors"
**Requires**: Phase 3 complete (layout positions available)

**Independent Test**: Render task B with `dependencies: ['task-a']`; verify SVG arrow from task A end to task B start is present in DOM. Reference to non-existent task ID draws no arrow and throws no error.

### Implementation

- [ ] T026 [P] [US4] Implement `src/utils/arrowPath.ts` — `getArrowPath(startX, startY, endX, endY): string` returning SVG cubic bezier path `d` attribute; ~40 lines
- [ ] T027 [US4] Implement `GanttDependencies` in `src/components/GanttDependencies/GanttDependencies.tsx` — absolute-positioned SVG overlay layer; renders one `<path>` per dependency pair using `arrowPath`; resolves task positions from `layoutEngine` output; skips missing task IDs silently
- [ ] T028 [US4] Wire `GanttDependencies` SVG overlay into `GanttTimeline` — mount as absolute overlay above bar layer; pass `tasks` and layout rect map as props; use `--gantt-arrow-color` and `--gantt-arrow-width` CSS variables for stroke

**Checkpoint**: Arrows render between dependent tasks. Missing dependency IDs cause no error. ✓

---

## Phase 7: US5 — Custom Rendering via Render Props (Priority: P2)

**Goal**: Consumers pass `renderTaskBar`, `renderSidebarRow`, `renderSourceItem` functions to override default rendering.

**Maps to**: User Story 5 — "Custom Rendering via Render Props"
**Requires**: Phase 3+4 complete (default rendering working)

**Independent Test**: Pass `renderTaskBar={(task, props) => <div {...props} className="custom">custom</div>}`; verify `.custom` class appears in DOM. Pass no render props; verify defaults are used.

### Implementation

- [ ] T029 [P] [US5] Wire `renderTaskBar` render prop into `GanttBar` — if `renderProps.renderTaskBar` is defined, call it with `(task, defaultProps)`; `defaultProps` provides `style`, `className`, `data-status`; else render default bar
- [ ] T030 [P] [US5] Wire `renderSidebarRow` render prop into `GanttSidebar` — if `renderProps.renderSidebarRow` is defined, call it with `(task, defaultProps)`; else render default task name label
- [ ] T031 [P] [US5] Wire `renderSourceItem` render prop into `GanttSourcePanel` — if `renderProps.renderSourceItem` is defined, call it with `(item: T)`; else render fallback (item `id` as string)

**Checkpoint**: All three render props work independently. Default rendering unaffected when props absent. ✓

---

## Phase 8: Virtualization (SC-004: 500+ Tasks)

**Goal**: Render 500+ task rows without crash or layout breakage. Dynamic row heights for slot rows with multiple work packages.

**Requires**: Phase 3 complete (GanttTimeline and GanttSidebar rendering)

**Independent Test**: Pass 500 tasks; verify no crash, no visible layout break, scrolling smooth.

### Implementation

- [ ] T032 Implement `useVirtualRows` in `src/hooks/useVirtualRows.ts` — wraps `@tanstack/virtual` `useVirtualizer` with `measureElement` for dynamic row heights; returns `{ virtualRows, totalHeight, measureRef }`
- [ ] T033 Wire `useVirtualRows` into `GanttTimeline` and `GanttSidebar` — replace full task list render with virtual row render; only visible rows mounted in DOM; sidebar and timeline share same virtualizer instance for row alignment

**Checkpoint**: 500 tasks render without crash. Only visible rows in DOM. ✓

---

## Phase 9: US6 — Localization (Priority: P3)

**Goal**: Timeline header date labels and ARIA text switch between `ru` and `en` locales via prop.

**Maps to**: User Story 6 — "Localization"
**Note**: `dateHelpers.ts` skeleton already created in T005; this phase adds locale-aware formatters.

**Independent Test**: Render with `locale: 'ru'`; verify month names in Russian. Change to `locale: 'en'`; verify English names without remount.

### Implementation

- [ ] T034 [US6] Extend `src/utils/dateHelpers.ts` with `date-fns` locale objects — import `ru` and `en` from `date-fns/locale`; update `formatHeader(date, viewMode, locale)` to use the correct locale object in `date-fns` `format` calls
- [ ] T035 [US6] Wire `locale` prop through `GanttChart.tsx` → `GanttHeader` — pass `config.locale` down to `GanttHeader` and into `dateHelpers.formatHeader`; add ARIA labels in correct locale to `GanttBar`, `GanttSidebar`, `GanttHeader` elements

**Checkpoint**: `locale: 'ru'` shows Russian month names. `locale: 'en'` shows English. No remount needed. ✓

---

## Phase 10: Polish & Release

**Purpose**: Final wiring, Storybook documentation, bundle verification, and npm publish.

- [ ] T036 Update `src/index.ts` — re-export all public symbols: `GanttChart`, and all types from `src/types/index.ts`; no implementation details leak through index
- [ ] T037 [P] Expand `src/components/GanttChart/GanttChart.stories.tsx` to 8+ Storybook stories — cover: Default (day view), Russian locale, Week view, Month view, ReadOnly, With dependencies, Empty state, Many tasks (20+), With source panel + slots
- [ ] T038 [P] Update `README.md` in `/home/denis/Develop/aviastra-gantt` — installation, quickstart (from quickstart.md), full prop table (from contracts/component-api.md), CSS custom properties reference
- [ ] T039 Verify ESM bundle ≤ 80 KB gzipped — run `pnpm build`, gzip `dist/*.js`, assert size; log result
- [ ] T040 [P] WCAG 2.1 AA audit — verify keyboard navigation through task bars and sidebar rows; verify `role`, `aria-label` on `GanttBar`, `GanttSidebar`, drag handles, and `GanttSourcePanel` items
- [ ] T041 Publish to npm — `npm publish --access public` from `/home/denis/Develop/aviastra-gantt` after all gates pass

**Checkpoint**: Bundle ≤ 80 KB gzipped ✓ | 8+ stories ✓ | Types strict ✓ | Published ✓

---

## Dependencies & Execution Order

### Phase Dependencies

```
Phase 0 (Planning)          → No dependencies — start immediately
Phase 1 (Setup)             → No dependencies — start immediately
Phase 2 (Foundation/Types)  → Depends on Phase 1
Phase 3 (US1+US2 Core)      → Depends on Phase 2 — BLOCKS all story phases
Phase 4 (US8 Scheduling)    → Depends on Phase 3
Phase 5 (US3 DnD)           → Depends on Phase 4 (reuses useGanttDrag)
Phase 6 (US4 Dependencies)  → Depends on Phase 3 (needs layout positions)
Phase 7 (US5 Render Props)  → Depends on Phase 3+4 (wires into existing components)
Phase 8 (Virtualization)    → Depends on Phase 3 (replaces row rendering)
Phase 9 (US6 Locale)        → Depends on Phase 3 (extends dateHelpers)
Phase 10 (Polish)           → Depends on all story phases complete
```

### User Story Dependencies

| Story | Priority | Can Start After | Blocked By |
|-------|----------|-----------------|------------|
| US1+US2 (Core rendering) | P1 | Phase 2 | Nothing |
| US8 (Source panel + slots) | P1 | Phase 3 | US1 rendering |
| US3 (DnD rescheduling) | P2 | Phase 4 | US8 DnD infrastructure |
| US4 (Dependencies) | P2 | Phase 3 | US1 layout engine |
| US5 (Render props) | P2 | Phase 3+4 | Core + source panel |
| US6 (Localization) | P3 | Phase 3 | dateHelpers scaffold |
| US7 (Theming) | P3 | T016 | CSS already wired in Phase 3 |
| Virtualization | SC-004 | Phase 3 | GanttTimeline rendering |

### Within Each Phase (Parallel Opportunities)

- T004–T012 in Phase 3: All marked [P] — can run in parallel (different files)
- T026 in Phase 6: [P] — arrowPath utility independent of GanttDependencies wiring
- T029–T031 in Phase 7: All [P] — each wires into a different component file
- T034–T035 in Phase 9: Can run in parallel (T034 = utils, T035 = component)
- T037–T040 in Phase 10: Marked [P] — independent tasks

---

## Parallel Example: Phase 3 (US1 Core Rendering)

```bash
# Launch all foundation utilities and leaf components together:
Task: "Implement useGanttScale in src/hooks/useGanttScale.ts"           # T004
Task: "Implement dateHelpers.ts in src/utils/dateHelpers.ts"            # T005
Task: "Implement GanttBar in src/components/GanttBar/GanttBar.tsx"      # T007
Task: "Implement GanttMilestone in src/components/GanttMilestone/"      # T008
Task: "Implement GanttSlot in src/components/GanttSlot/"                # T009
Task: "Implement GanttEmptyState in src/components/GanttEmptyState/"    # T010
Task: "Implement GanttHeader in src/components/GanttHeader/"            # T011
Task: "Implement GanttSidebar in src/components/GanttSidebar/"          # T012
Task: "Write CSS defaults in src/components/GanttChart/GanttChart.css"  # T016

# Then sequentially:
Task: "Implement layoutEngine.ts" (T006) → "Implement GanttTimeline" (T014) → "Wire GanttChart" (T015)
```

---

## Implementation Strategy

### MVP First (Phase 3 only)

1. Complete Phase 1: Setup (T001–T002)
2. Complete Phase 2: Types (T003)
3. Complete Phase 3: US1+US2 Core Rendering (T004–T016)
4. **STOP and VALIDATE**: `GanttChart tasks={tasks} config={{ viewMode: 'day' }}` renders correctly
5. Demo to stakeholders → collect feedback

### Incremental Delivery

| Phase | Delivers | Demo scenario |
|-------|----------|---------------|
| Phase 3 | Static Gantt with view modes | Show rendered bars for flight schedule |
| Phase 4 | Source panel + slot drag | Drag work package onto flight slot |
| Phase 5 | Rescheduling by drag | Drag existing task to new time |
| Phase 6 | Dependency arrows | Show SU-1234 prep → boarding → takeoff |
| Phase 7 | Custom rendering | Inject airline badges into bars |
| Phase 8 | 500+ tasks | Performance demo with full schedule |
| Phase 9 | Russian locale | Toggle ru/en |
| Phase 10 | Published npm package | `npm install @2topsoft/aviastra-gantt` |

### Parallel Team Strategy

Once Phase 3 is complete:
- **Dev A**: Phase 4 (US8 Scheduling) + Phase 5 (US3 DnD)
- **Dev B**: Phase 6 (US4 Dependencies) + Phase 8 (Virtualization)
- **Dev C**: Phase 7 (US5 Render Props) + Phase 9 (US6 Locale)

---

## Summary

| Metric | Count |
|--------|-------|
| **Total tasks** | 41 (P001–P004 + T001–T037 + release) |
| **Phase 0 (Planning)** | 4 |
| **Phase 1 (Setup)** | 2 |
| **Phase 2 (Foundation)** | 1 |
| **Phase 3 (US1+US2)** | 13 |
| **Phase 4 (US8)** | 6 |
| **Phase 5 (US3)** | 3 |
| **Phase 6 (US4)** | 3 |
| **Phase 7 (US5)** | 3 |
| **Phase 8 (Virtualization)** | 2 |
| **Phase 9 (US6)** | 2 |
| **Phase 10 (Polish)** | 6 |
| **Max parallelism** | 9 tasks (Phase 3 leaf components) |
| **MVP scope** | Phase 1+2+3 (16 tasks) |

**Suggested next command**: `/speckit.implement`

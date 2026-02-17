# Feature Specification: Universal Gantt Chart Component

**Feature Branch**: `001-gantt-chart-component`
**Created**: 2026-02-17
**Status**: Draft

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Display Tasks on Timeline (Priority: P1)

A developer integrates the Gantt Chart into their application by passing an array of tasks. The chart renders each task as a horizontal bar on a timeline, with the task name shown in a sidebar on the left, and the bar positioned relative to its start and end dates.

**Why this priority**: This is the core value proposition of the component. Without basic rendering, nothing else works. It is the minimum viable deliverable.

**Independent Test**: Pass an array of 3 tasks with different start/end dates and verify each appears as a distinct bar at the correct horizontal position.

**Acceptance Scenarios**:

1. **Given** an array of tasks with `id`, `name`, `start`, `end`, **When** the component renders, **Then** each task appears as a bar whose width and position correspond to its duration and start date relative to the visible timeline.
2. **Given** a task with `progress: 60`, **When** the component renders, **Then** 60% of the bar is visually filled to indicate completion.
3. **Given** a task with `type: 'milestone'`, **When** the component renders, **Then** it is displayed as a diamond marker at its start date rather than a bar.
4. **Given** a task with `type: 'project'`, **When** the component renders, **Then** it is displayed as a group container wrapping its child tasks.
5. **Given** an empty task array, **When** the component renders, **Then** the timeline grid is still visible and an empty-state message is shown.

---

### User Story 2 — Switch Timeline View Mode (Priority: P1)

A developer or end user switches between timeline scales (hour / day / week / month / year). The timeline header and bar positions recalculate to match the selected scale without reloading external data.

**Why this priority**: View mode switching is a core navigation feature. Without it, the chart is only useful for a single time resolution.

**Independent Test**: Render with `viewMode: 'week'`, then change prop to `viewMode: 'month'` and verify the timeline header updates and bars remain correctly positioned.

**Acceptance Scenarios**:

1. **Given** `viewMode: 'day'`, **When** rendered, **Then** the header shows individual days and bars span the correct number of day columns.
2. **Given** `viewMode: 'month'`, **When** rendered, **Then** the header shows month names and bars span proportionally.
3. **Given** the view mode changes from `'day'` to `'week'`, **When** the prop updates, **Then** the chart transitions to the new scale without layout breaks.
4. **Given** tasks spanning multiple months, **When** `viewMode: 'hour'` is selected, **Then** only visible hours render and the chart remains usable.

---

### User Story 3 — Drag-and-Drop Task Rescheduling (Priority: P2)

An end user drags a task bar left or right to change its start and end dates. The new dates are communicated back to the parent application via a callback. The chart does not own state — it only renders what it receives and reports changes.

**Why this priority**: Drag-and-drop is the primary interactive feature that distinguishes a Gantt chart from a static table. Critical for scheduling workflows.

**Independent Test**: Render with `readonly: false`, drag a task bar by two columns, verify `onTaskChange` is called with updated `start` and `end`.

**Acceptance Scenarios**:

1. **Given** `readonly: false`, **When** user drags a task bar horizontally, **Then** `onTaskChange` is called with updated `start` and `end` dates.
2. **Given** `readonly: true`, **When** user attempts to drag, **Then** no drag occurs and `onTaskChange` is never called.
3. **Given** a task is being dragged, **When** released, **Then** the bar snaps to the nearest grid unit matching the current `viewMode`.
4. **Given** only the right edge is dragged, **When** released, **Then** only `end` is updated in `onTaskChange`.

---

### User Story 4 — Task Dependencies with Visual Connectors (Priority: P2)

Tasks can declare dependencies on other tasks. The chart draws arrow connectors between dependent tasks to visualize the execution order.

**Why this priority**: Dependencies are essential for project management and scheduling views (e.g., flight preparation → boarding → takeoff sequence in aviation).

**Independent Test**: Render two tasks where task B has `dependencies: ['task-a']` and verify an arrow is drawn from task A's end to task B's start.

**Acceptance Scenarios**:

1. **Given** task B has `dependencies: ['task-a']`, **When** rendered, **Then** an arrow connector is drawn from task A's end to task B's start.
2. **Given** a task with multiple dependencies, **When** rendered, **Then** one arrow per dependency is drawn.
3. **Given** a dependency references a non-existent task ID, **When** rendered, **Then** no arrow is drawn and no error is thrown.

---

### User Story 5 — Custom Rendering via Render Props (Priority: P2)

A developer overrides how task bars and sidebar rows are rendered by passing custom render functions. This allows each consuming application to inject domain-specific visuals (e.g., flight status badges, aircraft icons) without modifying the library.

**Why this priority**: Universality depends on extensibility. Without render props, every team must fork the library for domain-specific visuals.

**Independent Test**: Pass a `renderTaskBar` function returning a custom element; verify the custom element appears in place of the default bar.

**Acceptance Scenarios**:

1. **Given** `renderTaskBar` prop is provided, **When** rendered, **Then** the custom render function is called for each task and its output replaces the default bar.
2. **Given** `renderSidebarRow` prop is provided, **When** rendered, **Then** the custom render function replaces the default label row per task.
3. **Given** no render props are provided, **When** rendered, **Then** default bar and label rendering is used.
4. **Given** `renderTaskBar` returns `null` for a specific task, **When** rendered, **Then** that task bar is hidden but its sidebar row remains.

---

### User Story 6 — Localization (Priority: P3)

The chart interface language (date formats, month names, ARIA labels) switches based on the `locale` prop. Supported: `'ru'` and `'en'`.

**Why this priority**: Required for multi-language deployment across Aviastra systems serving both Russian and English users.

**Independent Test**: Render with `locale: 'ru'` and verify month names in the timeline header are in Russian.

**Acceptance Scenarios**:

1. **Given** `locale: 'ru'`, **When** rendered, **Then** month and day names are in Russian and dates follow `DD.MM.YYYY` format.
2. **Given** `locale: 'en'`, **When** rendered, **Then** names are in English and dates follow `MM/DD/YYYY`.
3. **Given** locale switches from `'ru'` to `'en'` via prop update, **When** re-rendered, **Then** all text updates without remounting.

---

### User Story 7 — Theming via CSS Custom Properties (Priority: P3)

A developer customises colors, bar height, and font sizes by overriding CSS custom properties. No library source changes are needed to match host application brand guidelines.

**Why this priority**: Enables visual consistency with different host applications without code forks.

**Independent Test**: Override `--gantt-bar-color` on a parent element; verify task bars render with the custom color.

**Acceptance Scenarios**:

1. **Given** `--gantt-bar-color` is set on a parent element, **When** rendered, **Then** task bars use that color.
2. **Given** no custom properties are set, **When** rendered, **Then** the chart renders with built-in default styles.
3. **Given** `className` prop is provided, **When** rendered, **Then** the class is applied to the root element enabling scoped overrides.

---

### Edge Cases

- What happens when `start` equals `end`? → Rendered as a milestone visually regardless of `type`.
- What happens when `end` is before `start`? → Zero-width bar is rendered, console warning is emitted, no crash.
- What happens when 500+ tasks are passed? → Chart renders all tasks; performance degrades gracefully without crashing.
- What happens when `dependencies` form a circular reference (A → B → A)? → Connectors are drawn as declared; detecting circular chains is the consumer's responsibility.
- What happens when `onTaskChange` is absent but `readonly: false`? → Drag interactions are silently ignored.
- What happens if `tasks` prop is omitted? → Defaults to empty array, empty state is shown.

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The component MUST render task bars proportionally positioned on a scrollable horizontal timeline based on each task's `start` and `end` dates.
- **FR-002**: The component MUST render a sidebar on the left showing task names (or custom sidebar rows via render prop), row-aligned with the timeline.
- **FR-003**: The component MUST support five view modes — `hour`, `day`, `week`, `month`, `year` — switchable via the `viewMode` prop without data reload.
- **FR-004**: The component MUST display a progress indicator within each task bar corresponding to the `progress` value (0–100).
- **FR-005**: The component MUST render milestone tasks (`type: 'milestone'`) as diamond markers and project tasks (`type: 'project'`) as group containers.
- **FR-006**: The component MUST draw directional arrow connectors between tasks that declare `dependencies`.
- **FR-007**: The component MUST support drag-and-drop rescheduling of task bars when `readonly` is `false`, and call `onTaskChange` with updated dates on drop.
- **FR-008**: The component MUST disable all interactive behaviors (drag, click, create) when `readonly: true`.
- **FR-009**: The component MUST call `onTaskClick` with the task object when a task bar or sidebar row is clicked.
- **FR-010**: The component MUST call `onTaskCreate` with partial task data when a new task is initiated via empty-area interaction.
- **FR-011**: The component MUST accept a `renderTaskBar(task, defaultProps)` render prop to replace default bar rendering per task.
- **FR-012**: The component MUST accept a `renderSidebarRow(task, defaultProps)` render prop to replace default sidebar row rendering per task.
- **FR-013**: The component MUST support `locale: 'ru'` and `locale: 'en'` for all displayed text including date headers and ARIA labels.
- **FR-014**: The component MUST expose visual variables as CSS custom properties: bar color, bar height, header height, font size, grid line color, milestone color, dependency arrow color.
- **FR-015**: The component MUST accept `className` and `style` props applied to its root element.
- **FR-016**: The component MUST render an accessible empty state when `tasks` is empty.
- **FR-017**: The component MUST be consumable as both ESM and CommonJS without requiring build configuration changes in the host project.

### Key Entities

- **GanttTask**: A schedulable unit with unique `id`, display `name`, `start` date, `end` date, optional `progress` (0–100), optional `type` (`task` | `milestone` | `project`), optional `dependencies` (array of task IDs), optional `metadata` (arbitrary consumer data passed through render props).
- **GanttConfig**: Display configuration controlling `viewMode`, `locale`, `readonly` flag, and `showProgress` toggle.
- **GanttCallbacks**: Event handler map — `onTaskClick(task)`, `onTaskChange(task)`, `onTaskCreate(partialTask)`.
- **GanttRenderProps**: Optional render overrides — `renderTaskBar(task, defaultProps)` and `renderSidebarRow(task, defaultProps)`.
- **Timeline**: Scrollable canvas area where bars are drawn. Width determined by the date range of all tasks plus configurable padding.
- **Sidebar**: Fixed-width left panel listing task names, aligned row-by-row with the timeline.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A developer can integrate the component into a new project and render a working chart with real data in under 30 minutes, following only the README.
- **SC-002**: Switching between all five view modes completes in under 100ms on a dataset of 100 tasks (measured in browser on mid-range hardware).
- **SC-003**: Drag-and-drop produces an `onTaskChange` callback within 50ms of mouse release.
- **SC-004**: The component renders 500 tasks without crashing and without visible layout breakage.
- **SC-005**: All interactive elements meet WCAG 2.1 AA keyboard navigation and ARIA labeling requirements.
- **SC-006**: The ESM bundle does not exceed 80 KB gzipped (excluding peer dependencies).
- **SC-007**: 100% of public props and render-prop signatures are covered by exported TypeScript types with no `any` escapes in public API.
- **SC-008**: Each of the 8+ Storybook stories renders without errors and demonstrates a distinct, documented usage scenario.
- **SC-009**: The component integrates into at least two different host applications using only prop changes and CSS variable overrides, with zero modifications to the library itself.

---

## Assumptions

- The consuming application owns and manages task state; the component is fully controlled (no internal task state).
- `start` and `end` are valid JavaScript `Date` instances; the component does not validate or parse date strings.
- The consumer is responsible for preventing circular dependency chains.
- Horizontal scrolling of the timeline is handled internally; the consumer sizes only the outer container.
- Timezone handling is the consumer's responsibility; the component uses dates as-is.
- A task with `start === end` is treated as a milestone visually, regardless of declared `type`.
- React 18 or higher is available as a peer dependency in the host project.

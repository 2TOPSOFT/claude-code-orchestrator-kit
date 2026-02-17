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

### User Story 8 — Schedule Planning from Source Entities (Priority: P1)

A dispatcher loads a list of work packages (or flight legs, or any other domain entity) into the source panel alongside the Gantt timeline. Each entity has a planned time in the source system. The dispatcher drags entities from the list onto the timeline — placing them into specific slots or free time — adjusting the scheduled time. The planned time on the chart changes as items are repositioned. When satisfied, the consumer application commits the result as real work orders.

**Why this priority**: This is the primary scheduling workflow the Gantt is built for in Aviastra systems. It transforms the chart from a read-only viewer into an active planning tool.

**Independent Test**: Pass `sourceItems` with 3 work packages and a `slots` array with 2 slots. Drag one work package onto a slot; verify `onTaskCreate(sourceItem, droppedAt)` fires with the correct slot time and source entity reference.

**Acceptance Scenarios**:

1. **Given** `sourceItems` contains work packages with planned dates, **When** rendered, **Then** each source item is visible in the source panel with its label rendered via `renderSourceItem`.
2. **Given** a source item is dragged from the panel onto a timeline slot, **When** dropped, **Then** `onTaskCreate` is called with the source entity and the target date matching the slot's time.
3. **Given** a task created from a source entity is rendered on the timeline, **When** the user drags it to a different position, **Then** `onTaskChange` is called with the updated dates; the link to the source entity is preserved in `metadata`.
4. **Given** the consumer has not yet committed a planned task, **When** it is displayed, **Then** it is visually distinguishable from committed (real) tasks (e.g., dashed border or different opacity).
5. **Given** a source item has already been placed on the timeline, **When** rendered in the source panel, **Then** it is marked as scheduled (e.g., greyed out or badged).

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
- What happens when a work package duration exceeds the slot's time bounds? → Determined by `slotConflictMode`: `'warn'` shows conflict highlight + fires `onSlotConflict`; `'block'` cancels the drop; `'allow'` ignores it.
- What happens when `slotConflictMode: 'block'` and the user drops a task outside any slot? → Only applies to drops targeting a slot row; free-row drops are always allowed.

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
- **FR-018**: The component MUST accept a `slots` prop — an array of `GanttSlot` objects — and render each slot as a fixed, non-draggable time container on its designated timeline row, visually distinct from regular task bars.
- **FR-019**: The component MUST accept a generic `sourceItems: T[]` prop representing external planning entities (work packages, flight schedules, or any consumer-defined type). These items are displayed in a source panel and can be dragged onto the timeline to create planned tasks.
- **FR-020**: When a source item is dropped onto the timeline, the component MUST call `onTaskCreate(sourceItem, droppedAt)` with the original source entity and the target date/time, allowing the consumer to decide how to construct the task and when to commit it to a real object.
- **FR-021**: The component MUST accept a `renderSourceItem(item)` render prop to control how each source entity appears in the source panel (supporting different entity types — work packages, flight legs, etc.).
- **FR-022**: A task created from a source entity MUST retain a reference to its origin via the `metadata` field, enabling the consumer to track the relationship between planned tasks and source entities.
- **FR-023**: The component MUST accept a `slotConflictMode` config prop with three values: `'warn'` (highlight conflict visually and call `onSlotConflict(task, slot)`, but allow placement), `'block'` (prevent the drop and return the item to the source panel), or `'allow'` (no conflict detection). Default value: `'warn'`.
- **FR-024**: The component MUST call `onSlotConflict(task, slot)` when a task is placed in or moved to a time range that exceeds the slot's bounds and `slotConflictMode` is `'warn'`.
- **FR-025**: A slot MUST support multiple concurrent work packages displayed as parallel rows within the slot's time container. The component MUST track temporal load per slot: if any individual package's time bounds exceed the slot boundaries, conflict detection applies per `slotConflictMode`.
- **FR-026**: The component MUST apply a `data-status` HTML attribute to each task bar using the value of `GanttTask.status`. The component MUST expose CSS custom properties for each status variant (`--gantt-bar-color-planned`, `--gantt-bar-color-committed`, etc.) so consumers can style statuses without render props. The component provides sensible defaults (e.g., `planned` = dashed border + reduced opacity, `committed` = solid filled bar).

### Key Entities

- **GanttTask**: A schedulable unit with unique `id`, display `name`, `start` date, `end` date, optional `progress` (0–100), optional `type` (`task` | `milestone` | `project`), optional `status` (consumer-defined string, e.g. `'planned'` | `'committed'`; component applies it as `data-status` attribute for CSS targeting), optional `dependencies` (array of task IDs), optional `metadata` (arbitrary consumer data passed through render props; used to store reference to originating source entity).
- **GanttConfig**: Display configuration controlling `viewMode`, `locale`, `readonly` flag, `showProgress` toggle, and `slotConflictMode` (`'warn'` | `'block'` | `'allow'`).
- **GanttCallbacks**: Event handler map — `onTaskClick(task)`, `onTaskChange(task)`, `onTaskCreate(partialTask)`.
- **GanttRenderProps**: Optional render overrides — `renderTaskBar(task, defaultProps)`, `renderSidebarRow(task, defaultProps)`, and `renderSourceItem(item)` for entities in the source panel.
- **SourceItem\<T\>**: A generic consumer-defined planning entity (work package, flight leg, maintenance order, etc.) with a planned time range and domain-specific metadata. The component is type-agnostic; the consumer provides the type parameter `T`.
- **Timeline**: Scrollable canvas area where bars are drawn. Width determined by the date range of all tasks plus configurable padding.
- **Sidebar**: Fixed-width left panel listing task names, aligned row-by-row with the timeline.
- **GanttSlot**: An airport-allocated time window for a flight's arrival or departure operation. Rendered as a fixed, non-draggable container on the timeline row. Has `id`, `flightId`, `start`, `end`, `operation` (`arrival` | `departure`), and optional `metadata`. Work packages can be placed inside a slot; the slot itself cannot be moved by the user.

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
- **SC-010**: A dispatcher can drag a work package from the source panel onto a slot and see the result reflected on the timeline within 100ms of mouse release.
- **SC-011**: When `slotConflictMode: 'block'`, dropping an oversized work package onto a slot returns the item to the source panel with a visual conflict indicator — no partial state is left on the timeline.
- **SC-012**: Tasks with `status: 'planned'` and `status: 'committed'` are visually distinguishable using only CSS custom property overrides, without any render prop customisation.

---

## Clarifications

### Session 2026-02-17

- Q: Что такое «слот» в контексте данного компонента? → A: Airport slot — фиксированное временное окно, выделенное аэропортом рейсу для операции прибытия или вылета в конкретную дату. Слот отображается как неизменяемый временной контейнер на таймлайне; работ-пакеты назначаются внутри него.
- Q: Как визуально отличаются «плановая» и «реальная» задача? → A: Через поле `status` (строка) в `GanttTask` — консьюмер задаёт значения (`'planned'`, `'committed'` и любые свои). Компонент проставляет `data-status` атрибут на баре → стиль переопределяется через CSS custom properties (`--gantt-bar-color-planned`, `--gantt-bar-color-committed` и т.д.). Никакой логики «фиксации» внутри компонента — это ответственность консьюмера.
- Q: Может ли несколько работ-пакетов занимать один слот одновременно? → A: Да. Несколько пакетов в одном слоте разрешены и отображаются параллельными строками. Компонент отслеживает временну́ю нагрузку: если совокупное или индивидуальное время пакетов выходит за границы слота, применяется `slotConflictMode`.
- Q: Что происходит, когда работ-пакет не вписывается в слот по времени? → A: Поведение настраивается через `slotConflictMode`: `'warn'` — визуальная подсветка конфликта + вызов `onSlotConflict(task, slot)`, но размещение разрешено; `'block'` — drop запрещён, задача возвращается обратно; `'allow'` — конфликты игнорируются. По умолчанию `'warn'`.
- Q: Как внешняя сущность (работ-пакет, рейс и т.д.) попадает на таймлайн? → A: Компонент принимает `sourceItems: T[]` (generic тип, консьюмер определяет структуру). Пользователь перетаскивает элемент из списка исходных сущностей на таймлайн — компонент вызывает `onTaskCreate(sourceItem, droppedAt)`. Сущность имеет плановое время, которое меняется при перемещении на Ганте. Консьюмер решает, когда «зафиксировать» плановую задачу в реальный объект.

---

## Assumptions

- The consuming application owns and manages task state; the component is fully controlled (no internal task state).
- `start` and `end` are valid JavaScript `Date` instances; the component does not validate or parse date strings.
- The consumer is responsible for preventing circular dependency chains.
- Horizontal scrolling of the timeline is handled internally; the consumer sizes only the outer container.
- Timezone handling is the consumer's responsibility; the component uses dates as-is.
- A task with `start === end` is treated as a milestone visually, regardless of declared `type`.
- React 18 or higher is available as a peer dependency in the host project.

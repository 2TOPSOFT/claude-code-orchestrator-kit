# Component API Contract: GanttChart

**Version**: 0.1.0
**Package**: `@2topsoft/aviastra-gantt`
**Date**: 2026-02-17

---

## Public API Surface

### Primary Export

```typescript
import { GanttChart } from '@2topsoft/aviastra-gantt'
import type {
  GanttChartProps,
  GanttTask,
  GanttSlot,
  GanttConfig,
  GanttCallbacks,
  GanttRenderProps,
  GanttTaskType,
  GanttViewMode,
  GanttLocale,
  GanttSlotConflictMode,
} from '@2topsoft/aviastra-gantt'
```

---

## GanttChart Props

### Required

| Prop | Type | Description |
|------|------|-------------|
| `tasks` | `GanttTask[]` | Tasks to display. Empty array → empty state shown |

### Optional — Data

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `slots` | `GanttSlot[]` | `[]` | Airport time slots. Rendered as fixed containers |
| `sourceItems` | `T[]` | `[]` | External planning entities for drag-from-panel |

### Optional — Config

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `config.viewMode` | `GanttViewMode` | `'day'` | Timeline scale |
| `config.locale` | `GanttLocale` | `'ru'` | Language for dates and labels |
| `config.readonly` | `boolean` | `false` | Disables all interactions |
| `config.showProgress` | `boolean` | `true` | Show progress fill in bars |
| `config.slotConflictMode` | `GanttSlotConflictMode` | `'warn'` | Conflict behavior |

### Optional — Callbacks

| Prop | Signature | Fires when |
|------|-----------|-----------|
| `callbacks.onTaskClick` | `(task: GanttTask) => void` | User clicks a task bar or sidebar row |
| `callbacks.onTaskChange` | `(task: GanttTask) => void` | Task bar dragged to new position |
| `callbacks.onTaskCreate` | `(sourceItem: T, droppedAt: Date) => void` | Source item dropped on timeline |
| `callbacks.onSlotConflict` | `(task: GanttTask, slot: GanttSlot) => void` | Task placed outside slot bounds (when `slotConflictMode: 'warn'`) |

### Optional — Render Props

| Prop | Signature | Replaces |
|------|-----------|---------|
| `renderProps.renderTaskBar` | `(task, defaultProps) => ReactNode` | Default task bar |
| `renderProps.renderSidebarRow` | `(task, defaultProps) => ReactNode` | Default sidebar label |
| `renderProps.renderSourceItem` | `(item: T) => ReactNode` | Default source panel item |

### Optional — Styling

| Prop | Type | Description |
|------|------|-------------|
| `className` | `string` | CSS class on root element |
| `style` | `CSSProperties` | Inline styles on root element |

---

## GanttTask Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | `string` | ✓ | Unique identifier |
| `name` | `string` | ✓ | Display label |
| `start` | `Date` | ✓ | Start date/time |
| `end` | `Date` | ✓ | End date/time. Equal to start → renders as milestone |
| `progress` | `number` | — | Completion 0–100. Clamped if out of range |
| `type` | `GanttTaskType` | — | `'task'` \| `'milestone'` \| `'project'`. Default `'task'` |
| `status` | `string` | — | Consumer-defined. Applied as `data-status` attribute |
| `dependencies` | `string[]` | — | IDs of tasks this one depends on |
| `metadata` | `Record<string, unknown>` | — | Arbitrary consumer data. Store `sourceItem` ref here |

---

## GanttSlot Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | `string` | ✓ | Unique identifier |
| `flightId` | `string` | ✓ | Associated flight |
| `start` | `Date` | ✓ | Slot window start |
| `end` | `Date` | ✓ | Slot window end |
| `operation` | `'arrival' \| 'departure'` | ✓ | Type of operation |
| `metadata` | `Record<string, unknown>` | — | Arbitrary consumer data |

---

## Enums / Literal Types

```typescript
type GanttViewMode = 'hour' | 'day' | 'week' | 'month' | 'year'
type GanttLocale   = 'ru' | 'en'
type GanttTaskType = 'task' | 'milestone' | 'project'
type GanttSlotConflictMode = 'warn' | 'block' | 'allow'
```

---

## CSS Custom Properties

See `data-model.md` → CSS Custom Properties Reference for full list.

Key properties:
- `--gantt-bar-color` — default task bar fill
- `--gantt-bar-color-planned` — planned task bar fill
- `--gantt-slot-bg` — slot container background
- `--gantt-row-height` — height of each row (default 40px)
- `--gantt-sidebar-width` — sidebar width (default 240px)

---

## Behavioral Contracts

1. **Controlled component**: GanttChart never mutates `tasks[]` or `slots[]`. All changes are reported via callbacks only.
2. **Generic type safety**: `sourceItems: T[]`, `onTaskCreate(item: T, ...)`, and `renderSourceItem(item: T)` all share the same generic `T`.
3. **Empty tasks**: If `tasks` is empty or omitted, empty state is rendered. Timeline grid is still visible.
4. **Readonly guard**: When `readonly: true`, no callbacks are called and no drag interactions occur.
5. **Status passthrough**: `GanttTask.status` is applied as `data-status` attribute verbatim. The component provides default styles only for `'planned'` and `'committed'`; all other values are styled by consumer CSS.
6. **Slot conflict**: Evaluated on drop and on drag-move while hovering a slot row. Fires once per drop, not continuously during drag.

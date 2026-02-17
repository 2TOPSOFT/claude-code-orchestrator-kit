# Data Model: Universal Gantt Chart Component

**Feature**: 001-gantt-chart-component
**Phase**: 1 — Design
**Date**: 2026-02-17

---

## Entity Map

```
GanttChartProps
├── tasks: GanttTask[]
├── slots?: GanttSlot[]
├── sourceItems?: T[]          ← generic, consumer-defined
├── config?: GanttConfig
├── callbacks?: GanttCallbacks<T>
├── renderProps?: GanttRenderProps<T>
├── className?: string
└── style?: CSSProperties

GanttTask
├── id: string                 ← unique, required
├── name: string               ← display label, required
├── start: Date                ← required
├── end: Date                  ← required; if === start → treated as milestone
├── progress?: number          ← 0–100, default 0
├── type?: GanttTaskType       ← 'task' | 'milestone' | 'project'
├── status?: string            ← consumer string; applied as data-status attr
├── dependencies?: string[]    ← array of other task IDs
└── metadata?: Record<string, unknown>  ← origin sourceItem ref goes here

GanttSlot
├── id: string
├── flightId: string
├── start: Date
├── end: Date
├── operation: 'arrival' | 'departure'
└── metadata?: Record<string, unknown>

GanttConfig
├── viewMode?: GanttViewMode   ← 'hour'|'day'|'week'|'month'|'year'; default 'day'
├── locale?: GanttLocale       ← 'ru'|'en'; default 'ru'
├── readonly?: boolean         ← default false
├── showProgress?: boolean     ← default true
└── slotConflictMode?: 'warn'|'block'|'allow'  ← default 'warn'

GanttCallbacks<T>
├── onTaskClick?: (task: GanttTask) => void
├── onTaskChange?: (task: GanttTask) => void
├── onTaskCreate?: (sourceItem: T, droppedAt: Date) => void
└── onSlotConflict?: (task: GanttTask, slot: GanttSlot) => void

GanttRenderProps<T>
├── renderTaskBar?: (task: GanttTask, defaultProps: TaskBarDefaultProps) => ReactNode
├── renderSidebarRow?: (task: GanttTask, defaultProps: SidebarRowDefaultProps) => ReactNode
└── renderSourceItem?: (item: T) => ReactNode
```

---

## TypeScript Type Definitions

### Core Types

```typescript
export type GanttTaskType = 'task' | 'milestone' | 'project'
export type GanttViewMode = 'hour' | 'day' | 'week' | 'month' | 'year'
export type GanttLocale = 'ru' | 'en'
export type GanttSlotConflictMode = 'warn' | 'block' | 'allow'

export interface GanttTask {
  id: string
  name: string
  start: Date
  end: Date
  progress?: number          // 0–100
  type?: GanttTaskType       // default: 'task'
  status?: string            // consumer-defined; applied as data-status attr
  dependencies?: string[]    // IDs of blocking tasks
  metadata?: Record<string, unknown>
}

export interface GanttSlot {
  id: string
  flightId: string
  start: Date
  end: Date
  operation: 'arrival' | 'departure'
  metadata?: Record<string, unknown>
}

export interface GanttConfig {
  viewMode?: GanttViewMode
  locale?: GanttLocale
  readonly?: boolean
  showProgress?: boolean
  slotConflictMode?: GanttSlotConflictMode
}

export interface GanttCallbacks<T = unknown> {
  onTaskClick?: (task: GanttTask) => void
  onTaskChange?: (task: GanttTask) => void
  onTaskCreate?: (sourceItem: T, droppedAt: Date) => void
  onSlotConflict?: (task: GanttTask, slot: GanttSlot) => void
}

export interface TaskBarDefaultProps {
  style: CSSProperties
  className: string
  'data-status'?: string
}

export interface SidebarRowDefaultProps {
  style: CSSProperties
  className: string
}

export interface GanttRenderProps<T = unknown> {
  renderTaskBar?: (task: GanttTask, defaultProps: TaskBarDefaultProps) => ReactNode
  renderSidebarRow?: (task: GanttTask, defaultProps: SidebarRowDefaultProps) => ReactNode
  renderSourceItem?: (item: T) => ReactNode
}

export interface GanttChartProps<T = unknown> {
  tasks: GanttTask[]
  slots?: GanttSlot[]
  sourceItems?: T[]
  config?: GanttConfig
  callbacks?: GanttCallbacks<T>
  renderProps?: GanttRenderProps<T>
  className?: string
  style?: CSSProperties
}
```

---

## State Transitions

### Task Lifecycle

```
sourceItem (external)
    │
    │  drag from SourcePanel → onTaskCreate(item, droppedAt)
    ▼
GanttTask { status: 'planned', metadata: { sourceRef: item } }
    │
    │  drag on timeline → onTaskChange(task)
    ▼
GanttTask { status: 'planned', start: newDate, end: newDate }
    │
    │  consumer commits → tasks prop updated
    ▼
GanttTask { status: 'committed' }
```

### Slot Conflict Resolution

```
task dropped on slot row
    │
    ├─ fits within slot bounds?
    │     YES → place normally
    │     NO  → check slotConflictMode
    │               'allow'  → place, no callback
    │               'warn'   → place + onSlotConflict(task, slot) + visual highlight
    │               'block'  → cancel drop, return to SourcePanel
    │
    └─ task already placed, then moved outside slot?
              → same slotConflictMode logic applies
```

---

## Validation Rules

| Field | Rule |
|-------|------|
| `GanttTask.id` | Must be unique within `tasks[]`. Duplicates: last one wins + console.warn |
| `GanttTask.start` | Must be a valid Date. Invalid: console.warn + skip rendering |
| `GanttTask.end` | Must be a valid Date. If `end < start`: render zero-width bar + console.warn |
| `GanttTask.progress` | Clamped to 0–100. Out of range: console.warn + clamp |
| `GanttSlot.start/end` | Must be valid Dates. Invalid slot: skipped with console.warn |
| `sourceItems` | No internal validation — consumer responsibility |

---

## CSS Custom Properties Reference

```css
/* Bar colors by status */
--gantt-bar-color: #3b82f6;                  /* default task */
--gantt-bar-color-planned: transparent;       /* planned: dashed border */
--gantt-bar-color-committed: #3b82f6;
--gantt-bar-border-planned: 2px dashed #3b82f6;
--gantt-bar-opacity-planned: 0.7;

/* Slot */
--gantt-slot-bg: #fef3c7;
--gantt-slot-border: #f59e0b;
--gantt-slot-conflict-bg: #fee2e2;

/* Milestone */
--gantt-milestone-color: #8b5cf6;

/* Dependencies */
--gantt-arrow-color: #6b7280;
--gantt-arrow-width: 1.5px;

/* Layout */
--gantt-row-height: 40px;
--gantt-header-height: 48px;
--gantt-sidebar-width: 240px;
--gantt-font-size: 13px;
--gantt-grid-color: #e5e7eb;
```

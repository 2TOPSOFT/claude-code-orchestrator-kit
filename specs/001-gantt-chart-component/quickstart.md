# Quickstart: @2topsoft/aviastra-gantt

## Install

```bash
npm install @2topsoft/aviastra-gantt
```

## Minimal Usage

```tsx
import { GanttChart } from '@2topsoft/aviastra-gantt'
import type { GanttTask } from '@2topsoft/aviastra-gantt'

const tasks: GanttTask[] = [
  { id: '1', name: 'Flight SU-1234 Prep', start: new Date('2026-02-17T08:00'), end: new Date('2026-02-17T09:30'), progress: 0 },
  { id: '2', name: 'Boarding', start: new Date('2026-02-17T09:30'), end: new Date('2026-02-17T10:00'), dependencies: ['1'] },
]

export function SchedulePage() {
  return (
    <GanttChart
      tasks={tasks}
      config={{ viewMode: 'day', locale: 'en' }}
      callbacks={{ onTaskClick: (t) => console.log(t) }}
    />
  )
}
```

---

## With Airport Slots

```tsx
import { GanttChart } from '@2topsoft/aviastra-gantt'
import type { GanttTask, GanttSlot } from '@2topsoft/aviastra-gantt'

const slots: GanttSlot[] = [
  { id: 'slot-1', flightId: 'SU-1234', start: new Date('2026-02-17T10:00'), end: new Date('2026-02-17T10:30'), operation: 'departure' },
]

<GanttChart
  tasks={tasks}
  slots={slots}
  config={{ slotConflictMode: 'warn' }}
  callbacks={{
    onSlotConflict: (task, slot) => alert(`Task "${task.name}" exceeds slot bounds`),
  }}
/>
```

---

## With Work Package Scheduling (sourceItems)

```tsx
interface WorkPackage {
  id: string
  title: string
  plannedDuration: number  // minutes
  type: 'refuel' | 'clean' | 'load'
}

const workPackages: WorkPackage[] = [
  { id: 'wp-1', title: 'Refuelling SU-1234', plannedDuration: 20, type: 'refuel' },
  { id: 'wp-2', title: 'Cabin cleaning',     plannedDuration: 30, type: 'clean' },
]

function DispatchPage() {
  const [tasks, setTasks] = useState<GanttTask[]>([])

  return (
    <GanttChart<WorkPackage>
      tasks={tasks}
      slots={slots}
      sourceItems={workPackages}
      config={{ slotConflictMode: 'warn' }}
      renderProps={{
        renderSourceItem: (wp) => (
          <div className="source-item">
            <span>{wp.title}</span>
            <span>{wp.plannedDuration}min</span>
          </div>
        ),
      }}
      callbacks={{
        onTaskCreate: (wp, droppedAt) => {
          // Consumer builds the task from the source item
          const newTask: GanttTask = {
            id: `task-${wp.id}`,
            name: wp.title,
            start: droppedAt,
            end: new Date(droppedAt.getTime() + wp.plannedDuration * 60_000),
            status: 'planned',
            metadata: { sourceRef: wp },  // keep reference
          }
          setTasks(prev => [...prev, newTask])
        },
        onTaskChange: (updated) => {
          setTasks(prev => prev.map(t => t.id === updated.id ? updated : t))
        },
      }}
    />
  )
}
```

---

## Planned → Committed Status

```tsx
// Visual distinction is CSS-only — no prop changes needed:
<style>{`
  [data-status="planned"] {
    border: 2px dashed var(--gantt-bar-color);
    background: transparent;
    opacity: 0.7;
  }
  [data-status="committed"] {
    background: var(--gantt-bar-color);
    opacity: 1;
  }
`}</style>

// Commit a task:
callbacks={{
  onTaskClick: (task) => {
    if (task.status === 'planned') {
      setTasks(prev => prev.map(t =>
        t.id === task.id ? { ...t, status: 'committed' } : t
      ))
    }
  }
}}
```

---

## Theming

```css
/* Override in your app's global CSS */
:root {
  --gantt-bar-color: #0ea5e9;        /* sky-500 */
  --gantt-slot-bg: #fef9c3;          /* yellow-100 */
  --gantt-row-height: 48px;
  --gantt-sidebar-width: 280px;
  --gantt-font-size: 14px;
}
```

---

## Custom Task Bar

```tsx
<GanttChart
  tasks={tasks}
  renderProps={{
    renderTaskBar: (task, defaultProps) => (
      <div {...defaultProps} className={`${defaultProps.className} my-custom-bar`}>
        <span>{task.name}</span>
        {task.metadata?.flightId && <Badge>{String(task.metadata.flightId)}</Badge>}
      </div>
    ),
  }}
/>
```

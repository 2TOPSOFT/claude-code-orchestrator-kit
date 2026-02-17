# Research: Universal Gantt Chart Component

**Phase**: 0 — Library-First Search
**Date**: 2026-02-17

---

## Decision 1: Drag-and-Drop

**Decision**: `@dnd-kit/core` v8.x

**Rationale**: React 19 native (hooks-only, no legacy APIs). Accessibility-first with full ARIA and keyboard navigation — satisfies SC-005 (WCAG 2.1 AA). Supports constrained dragging (horizontal-only on timeline axis). Handles 500+ draggable items without layout thrashing. Active maintenance (~weekly commits).

**Alternatives considered**:
- `react-beautiful-dnd` — unmaintained since 2021, no React 19 support, fails 500+ task performance
- `@hello-pangea/dnd` — fork of above, still limited by same architecture, smaller community

**Bundle**: ~45 KB gzipped

---

## Decision 2: Date Arithmetic

**Decision**: `date-fns` v4.x

**Rationale**: Immutable design (pure functions, always returns new Date — no mutation bugs). Tree-shakeable (Vite 7 eliminates unused functions). 8M+ weekly downloads. Built-in `ru` and `en` locale objects satisfy FR-013. TypeScript-first with excellent inference.

Key functions used: `format`, `addDays/Weeks/Months/Hours`, `differenceInDays/Hours`, `isWithinInterval`, `startOfDay/Week/Month`.

**Alternatives considered**:
- `dayjs` — lighter (2 KB), but plugin system adds complexity for dense date math; locale support less ergonomic
- Native `Date` API — no immutability, no locale, high maintenance burden for 500+ task rendering

**Bundle**: ~13 KB gzipped (after tree-shaking)

---

## Decision 3: Virtual Scrolling

**Decision**: `@tanstack/virtual` v3.x

**Rationale**: Dynamic row height support via `measureElement` — required because slot rows with multiple parallel work packages have variable heights. React 19 optimized (modern hooks, concurrent-mode aware). Works for both vertical (rows) and horizontal (timeline columns) virtualization. Handles 500+ rows well within performance targets.

**Alternatives considered**:
- `react-window` — fixed-height focus, dynamic height bolted on; older API patterns
- `react-virtual` — predecessor to @tanstack/virtual, deprecated by maintainers

**Bundle**: ~15 KB gzipped

---

## Decision 4: Dependency Arrow Connectors (SVG)

**Decision**: Custom utility (`src/utils/arrowPath.ts`), ~40 lines

**Rationale**: Arrow paths between Gantt bars are simple SVG bezier curves. No library needed — path calculation is a single formula using start/end coordinates. Using `leader-line` or similar would add >20 KB for functionality achievable in ~40 lines.

---

## Decision 5: Existing Gantt Library Evaluation

**Decision**: Build custom — no existing library covers the full requirements

| Library | Slots | SourceItems panel | slotConflictMode | Generic T | Verdict |
|---------|-------|-------------------|------------------|-----------|---------|
| gantt-task-react | ✗ | ✗ | ✗ | ✗ | Rejected |
| @frappe/gantt | ✗ | ✗ | ✗ | ✗ | Rejected (vanilla JS) |
| @dhtmlx/gantt | Partial | ✗ | ✗ | ✗ | Rejected (commercial, non-React) |
| @bryntum/gantt | ✓ | Partial | ✗ | ✗ | Rejected (commercial) |

**Conclusion**: Custom build required. The slot-based aviation scheduling model with generic source entities is domain-specific and not covered by any open-source Gantt library.

---

## Total Bundle Impact

| Library | Size (gzip) |
|---------|------------|
| @dnd-kit/core | ~45 KB |
| date-fns (tree-shaken) | ~13 KB |
| @tanstack/virtual | ~15 KB |
| **Total** | **~73 KB** |

Within SC-006 limit of 80 KB ✓

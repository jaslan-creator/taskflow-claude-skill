# TaskFlow Component Reference

**Quick reference for components, hooks, and utilities**

---

## Main Components

### DashboardClient
**Path:** `src/components/dashboard/DashboardClient.tsx`
**Props:** `{ user: AuthUser }`
**Description:** Main container component that orchestrates the entire dashboard

### KanbanBoard
**Path:** `src/components/dashboard/KanbanBoard.tsx`
**Description:** Drag & drop board with three columns (Todo, In Progress, Done)
**Dependencies:** `@dnd-kit/core`, `@dnd-kit/sortable`

### CalendarView
**Path:** `src/components/dashboard/CalendarView.tsx`
**Description:** Monthly calendar grid showing tasks by due date

### TaskModal
**Path:** `src/components/task/TaskModal.tsx`
**Description:** Create/edit task form with subtasks and assignees

---

## Hooks

### useTasks()
**Returns:** `{ tasks, loading, addTask, updateTask, deleteTask, cycleStatus, fetchTasks }`
**Description:** Main task CRUD operations with optimistic updates

### useCategories()
**Returns:** `{ categories, loading, refetch }`
**Description:** Category list with manual refetch

### useUsers()
**Returns:** `{ users, loading }`
**Description:** User list for task assignment

---

## Utilities

### filterTasks(tasks, filters)
**Path:** `src/lib/taskUtils.ts`
**Description:** Apply all filters (status, priority, category, date, search)

### exportAsCSV(tasks)
**Path:** `src/lib/exportUtils.ts`
**Description:** Convert tasks to CSV format

---

## API Endpoints

- `GET /api/tasks` - List all tasks
- `POST /api/tasks` - Create task
- `PATCH /api/tasks/[id]` - Update task
- `DELETE /api/tasks/[id]` - Delete task
- `GET /api/categories` - List categories
- `POST /api/categories` - Create category

---

**For complete documentation:**
https://github.com/jaslan-creator/taskflow-app/blob/main/CLAUDE.md

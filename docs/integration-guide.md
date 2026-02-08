# TaskFlow Integration Guide

**Quick reference for the TaskFlow Setup Skill**

This document provides simplified integration instructions optimized for AI assistants.

---

## Integration Summary

TaskFlow integration involves:
1. ✅ Copy 44 files (~115 KB)
2. ✅ Merge Prisma schema (6 models)
3. ✅ Install 3 dependencies
4. ✅ Create 1-2 page routes
5. ✅ Run database migrations

**Time:** 10-15 minutes

---

## File Copy Manifest

### Types (3 files, ~3 KB)
```
taskflow/src/types/task.ts       → target/src/types/task.ts
taskflow/src/types/filters.ts    → target/src/types/filters.ts
taskflow/src/types/user.ts       → target/src/types/user.ts
```

### Utils (5 files, ~10 KB)
```
taskflow/src/lib/taskUtils.ts     → target/src/lib/taskUtils.ts
taskflow/src/lib/calendarUtils.ts → target/src/lib/calendarUtils.ts
taskflow/src/lib/exportUtils.ts   → target/src/lib/exportUtils.ts
taskflow/src/lib/constants.ts     → target/src/lib/constants.ts
taskflow/src/lib/utils.ts         → target/src/lib/utils.ts (skip if exists)
```

### Hooks (6 files, ~12 KB)
```
taskflow/src/hooks/useTasks.ts      → target/src/hooks/useTasks.ts
taskflow/src/hooks/useCategories.ts → target/src/hooks/useCategories.ts
taskflow/src/hooks/useUsers.ts      → target/src/hooks/useUsers.ts
taskflow/src/hooks/useSearch.ts     → target/src/hooks/useSearch.ts
taskflow/src/hooks/useModal.ts      → target/src/hooks/useModal.ts
taskflow/src/hooks/useMobileNav.ts  → target/src/hooks/useMobileNav.ts
```

### Components (18 files, ~56 KB)

**UI (3 files):**
```
taskflow/src/components/ui/Button.tsx        → target/src/components/ui/Button.tsx
taskflow/src/components/ui/ConfirmDialog.tsx → target/src/components/ui/ConfirmDialog.tsx
taskflow/src/components/ui/SearchInput.tsx   → target/src/components/ui/SearchInput.tsx
```

**Task (3 files):**
```
taskflow/src/components/task/ → target/src/components/task/
  - TaskModal.tsx
  - TaskCard.tsx
  - TaskForm.tsx
```

**Dashboard (3 files):**
```
taskflow/src/components/dashboard/ → target/src/components/dashboard/
  - DashboardClient.tsx
  - KanbanBoard.tsx
  - CalendarView.tsx
```

**Layout (3 files):**
```
taskflow/src/components/layout/ → target/src/components/layout/
  - Header.tsx
  - Sidebar.tsx
  - MobileNav.tsx
```

**Category (1 file):**
```
taskflow/src/components/category/ → target/src/components/category/
  - CategoryManager.tsx
```

**Team (2 files - optional):**
```
taskflow/src/components/team/ → target/src/components/team/
  - TeamPageClient.tsx
  - TeamMemberCard.tsx
```

**Auth (1 file - Supabase only):**
```
taskflow/src/components/auth/ → target/src/components/auth/
  - UserMenu.tsx
```

### API Routes (9 files, ~30 KB)
```
taskflow/src/app/api/ → target/src/app/api/
├── tasks/
│   ├── route.ts
│   └── [id]/
│       ├── route.ts
│       ├── activities/route.ts
│       └── subtasks/
│           ├── route.ts
│           └── [subtaskId]/route.ts
├── categories/
│   ├── route.ts
│   └── [id]/route.ts
└── users/
    └── route.ts
```

---

## Prisma Schema Models

Copy these 6 models to target's `prisma/schema.prisma`:

### 1. User (extend if exists)
```prisma
model User {
  id          String   @id @default(cuid())
  email       String   @unique
  name        String
  avatarUrl   String?
  isGuest     Boolean  @default(false)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  tasks         Task[]
  categories    Category[]
  assignedTasks TaskAssignee[]
}
```

**If User exists:** Only add relations (tasks, categories, assignedTasks)

### 2. Task
```prisma
model Task {
  id          String      @id @default(cuid())
  title       String
  description String      @default("")
  status      String      @default("todo")
  priority    String      @default("medium")
  dueDate     DateTime?
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt
  userId      String
  categoryId  String?

  user        User            @relation(fields: [userId], references: [id], onDelete: Cascade)
  category    Category?       @relation(fields: [categoryId], references: [id], onDelete: SetNull)
  subtasks    Subtask[]
  assignees   TaskAssignee[]
  activities  TaskActivity[]

  @@index([userId])
  @@index([categoryId])
  @@index([status])
  @@index([dueDate])
}
```

### 3. Category
```prisma
model Category {
  id        String   @id @default(cuid())
  name      String
  color     String   @default("#8b5cf6")
  icon      String   @default("📁")
  userId    String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  user  User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  tasks Task[]

  @@unique([userId, name])
  @@index([userId])
}
```

### 4. Subtask
```prisma
model Subtask {
  id        String   @id @default(cuid())
  title     String
  completed Boolean  @default(false)
  order     Int      @default(0)
  taskId    String
  createdAt DateTime @default(now())

  task Task @relation(fields: [taskId], references: [id], onDelete: Cascade)

  @@index([taskId])
}
```

### 5. TaskAssignee
```prisma
model TaskAssignee {
  id        String   @id @default(cuid())
  taskId    String
  userId    String
  createdAt DateTime @default(now())

  task Task @relation(fields: [taskId], references: [id], onDelete: Cascade)
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([taskId, userId])
  @@index([taskId])
  @@index([userId])
}
```

### 6. TaskActivity
```prisma
model TaskActivity {
  id        String   @id @default(cuid())
  taskId    String
  action    String
  details   String?
  createdAt DateTime @default(now())

  task Task @relation(fields: [taskId], references: [id], onDelete: Cascade)

  @@index([taskId])
}
```

---

## Dependencies

**Required:**
```json
{
  "@dnd-kit/core": "^6.3.1",
  "@dnd-kit/sortable": "^10.0.0",
  "@dnd-kit/utilities": "^3.2.2"
}
```

**Optional (PWA):**
```json
{
  "@serwist/next": "^9.5.5",
  "serwist": "^9.5.5"
}
```

---

## Page Templates

### Dashboard Page

**Location:** `src/app/[route]/page.tsx` (e.g., `src/app/tasks/page.tsx`)

**NextAuth:**
```typescript
import { redirect } from "next/navigation"
import { getServerSession } from "next-auth"
import { authOptions } from "@/lib/auth"
import { DashboardClient } from "@/components/dashboard/DashboardClient"

export default async function TasksPage() {
  const session = await getServerSession(authOptions)
  if (!session?.user) redirect("/login")

  const user = {
    id: session.user.id,
    email: session.user.email!,
    name: session.user.name!,
    avatarUrl: session.user.image,
    isGuest: false,
  }

  return <DashboardClient user={user} />
}
```

**Supabase:**
```typescript
import { redirect } from "next/navigation"
import { createClient } from "@/lib/supabase"
import { DashboardClient } from "@/components/dashboard/DashboardClient"

export default async function TasksPage() {
  const supabase = createClient()
  const { data: { user: authUser } } = await supabase.auth.getUser()
  if (!authUser) redirect("/")

  const user = {
    id: authUser.id,
    email: authUser.email!,
    name: authUser.user_metadata?.name || authUser.email!,
    avatarUrl: authUser.user_metadata?.avatar_url,
    isGuest: authUser.is_anonymous || false,
  }

  return <DashboardClient user={user} />
}
```

**Clerk:**
```typescript
import { redirect } from "next/navigation"
import { currentUser } from "@clerk/nextjs"
import { DashboardClient } from "@/components/dashboard/DashboardClient"

export default async function TasksPage() {
  const clerkUser = await currentUser()
  if (!clerkUser) redirect("/sign-in")

  const user = {
    id: clerkUser.id,
    email: clerkUser.emailAddresses[0]?.emailAddress || "",
    name: `${clerkUser.firstName} ${clerkUser.lastName}`,
    avatarUrl: clerkUser.imageUrl,
    isGuest: false,
  }

  return <DashboardClient user={user} />
}
```

### Team Page (Optional)

**Location:** `src/app/[route]/team/page.tsx`

Same auth logic as dashboard, but render:
```typescript
return <TeamPageClient user={user} />
```

---

## Post-Installation Commands

```bash
# Generate Prisma client
npx prisma generate

# Push schema to database
npx prisma db push

# Verify tables in Prisma Studio
npx prisma studio

# Start dev server
npm run dev
```

---

## Verification Checklist

After installation, verify:

- [ ] All files copied (44 total)
- [ ] Prisma client generated without errors
- [ ] Database tables created (Task, Category, Subtask, TaskAssignee, TaskActivity)
- [ ] TypeScript compiles: `npx tsc --noEmit`
- [ ] API route works: `curl http://localhost:3000/api/tasks?userId=test` returns `[]`
- [ ] Dashboard loads at configured route
- [ ] Can create task via "New Task" button
- [ ] Drag & drop works between columns
- [ ] Filters work in sidebar

---

## Common Issues

### Import Path Errors
**Error:** `Cannot find module '@/lib/prisma'`
**Fix:** Update import in API routes to match your app's Prisma client path

### Tailwind Not Applying
**Error:** TaskFlow components have no styles
**Fix:** Add to `tailwind.config.js`:
```js
content: [
  "./src/components/**/*.{ts,tsx}",
  "./src/app/**/*.{ts,tsx}",
]
```

### Database Connection Failed
**Error:** Prisma can't connect
**Fix:** Verify `DATABASE_URL` in `.env` is correct

---

## Source Repository

All files are available at:
**https://github.com/jaslan-creator/taskflow-app**

Direct file access:
```
https://raw.githubusercontent.com/jaslan-creator/taskflow-app/main/[file-path]
```

---

**For detailed documentation, see:**
- Full integration guide: `/CLAUDE.md`
- Component catalog: `/docs/COMPONENT_CATALOG.md`
- Technical spec: `/docs/TECHNICAL_SPEC.md`

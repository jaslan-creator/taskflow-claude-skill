# TaskFlow Claude Skill

**One-command integration of TaskFlow task management system into your Next.js app**

---

## What is This?

A Claude Code skill that automates the integration of [TaskFlow](https://github.com/jaslan-creator/taskflow-app) - a complete task management system with Kanban boards, calendar view, team collaboration, and more.

Instead of manually copying 44 files, this skill does it all with a single command:

```bash
/taskflow-setup
```

---

## Features

✅ **Automated Setup** - Copy all files, install dependencies, configure database
✅ **Guided Configuration** - Interactive prompts for auth system, routes, features
✅ **Auth System Detection** - Auto-detects NextAuth, Supabase, or Clerk
✅ **Progress Tracking** - Visual progress bar through 13 installation phases
✅ **Verification** - Automatically tests installation before declaring success
✅ **Safe** - Asks before overwriting files, provides rollback options

---

## Installation

### Using Claude Code CLI

```bash
# Install the skill
claude skill add github:jaslan-creator/taskflow-claude-skill

# Verify installation
claude skill list
```

### Manual Installation

```bash
# Clone to your Claude skills directory
cd ~/.claude/skills
git clone https://github.com/jaslan-creator/taskflow-claude-skill.git

# Or copy directly
cp -r taskflow-claude-skill ~/.claude/skills/
```

---

## Usage

### Basic Installation

```bash
/taskflow-setup
```

The skill will:
1. ✅ Verify your environment (Next.js 16+, Prisma 7+, Node 18+)
2. ✅ Ask configuration questions (auth system, route path, features)
3. ✅ Install dependencies (`@dnd-kit/core`, etc.)
4. ✅ Copy 44 files (~115 KB) to your project
5. ✅ Merge Prisma schema (6 models)
6. ✅ Create dashboard page with auth integration
7. ✅ Run database migrations
8. ✅ Verify installation
9. ✅ Show next steps

**Time:** 10-15 minutes

---

### Advanced Usage

**With flags:**
```bash
# Specify auth system and route
/taskflow-setup --auth=supabase --route=/dashboard/tasks

# Include PWA support
/taskflow-setup --pwa

# Skip team page
/taskflow-setup --team=false

# Skip environment checks (faster, but risky)
/taskflow-setup --skip-checks
```

---

## Commands

### `/taskflow-setup`
Main installation command. Sets up TaskFlow in your Next.js app.

**Options:**
- `--auth` - Auth system: `nextauth`, `supabase`, `clerk`, or `custom`
- `--route` - Dashboard route path (default: `/tasks`)
- `--pwa` - Include PWA support (default: `false`)
- `--team` - Include team page (default: `true`)
- `--skip-checks` - Skip environment verification (default: `false`)

**Example:**
```bash
/taskflow-setup --auth=clerk --route=/app/tasks --pwa
```

---

### `/taskflow-check`
Verify your environment is compatible with TaskFlow without installing anything.

**Output:**
```
✅ Next.js 16.1.6 (compatible)
✅ Prisma 7.3.0 (compatible)
✅ Node.js 20.11.0 (compatible)
✅ Auth: Supabase detected
❌ TaskFlow: Not installed

Your environment is ready!
```

---

### `/taskflow-upgrade`
Upgrade existing TaskFlow installation to a newer version.

**Usage:**
```bash
# Upgrade to latest
/taskflow-upgrade

# Upgrade to specific version
/taskflow-upgrade --version=1.1.0
```

Shows changelog and asks for confirmation before upgrading.

---

### `/taskflow-remove`
Uninstall TaskFlow from your project.

**Usage:**
```bash
# Remove TaskFlow (keep database)
/taskflow-remove

# Remove TaskFlow + drop database tables
/taskflow-remove --keep-data=false
```

Asks for confirmation before deleting files.

---

## What Gets Installed

### Files (44 total, ~115 KB)

```
src/
├── types/                    # 3 files - TypeScript types
├── lib/                      # 5 files - Utilities
├── hooks/                    # 6 files - React hooks
├── components/
│   ├── ui/                   # 3 files - Base components
│   ├── task/                 # 3 files - Task components
│   ├── dashboard/            # 3 files - Dashboard views
│   ├── layout/               # 3 files - Layout components
│   ├── category/             # 1 file - Category manager
│   ├── team/                 # 2 files - Team page (optional)
│   └── auth/                 # 1 file - User menu (Supabase only)
└── app/
    ├── api/
    │   ├── tasks/            # 5 files - Task API
    │   ├── categories/       # 2 files - Category API
    │   └── users/            # 1 file - Users API
    └── [route]/
        ├── page.tsx          # Dashboard page
        └── team/page.tsx     # Team page (optional)
```

### Prisma Models (6 models)
- User (extends existing or creates new)
- Task
- Category
- Subtask
- TaskAssignee
- TaskActivity

### Dependencies (3-5 packages)
- `@dnd-kit/core` (required)
- `@dnd-kit/sortable` (required)
- `@dnd-kit/utilities` (required)
- `@serwist/next` (optional, for PWA)
- `serwist` (optional, for PWA)

---

## Requirements

- **Next.js:** 16.0.0 or higher
- **Node.js:** 18.0.0 or higher
- **Prisma:** 7.0.0 or higher
- **React:** 19.0.0 or higher

**Optional:**
- NextAuth, Supabase, or Clerk for authentication

---

## Supported Auth Systems

The skill automatically adapts page templates for your auth system:

✅ **NextAuth.js** - Uses `getServerSession()`
✅ **Supabase Auth** - Uses `createClient().auth.getUser()`
✅ **Clerk** - Uses `currentUser()`
✅ **Custom** - Provides template with TODO comments

---

## After Installation

Once setup completes, you'll have:

1. **Dashboard** at your configured route (e.g., `/tasks`)
2. **API Routes** at `/api/tasks`, `/api/categories`
3. **Database Tables** for tasks, categories, subtasks, assignees, activities
4. **Full Features:**
   - ✅ Kanban board with drag & drop
   - ✅ Calendar view
   - ✅ Advanced filters (status, priority, category, date, assignee, search)
   - ✅ Task export (CSV/JSON)
   - ✅ Multi-user assignment
   - ✅ Categories with colors
   - ✅ Subtasks with progress tracking
   - ✅ Activity logging
   - ✅ Team management page (optional)
   - ✅ PWA support (optional)

---

## Customization

After installation, you can customize:

### Colors
Edit `src/app/globals.css`:
```css
:root {
  --taskflow-primary: #7c3aed;  /* violet-600 */
  --taskflow-secondary: #4f46e5; /* indigo-600 */
}
```

### Status/Priority Config
Edit `src/lib/constants.ts`:
```typescript
export const STATUS_CONFIG = {
  todo: { label: "To Do", color: "bg-blue-100", ... },
  // ...
}
```

### Icons
All icons are inline SVG. Search for `<svg>` tags in components and replace.

---

## Troubleshooting

### Skill not found
```bash
# Verify skill is installed
claude skill list

# Reinstall if missing
claude skill add github:jaslan-creator/taskflow-claude-skill
```

### Installation fails
- Check error message in Claude's output
- Run `/taskflow-check` to verify environment
- Check GitHub Issues: https://github.com/jaslan-creator/taskflow-claude-skill/issues

### TypeScript errors after install
- Run `npx tsc --noEmit` to see errors
- Common fix: Update import paths in API routes to match your Prisma client location

### Tailwind not applying
Add to `tailwind.config.js`:
```js
content: [
  "./src/components/**/*.{ts,tsx}",
  "./src/app/**/*.{ts,tsx}",
]
```

---

## Examples

### Example 1: NextAuth + Team Page
```bash
/taskflow-setup --auth=nextauth --team
```

### Example 2: Supabase + PWA
```bash
/taskflow-setup --auth=supabase --pwa
```

### Example 3: Custom Route
```bash
/taskflow-setup --route=/dashboard/manage/tasks
```

### Example 4: Minimal Install
```bash
/taskflow-setup --team=false
```

---

## Documentation

- **TaskFlow Main Repo:** https://github.com/jaslan-creator/taskflow-app
- **Full Integration Guide:** https://github.com/jaslan-creator/taskflow-app/blob/main/CLAUDE.md
- **Component Catalog:** https://github.com/jaslan-creator/taskflow-app/blob/main/docs/COMPONENT_CATALOG.md
- **Technical Spec:** https://github.com/jaslan-creator/taskflow-app/blob/main/docs/TECHNICAL_SPEC.md

---

## Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## License

MIT © TaskFlow Team

---

## Support

- **Issues:** https://github.com/jaslan-creator/taskflow-claude-skill/issues
- **Discussions:** https://github.com/jaslan-creator/taskflow-claude-skill/discussions
- **TaskFlow Issues:** https://github.com/jaslan-creator/taskflow-app/issues

---

## What is TaskFlow?

TaskFlow is a production-ready task management system for Next.js with:
- 🎯 Kanban board with drag & drop
- 📅 Calendar view
- 🎨 Categories with colors
- 👥 Multi-user assignment
- 📊 Team analytics
- 📤 Export (CSV/JSON)
- 🔍 Advanced filtering
- 📱 Mobile-first responsive
- 🚀 PWA support

**Live Demo:** https://taskflow-app-flame.vercel.app

---

**Made with ❤️ by the TaskFlow team**

Install in your Next.js app: `/taskflow-setup`

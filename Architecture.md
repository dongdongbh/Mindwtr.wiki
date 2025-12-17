# Architecture

Technical architecture and design decisions for Mindwtr.

---

## Overview

Mindwtr is a cross-platform GTD application with:

- **Desktop app** — Tauri v2 (Rust + React)
- **Mobile app** — React Native + Expo
- **Shared core** — TypeScript business logic package

```
┌─────────────────────────────────────────────────────────┐
│                       User Interface                      │
├─────────────────────────────┬───────────────────────────┤
│      Desktop (Tauri)        │      Mobile (Expo)        │
│   React + Vite + Tailwind   │  React Native + NativeWind│
├─────────────────────────────┴───────────────────────────┤
│                     @mindwtr/core                        │
│    Zustand Store · Types · i18n · Utils · Sync          │
├─────────────────────────────┬───────────────────────────┤
│    Tauri FS (Rust)          │     AsyncStorage          │
│    Local JSON file          │     App storage           │
└─────────────────────────────┴───────────────────────────┘
```

---

## Monorepo Structure

The project uses a monorepo with Bun workspaces:

```
Mindwtr/
├── apps/
│   ├── desktop/         # Tauri app
│   └── mobile/          # Expo app
├── packages/
│   └── core/            # Shared business logic
└── package.json         # Workspace root
```

### Benefits

- Shared code between platforms
- Single version of dependencies
- Unified testing and CI
- Easier refactoring

---

## Core Package (`@mindwtr/core`)

The core package contains all shared business logic:

### Modules

| Module          | Purpose                                     |
| --------------- | ------------------------------------------- |
| `store.ts`      | Zustand state store with all actions        |
| `types.ts`      | TypeScript interfaces (Task, Project, etc.) |
| `i18n.ts`       | Translation strings (en, zh)                |
| `contexts.ts`   | Preset contexts and tags                    |
| `quick-add.ts`  | Natural language task parser                |
| `recurrence.ts` | Recurring task logic                        |
| `sync.ts`       | Data merge utilities                        |
| `date.ts`       | Safe date parsing utilities                 |

### Design Principles

1. **Platform agnostic** — No platform-specific code
2. **Storage adapter pattern** — Inject storage at runtime
3. **Pure functions** — Utilities are stateless
4. **Type safety** — Full TypeScript coverage

---

## Desktop Architecture (Tauri)

### Why Tauri?

| Feature      | Tauri  | Electron         |
| ------------ | ------ | ---------------- |
| Binary size  | ~5 MB  | ~150 MB          |
| Memory usage | ~50 MB | ~300 MB          |
| Backend      | Rust   | Node.js          |
| Webview      | System | Bundled Chromium |

### Structure

```
apps/desktop/
├── src/                   # React frontend
│   ├── App.tsx           # Root component
│   ├── components/       # UI components
│   │   ├── Layout.tsx    # Sidebar + content
│   │   ├── TaskItem.tsx  # Task component
│   │   └── views/        # View components
│   ├── contexts/         # React contexts
│   └── lib/              # Utilities
│       ├── storage-service.ts
│       └── sync-service.ts
│
├── src-tauri/            # Rust backend
│   ├── src/main.rs       # Entry point
│   ├── Cargo.toml        # Rust dependencies
│   └── tauri.conf.json   # Tauri config
│
└── package.json
```

### Data Flow

```
User Action → React Component → Zustand Store → Storage Adapter → Tauri FS → JSON File
```

### Tauri Commands

The Rust backend exposes commands for:
- File system operations
- Native dialogs
- System notifications

---

## Mobile Architecture (Expo)

### Why Expo?

- Managed workflow simplifies development
- OTA updates capability
- Expo Router for file-based navigation
- Easy build process (EAS)

### Structure

```
apps/mobile/
├── app/                   # Expo Router pages
│   ├── (drawer)/         # Drawer navigation
│   │   ├── (tabs)/       # Tab navigation
│   │   │   ├── inbox.tsx
│   │   │   ├── next.tsx
│   │   │   └── ...
│   │   ├── projects-screen.tsx
│   │   └── settings.tsx
│   └── _layout.tsx       # Root layout
│
├── components/           # Shared components
├── contexts/             # Theme, Language
├── lib/                  # Storage, sync utilities
└── package.json
```

### Navigation

```
Drawer/Stack Layout
├── Tab Navigator
│   ├── Inbox
│   ├── Agenda
│   ├── Next Actions
│   ├── Projects
│   └── Menu (links to other views)
├── Other Screens (Stack)
│   ├── Board
│   ├── Calendar
│   ├── Review
│   ├── Contexts
│   ├── Waiting For
│   ├── Someday/Maybe
│   ├── Archived
│   └── Settings
```

---

## State Management

### Zustand Store

The central store manages all application state:

```typescript
interface TaskStore {
    tasks: Task[];
    projects: Project[];
    settings: AppData['settings'];
    isLoading: boolean;
    error: string | null;
    
    // Actions
    fetchData: () => Promise<void>;
    addTask: (title: string, props?: Partial<Task>) => Promise<void>;
    updateTask: (id: string, updates: Partial<Task>) => Promise<void>;
    deleteTask: (id: string) => Promise<void>;
    moveTask: (id: string, newStatus: TaskStatus) => Promise<void>;
    // ... project and settings actions
}
```

### Storage Adapter Pattern

The store uses injected storage adapters:

```typescript
// Desktop: Tauri file system
setStorageAdapter(tauriStorage);

// Mobile: AsyncStorage
setStorageAdapter(mobileStorage);
```

### Persistence

- **Debounced saves** — Changes are batched and saved after 1 second
- **Flush on exit** — Pending saves are flushed when app backgrounds
- **Soft deletes** — Items are marked with `deletedAt` for sync

---

## Data Model

### Task

```typescript
interface Task {
    id: string;
    title: string;
    status: TaskStatus;  // inbox | next | waiting | someday | done | archived
    startTime?: string;
    dueDate?: string;
    recurrence?: string; // daily | weekly | monthly | yearly
    tags: string[];
    contexts: string[];
    checklist?: ChecklistItem[];
    description?: string;
    location?: string;
    projectId?: string;
    isFocusedToday?: boolean;
    timeEstimate?: TimeEstimate;
    reviewAt?: string;
    completedAt?: string;
    createdAt: string;
    updatedAt: string;
    deletedAt?: string;  // Tombstone for sync
}
```

### Project

```typescript
interface Project {
    id: string;
    title: string;
    status: 'active' | 'completed' | 'archived';
    color: string;
    isSequential?: boolean;
    isFocused?: boolean;
    supportNotes?: string;
    reviewAt?: string;
    createdAt: string;
    updatedAt: string;
    deletedAt?: string;
}
```

---

## Sync Strategy

### Last-Write-Wins (LWW)

Each item is merged independently based on `updatedAt`:

```typescript
function mergeItem(local: Item, remote: Item): Item {
    return local.updatedAt > remote.updatedAt ? local : remote;
}
```

### Tombstones

Deleted items retain their record with `deletedAt` set:
- Prevents resurrection on sync
- Allows proper merge across devices
- Can be cleaned up periodically

### Merge Process

```
1. Read remote data from sync file
2. For each item (by ID):
   - If only local: keep local
   - If only remote: add remote
   - If both: keep newer (by updatedAt)
3. Write merged result back
4. Update local store
```

---

## Internationalization

### Structure

Translations are in `packages/core/src/i18n.ts`:

```typescript
export const translations: Record<Language, Record<string, string>> = {
    en: {
        'nav.inbox': 'Inbox',
        'nav.projects': 'Projects',
        // ...
    },
    zh: {
        'nav.inbox': '收集箱',
        'nav.projects': '项目',
        // ...
    }
};
```

### Usage

Each app has a language context that provides a `t()` function:

```typescript
const { t } = useLanguage();
return <Text>{t('nav.inbox')}</Text>;
```

---

## See Also

- [[Developer Guide]]
- [[Core API]]
- [[Contributing]]

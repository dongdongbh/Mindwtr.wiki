# Core API

API documentation for the `@mindwtr/core` package.

---

## Installation

The core package is used internally by the desktop and mobile apps:

```typescript
import { 
    useTaskStore, 
    setStorageAdapter,
    parseQuickAdd,
    mergeAppData 
} from '@mindwtr/core';
```

---

## Types

### Task

```typescript
interface Task {
    id: string;                    // UUID
    title: string;                 // Task title
    status: TaskStatus;            // Current status
    startTime?: string;            // ISO date string
    dueDate?: string;              // ISO date string
    recurrence?: string | {        // 'daily' | 'weekly' | 'monthly' | 'yearly'
        rule: string;
        strategy?: 'strict' | 'fluid';
    };
    tags: string[];                // e.g., ['#focused']
    contexts: string[];            // e.g., ['@home', '@work']
    checklist?: ChecklistItem[];   // Sub-items
    description?: string;          // Notes
    location?: string;             // Physical location
    projectId?: string;            // Parent project ID
    isFocusedToday?: boolean;      // Today's priority
    pushCount?: number;            // Number of times due date was pushed later
    timeEstimate?: TimeEstimate;   // '5min' | '10min' | '15min' | '30min' | '1hr' | '2hr' | '3hr' | '4hr' | '4hr+'
    reviewAt?: string;             // Tickler date
    completedAt?: string;          // When completed
    createdAt: string;             // Creation timestamp
    updatedAt: string;             // Last update timestamp
    deletedAt?: string;            // Soft-delete timestamp
}
```

### TaskStatus

```typescript
type TaskStatus = 
    | 'inbox' 
    | 'next' 
    | 'waiting' 
    | 'someday' 
    | 'done' 
    | 'archived';
```

### TaskPriority

```typescript
type TaskPriority = 
    | 'low' 
    | 'medium' 
    | 'high' 
    | 'urgent';
```

### Project

```typescript
interface Project {
    id: string;
    title: string;
    status: 'active' | 'someday' | 'waiting' | 'archived';
    color: string;                 // Hex color code
    isSequential?: boolean;        // Show only first task in Next Actions
    isFocused?: boolean;           // Priority project (max 5)
    supportNotes?: string;         // Planning notes
    reviewAt?: string;             // Tickler date
    createdAt: string;
    updatedAt: string;
    deletedAt?: string;
}
```

### AppData

```typescript
interface AppData {
    tasks: Task[];
    projects: Project[];
    settings: {
        theme?: 'light' | 'dark' | 'system';
        language?: 'en' | 'zh' | 'system';
        weekStart?: 'monday' | 'sunday';
        dateFormat?: string;
        keybindingStyle?: 'vim' | 'emacs';
        gtd?: {
             // ...
             autoArchiveDays?: number;
        };
        weeklyReviewEnabled?: boolean;
        weeklyReviewDay?: number; // 0 = Sunday
        weeklyReviewTime?: string; // HH:mm
    };
}
```

---

## Store

### useTaskStore

Zustand store hook for accessing state and actions.

```typescript
import { useTaskStore } from '@mindwtr/core';

function MyComponent() {
    const { tasks, projects, addTask, updateTask } = useTaskStore();
    
    // Read state
    const inboxTasks = tasks.filter(t => t.status === 'inbox');
    
    // Perform actions
    await addTask('New task');
    await updateTask(taskId, { status: 'next' });
}
```

### Store State

| Property    | Type                  | Description                     |
| ----------- | --------------------- | ------------------------------- |
| `tasks`     | `Task[]`              | All visible (non-deleted) tasks |
| `projects`  | `Project[]`           | All visible projects            |
| `settings`  | `AppData['settings']` | App settings                    |
| `isLoading` | `boolean`             | Loading state                   |
| `error`     | `string \| null`      | Error message                   |

### Store Actions

#### fetchData

Load all data from storage.

```typescript
await fetchData();
```

#### addTask

Create a new task.

```typescript
await addTask(title: string, initialProps?: Partial<Task>);

// Examples
await addTask('Buy groceries');
await addTask('Call client', { 
    status: 'next', 
    contexts: ['@phone'] 
});
```

#### updateTask

Update an existing task.

```typescript
await updateTask(id: string, updates: Partial<Task>);

// Examples
await updateTask(taskId, { status: 'done' });
await updateTask(taskId, { 
    dueDate: '2025-01-15T09:00:00Z',
    contexts: ['@work'] 
});
```

#### deleteTask

Soft-delete a task.

```typescript
await deleteTask(id: string);
```

#### moveTask

Move task to a different status.

```typescript
await moveTask(id: string, newStatus: TaskStatus);

// Example
await moveTask(taskId, 'next');
```

#### addProject

Create a new project.

```typescript
await addProject(title: string, color: string, initialProps?: Partial<Project>);

// Example
await addProject('Home Renovation', '#3B82F6');
```

#### updateProject

Update a project.

```typescript
await updateProject(id: string, updates: Partial<Project>);

// Examples
await updateProject(projectId, { isSequential: true });
await updateProject(projectId, { status: 'completed' });
```

#### deleteProject

Soft-delete a project and all its tasks.

```typescript
await deleteProject(id: string);
```

#### toggleProjectFocus

Toggle project focus status (max 5 focused).

```typescript
await toggleProjectFocus(id: string);
```

#### updateSettings

Update app settings.

```typescript
await updateSettings(updates: Partial<AppData['settings']>);

// Example
await updateSettings({ theme: 'dark', language: 'zh' });
```

---

## Storage Adapter

### setStorageAdapter

Configure the storage backend.

```typescript
import { setStorageAdapter } from '@mindwtr/core';

// Must be called before using the store
setStorageAdapter(myStorageAdapter);
```

### StorageAdapter Interface

```typescript
interface StorageAdapter {
    getData: () => Promise<AppData>;
    saveData: (data: AppData) => Promise<void>;
}
```

### flushPendingSave

Immediately save any pending debounced data.

```typescript
import { flushPendingSave } from '@mindwtr/core';

// Call when app goes to background
await flushPendingSave();
```

---

## Quick-Add Parser

### parseQuickAdd

Parse natural language task input.

```typescript
import { parseQuickAdd } from '@mindwtr/core';

const result = parseQuickAdd(input: string, projects?: Project[]);

// Returns:
interface QuickAddResult {
    title: string;          // Cleaned task title
    props: Partial<Task>;   // Extracted properties
}
```

### Syntax

| Token        | Example            | Result                      |
| ------------ | ------------------ | --------------------------- |
| `@context`   | `@home`            | `contexts: ['@home']`       |
| `#tag`       | `#focused`         | `tags: ['#focused']`        |
| `+Project`   | `+HomeReno`        | `projectId: 'matching-id'`  |
| `/due:date`  | `/due:friday`      | `dueDate: 'ISO string'`     |
| `/note:text` | `/note:remember X` | `description: 'remember X'` |
| `/status`    | `/next`            | `status: 'next'`            |

### Date Parsing

Supported date formats:
- `today`, `tomorrow`
- Day names: `monday`, `friday`
- Relative: `in 3 days`, `next week`, `next month`
- ISO: `2025-01-15`

```typescript
parseQuickAdd('Call client /due:friday @phone');
// { title: 'Call client', props: { dueDate: '...', contexts: ['@phone'] } }
```

---

## Recurrence

### createNextRecurringTask

Create the next instance of a recurring task.

```typescript
import { createNextRecurringTask } from '@mindwtr/core';

const nextTask = createNextRecurringTask(
    task: Task,
    completedAtIso: string,
    previousStatus: TaskStatus
);
// Returns Task | null
```

Behavior notes:
- **Strict recurrence** (default): if `task.dueDate` is set, the next occurrence is calculated from that due date.
- **Fluid recurrence**: the next occurrence is calculated from `completedAtIso` (or "now") instead of the previous due date.

### isRecurrenceRule

Check if a value is a valid recurrence rule.

```typescript
import { isRecurrenceRule } from '@mindwtr/core';

isRecurrenceRule('daily');  // true
isRecurrenceRule('biweekly');  // false
```

### RECURRENCE_RULES

Available recurrence options.

```typescript
const RECURRENCE_RULES = ['daily', 'weekly', 'monthly', 'yearly'];
```

---

## Sync

### mergeAppData

Merge two AppData objects using Last-Write-Wins.

```typescript
import { mergeAppData } from '@mindwtr/core';

const merged = mergeAppData(localData: AppData, remoteData: AppData);
```

---

## Contexts

### Preset Contexts

```typescript
import { 
    LOCATION_CONTEXTS, 
    ENERGY_CONTEXTS, 
    PRESET_CONTEXTS 
} from '@mindwtr/core';

// LOCATION_CONTEXTS
['@home', '@work', '@errands', '@agendas', '@computer', '@phone', '@anywhere']

// ENERGY_CONTEXTS  
['#focused', '#lowenergy', '#creative', '#routine']

// PRESET_CONTEXTS
[...LOCATION_CONTEXTS, ...ENERGY_CONTEXTS]
```

---

## Internationalization

### translations

Translation strings for all supported languages.

```typescript
import { translations, Language } from '@mindwtr/core';

translations.en['nav.inbox'];  // 'Inbox'
translations.zh['nav.inbox'];  // '收集箱'
```

### Language Type

```typescript
type Language = 'en' | 'zh';
```

---

## Utilities

### isDueForReview

Check if a task/project is due for review.

```typescript
import { isDueForReview } from '@mindwtr/core';

const isDue = isDueForReview(item: { reviewAt?: string });
```

### safeParseDate

Safely parse a date string.

```typescript
import { safeParseDate } from '@mindwtr/core';

const date = safeParseDate(dateString: string | undefined);
// Returns Date | null
```

---

## See Also

- [[Architecture]]
- [[Developer Guide]]
- [[Contributing]]

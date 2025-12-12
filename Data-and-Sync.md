# Data and Sync

Mindwtr stores data locally and supports file-based synchronization between devices.

---

## Data Storage

### Desktop

Data is stored as a JSON file:

| Platform    | Location                                          |
| ----------- | ------------------------------------------------- |
| **Linux**   | `~/.config/mindwtr/data.json`                     |
| **Windows** | `%APPDATA%/mindwtr/data.json`                     |
| **macOS**   | `~/Library/Application Support/mindwtr/data.json` |

### Mobile

Data is stored in the app's internal storage using AsyncStorage.

---

## Sync Overview

Mindwtr uses **file-based sync** with a Last-Write-Wins (LWW) merge strategy. This works with any folder-based sync service:

- Dropbox
- Google Drive
- Syncthing
- OneDrive
- iCloud Drive
- Any network folder

### How It Works

1. You configure a **sync folder** (e.g., `~/Dropbox/Mindwtr/`)
2. Mindwtr reads/writes a `data.json` file in this folder
3. Your sync service replicates the file to other devices
4. Other Mindwtr instances merge the incoming data

### Merge Strategy

Mindwtr uses **Last-Write-Wins (LWW)** per item:
- Each task/project has an `updatedAt` timestamp
- When merging, the newer version of each item wins
- Soft-deleted items (tombstones) are preserved for proper sync

---

## Desktop Sync Setup

### 1. Configure Sync Folder

1. Open **Settings**
2. In the **Data Storage** section, click **Change Location**
3. Select a folder in your sync service (e.g., `~/Dropbox/Mindwtr/`)
4. Click **Save**

### 2. Initial Sync

1. In Settings, click **Sync Now**
2. Mindwtr will:
   - Read any existing data from the sync folder
   - Merge with local data
   - Write the merged result back

### 3. Automatic Sync

After configuration, Mindwtr will:
- Read from the sync folder on startup
- Merge when the sync file changes
- Write changes when you modify tasks

---

## Mobile Sync Setup

Mobile sync requires manually selecting a sync file due to Android/iOS storage restrictions.

### 1. Export Your Data First

1. Go to **Settings → Data & Sync**
2. Tap **Export Backup**
3. Save the file to your sync folder (e.g., Google Drive)

### 2. Select Sync File

1. In **Settings → Data & Sync**
2. Tap **Select File**
3. Navigate to your sync folder
4. Select the `data.json` file

### 3. Manual Sync

1. Tap **Sync** to merge data
2. The app will:
   - Read the sync file
   - Merge with local data
   - Write back to the sync file

> **Note:** Mobile sync is manual—tap Sync when switching devices.

---

## Sync Workflow

### Two Devices

**Initial setup:**
1. Set up desktop with sync folder
2. Export backup, save to sync folder
3. On mobile, select that file

**Daily use:**
1. Make changes on Device A
2. Wait for sync service to replicate
3. On Device B, trigger sync (Settings → Sync)

### Multiple Devices

The same workflow applies. Avoid editing on multiple devices simultaneously to prevent conflicts.

---

## Backup and Export

### Export Data

**Desktop:**
- Data is automatically saved to the sync folder

**Mobile:**
1. Go to **Settings → Data & Sync**
2. Tap **Export Backup**
3. Save to your desired location

### Backup Strategy

- Regular exports to sync folder
- Keep local config folder backed up
- The sync file serves as a backup

---

## Troubleshooting

### Sync Not Working

1. **Check sync folder path**
   - Ensure the path exists and is accessible
   - Verify permissions

2. **Check sync service**
   - Is Dropbox/Google Drive running?
   - Is the file synced across devices?

3. **Manual sync**
   - Click Sync Now (desktop) or Sync (mobile)
   - Check for any error messages

### Data Conflicts

If you see unexpected data:
1. Export a backup of current data
2. Check the sync folder for the latest file
3. Manually review and merge if needed

### Mobile Sync File Not Found

1. Ensure the file exists in your cloud folder
2. Re-select the file in Settings → Data & Sync
3. Check file permissions

### Reset Sync

To start fresh:
1. Delete the sync folder contents
2. Export from one device
3. Import/sync on other devices

---

## Data Format

The `data.json` file structure:

```json
{
  "tasks": [
    {
      "id": "uuid",
      "title": "Task title",
      "status": "next",
      "contexts": ["@home"],
      "tags": ["#focused"],
      "dueDate": "2025-01-15T09:00:00Z",
      "createdAt": "2025-01-01T10:00:00Z",
      "updatedAt": "2025-01-10T15:30:00Z",
      "deletedAt": null
    }
  ],
  "projects": [
    {
      "id": "uuid",
      "title": "Project name",
      "status": "active",
      "color": "#3B82F6",
      "createdAt": "2025-01-01T10:00:00Z",
      "updatedAt": "2025-01-10T15:30:00Z"
    }
  ],
  "settings": {
    "theme": "dark",
    "language": "en"
  }
}
```

---

## Privacy

- All data is stored locally on your device
- Sync happens through your own cloud service
- No data is sent to Mindwtr servers
- You control your data completely

---

## See Also

- [[User Guide Desktop]]
- [[User Guide Mobile]]
- [[Getting Started]]

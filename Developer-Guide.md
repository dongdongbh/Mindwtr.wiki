# Developer Guide

This guide covers development setup and contribution guidelines for Mindwtr.

---

## Quick Start

```bash
# Clone repository
git clone https://github.com/dongdongbh/Mindwtr.git
cd Mindwtr

# Install dependencies
bun install

# Run desktop app (dev mode)
bun desktop:dev

# Run mobile app
bun mobile:start
```

---

## Prerequisites

### All Platforms

- [Bun](https://bun.sh/) — Package manager and runtime
- [Node.js](https://nodejs.org/) — JavaScript runtime (for some tools)
- [Git](https://git-scm.com/) — Version control

### Desktop Development

- [Rust](https://rustup.rs/) — Required for Tauri

**Linux (Arch):**
```bash
sudo pacman -S rust webkit2gtk-4.1 base-devel
```

**Linux (Debian/Ubuntu):**
```bash
sudo apt install libwebkit2gtk-4.1-dev build-essential libssl-dev libgtk-3-dev
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

**macOS:**
```bash
xcode-select --install
brew install rust
```

**Windows:**
Install [Rust](https://rustup.rs/) and [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/).

### Mobile Development

- [Expo Go](https://expo.dev/client) app (for testing)
- Android Studio (for emulator/device builds)
- Xcode (for iOS development)

---

## Project Structure

```
Mindwtr/
├── apps/
│   ├── desktop/           # Tauri v2 + React + Vite
│   │   ├── src/           # React source
│   │   │   ├── components/
│   │   │   ├── contexts/
│   │   │   ├── lib/
│   │   │   └── App.tsx
│   │   ├── src-tauri/     # Rust backend
│   │   └── package.json
│   │
│   └── mobile/            # Expo + React Native
│       ├── app/           # Expo Router pages
│       ├── components/
│       ├── contexts/
│       ├── lib/
│       └── package.json
│
├── packages/
│   └── core/              # Shared business logic
│       └── src/
│           ├── store.ts   # Zustand store
│           ├── types.ts   # TypeScript types
│           ├── i18n.ts    # Translations
│           └── ...
│
├── docs/                  # Documentation
├── wiki/                  # Wiki source
├── .github/               # CI/CD workflows
└── package.json           # Monorepo root
```

---

## Available Scripts

### Root Level

| Command              | Description              |
| -------------------- | ------------------------ |
| `bun install`        | Install all dependencies |
| `bun desktop:dev`    | Run desktop in dev mode  |
| `bun mobile:start`   | Start Expo dev server    |
| `bun mobile:android` | Run on Android           |
| `bun mobile:ios`     | Run on iOS               |
| `bun test`           | Run all tests            |

### Desktop (`apps/desktop`)

| Command     | Description              |
| ----------- | ------------------------ |
| `bun dev`   | Dev mode with hot reload |
| `bun build` | Build for production     |
| `bun test`  | Run tests                |

### Mobile (`apps/mobile`)

| Command         | Description       |
| --------------- | ----------------- |
| `bun start`     | Start Expo server |
| `bun android`   | Run on Android    |
| `bun ios`       | Run on iOS        |
| `bun build:apk` | Build Android APK |

### Core (`packages/core`)

| Command     | Description    |
| ----------- | -------------- |
| `bun test`  | Run unit tests |
| `bun build` | Build package  |

---

## Tech Stack

| Layer         | Desktop          | Mobile                |
| ------------- | ---------------- | --------------------- |
| **Framework** | React + Vite     | React Native + Expo   |
| **Styling**   | Tailwind CSS     | NativeWind (Tailwind) |
| **State**     | Zustand (shared) | Zustand (shared)      |
| **Platform**  | Tauri v2 (Rust)  | Expo (iOS/Android)    |
| **Router**    | React Router     | Expo Router           |
| **Language**  | TypeScript       | TypeScript            |

---

## Development Workflow

### Making Changes

1. Create a feature branch
2. Make changes in the relevant package
3. Run tests: `bun test`
4. Test on desktop: `bun desktop:dev`
5. Test on mobile: `bun mobile:start`
6. Commit with descriptive message
7. Open a pull request

### Code Style

- TypeScript for all code
- Functional React components
- Named exports preferred
- JSDoc comments for public APIs

### Testing

```bash
# Run all tests
bun test

# Run desktop tests
cd apps/desktop && bun test

# Run core tests
cd packages/core && bun test
```

---

## Building for Production

### Desktop

```bash
cd apps/desktop
bun run build
# Output: src-tauri/target/release/
```

### Mobile (Android APK)

```bash
cd apps/mobile
npx eas-cli build --platform android --profile preview --local
```

See [[Mobile Installation]] for detailed build instructions.

---

## Architecture Overview

See [[Architecture]] for detailed technical design.

### Key Concepts

- **Monorepo:** Single repo with shared dependencies
- **Shared Core:** Business logic in `@mindwtr/core`
- **Platform Apps:** Desktop and Mobile use the shared core
- **Local Storage:** Data persisted locally
- **File Sync:** Optional sync via shared folder

---

## See Also

- [[Architecture]]
- [[Core API]]
- [[Contributing]]

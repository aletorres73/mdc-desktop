# MDC Desktop

Commercial desktop application for multi-factory sales representatives to manage factories, clients, orders, invoices, commissions, and schedules. Built with **Tauri 2**, **React 19**, **TypeScript**, and **Firebase**.

Companion mobile/multiplatform app: [MdcApp](https://github.com/aletorres73/MdcApp).

## Key Features
- **Commercial Operations:** Full lifecycle management for factories, clients, orders, invoices, payments, and commission calculations.
- **AI Invoice Processing:** Automated invoice extraction integrated with Google Generative AI (Gemini).
- **Cross-Platform Parity:** Domain logic, search indexing, and Firestore security rules aligned with the companion Android/KMP app.
- **Native Desktop Packaging:** Lightweight desktop installers with built-in auto-updates via Tauri 2 updater plugin and GitHub Actions releases.

## Tech Stack
- **Desktop & Frontend:** Tauri 2 (Rust), React 19, TypeScript 5.8, Vite 7, React Router 7, TanStack Query 5, Tailwind CSS, shadcn / Base UI, Lucide Icons
- **Cloud & Persistence:** Firebase (Authentication, Cloud Firestore, security rules & indexes)
- **Testing & CI:** Vitest, Happy DOM, GitHub Actions

## Project Architecture
```text
src/
├── presentation/    # Pages, routes, hooks, and UI components
├── domain/          # Business entities, rules, and use cases
├── data/            # Firebase datasources, mappers, and repositories
├── di/              # Dependency injection / composition root
└── __tests__/       # Domain and utility unit tests
src-tauri/           # Rust backend, Tauri 2 configuration, and updater setup
firestore.rules      # Firestore security rules (UID-scoped access & subscription validation)
firestore.indexes.json
```

## Prerequisites
- Node.js 20+ and npm
- Rust toolchain and Tauri 2 system prerequisites (for desktop builds)
- A Firebase project with Email Authentication and Cloud Firestore enabled

## Local Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env.local` and fill in your Firebase web app credentials (do not commit `.env.local`).
3. Deploy `firestore.rules` and `firestore.indexes.json` to your Firebase project before connecting production data.

## Commands
```bash
npm run dev          # Start web interface in dev mode
npm run tauri dev    # Run native Tauri desktop app in dev mode
npm run test         # Run Vitest unit tests
npm run build        # Type-check and build web assets
npm run tauri build  # Build native desktop installers
```

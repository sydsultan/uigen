# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server with Turbopack hot reload
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run all Vitest tests
npm run db:reset     # Reset the SQLite database
```

To run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

## Environment

Copy `.env` and set `ANTHROPIC_API_KEY`. If left empty, the app falls back to a `MockLanguageModel` that generates static example components — useful for development without an API key.

## Architecture

**UIGen** is a Next.js 15 (App Router) AI-powered React component generator. Users describe components in a chat interface; Claude calls tools to create/modify files in a virtual file system, and results render live in an iframe.

### Request Flow

1. User sends message in `ChatContext` → POST to `/api/chat/route.ts`
2. API route streams Claude's response using Vercel AI SDK with two tools:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — create/view/modify files
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename/delete files
3. Tool calls mutate the virtual file system (in `FileSystemContext`)
4. `jsx-transformer.ts` transpiles JSX→JS via Babel and generates an ES module import map
5. `PreviewFrame.tsx` renders the output in a sandboxed iframe via blob URLs

### Virtual File System

`src/lib/file-system.ts` — an in-memory `Map`-based VFS. No disk I/O. Serializable to JSON for database persistence. Exposed to the AI as tools.

### State Management

Two React contexts drive the UI:
- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — VFS state and file operations
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — messages and streaming AI state

### Authentication & Persistence

- JWT sessions in httpOnly cookies; bcrypt password hashing (`src/lib/auth.ts`)
- Server Actions in `src/actions/` handle auth and project CRUD
- Database: SQLite via Prisma. Schema has `User` and `Project` (messages + VFS data stored as JSON strings)
- Anonymous users: work tracked in `localStorage` via `src/lib/anon-work-tracker.ts`; converted to a real project on sign-in
- Protected routes enforced in `src/middleware.ts`

### Layout

Three-panel resizable layout (`src/app/main-content.tsx`):
- **Left (35%):** Chat interface
- **Right (65%):** Tabbed — Preview (iframe) or Code (file tree + Monaco editor)

### Language Model Provider

`src/lib/provider.ts` returns either the real Anthropic Claude model or `MockLanguageModel` based on whether `ANTHROPIC_API_KEY` is set.

### Path Alias

`@/*` maps to `src/*` throughout the codebase.

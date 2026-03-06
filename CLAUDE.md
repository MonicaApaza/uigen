# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude AI generates them in real-time using a virtual file system, with live preview rendered in a sandboxed iframe.

## Commands

```bash
# First-time setup (install deps + generate Prisma + run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build for production
npm run build

# Run tests (Vitest)
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Lint
npm run lint

# Reset database
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Create new migration
npx prisma migrate dev --name <migration-name>
```

## Environment

- `ANTHROPIC_API_KEY` — optional; without it, a `MockLanguageModel` generates static example components instead of calling Claude
- `JWT_SECRET` — for signing session cookies; defaults to a dev key

## Architecture

### Request Flow

1. User types a message → `ChatInterface` → Vercel AI SDK's `useChat()` hook
2. POST `/api/chat` with `{messages, files, projectId}` → streams back text + tool calls
3. Claude uses tools to create/edit files in the **VirtualFileSystem** (in-memory, never touches disk)
4. `FileSystemContext` broadcasts changes → `PreviewFrame` re-renders, `CodeEditor` updates
5. On completion, project state (messages + file system JSON) is saved to SQLite via Prisma (authenticated users only)

### Key Modules

| Path | Role |
|------|------|
| `src/app/api/chat/route.ts` | Core AI endpoint — `streamText()` with `str_replace_editor` and `file_manager` tools; saves project on finish |
| `src/lib/file-system.ts` | `VirtualFileSystem` class — in-memory FS with create/read/update/delete/rename; serializes to JSON for DB storage |
| `src/lib/contexts/file-system-context.tsx` | Provides VFS to all components; handles tool-call callbacks from AI |
| `src/lib/contexts/chat-context.tsx` | Wraps `useChat()`; tracks anonymous work state |
| `src/lib/provider.ts` | Returns real Anthropic model (`claude-haiku-4-5`) or `MockLanguageModel` based on `ANTHROPIC_API_KEY` presence |
| `src/lib/transform/jsx-transformer.ts` | Compiles JSX to HTML in-browser using Babel standalone; creates `srcdoc` for iframe with import maps |
| `src/lib/auth.ts` | JWT session management (jose, 7-day expiry, HTTP-only cookies) |
| `src/lib/prompts/generation.tsx` | System prompt sent to Claude for component generation |
| `src/lib/tools/str-replace.ts` | `str_replace_editor` tool implementation (file view/create/edit) |
| `src/lib/tools/file-manager.ts` | `file_manager` tool implementation (rename/delete) |
| `src/components/preview/PreviewFrame.tsx` | Sandboxed iframe preview; auto-detects entry point (App.tsx, index.tsx, etc.) |
| `src/components/editor/CodeEditor.tsx` | Monaco Editor integration |
| `src/actions/` | Server actions for auth (signUp, signIn, signOut) and project CRUD |

### Data Model

The canonical schema is in `prisma/schema.prisma` — always reference it to understand the structure of data stored in the database.

```
User (email + bcrypt password)
  └── Project (name, messages: JSON, data: JSON-serialized VirtualFileSystem)
```

Projects can be anonymous (`userId` is optional). Anonymous work is stored in `sessionStorage` via `src/lib/anon-work-tracker.ts` and can be migrated to a real project after sign-in, but is never saved to the database.

The Prisma client is generated to `src/generated/prisma` (non-default). Import from `@/generated/prisma` rather than `@prisma/client`.

### UI Layout

`MainContent` uses `react-resizable-panels` for a split layout:
- **Left (35%)**: `ChatInterface` (message list + input)
- **Right (65%)**: Tabs — **Preview** (`PreviewFrame`) or **Code** (file tree + `CodeEditor`)

### Auth

JWT in HTTP-only cookie. `src/middleware.ts` protects `/[projectId]` routes. Server actions in `src/actions/index.ts` handle sign-up/sign-in with bcrypt.

### Testing

Tests live in `__tests__/` subdirectories next to the code they test. Uses Vitest + React Testing Library. Config: `vitest.config.mts`.

## Code Style

Use comments sparingly — only for complex logic that isn't self-evident from the code itself.

## Path Aliases

`@/*` maps to `./src/*` (configured in `tsconfig.json` and `components.json`).

## shadcn/ui

UI primitives in `src/components/ui/`. Add new components with `npx shadcn@latest add <component>`. Style: `new-york`, icons: `lucide`.

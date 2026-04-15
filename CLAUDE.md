# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup          # First-time setup: install deps, generate Prisma client, run migrations
npm run dev            # Dev server with Turbopack at http://localhost:3000
npm run build          # Production build
npm run lint           # ESLint
npm run test           # Vitest (all tests)
npx vitest run src/lib/__tests__/file-system.test.ts  # Run a single test file
npm run db:reset       # Force-reset SQLite database (destructive)
```

The `ANTHROPIC_API_KEY` env var is optional — omitting it activates a `MockLanguageModel` that returns static component templates.

## Architecture

### Virtual File System
`src/lib/file-system.ts` implements a `VirtualFileSystem` class that keeps all project files in memory (`Map<string, FileNode>`). Files are never written to disk at runtime; instead the whole FS is serialized to JSON and persisted in the `Project.data` database column. The context at `src/lib/contexts/file-system-context.tsx` provides this to the client component tree.

### AI / Tool Loop
The streaming chat endpoint at `src/app/api/chat/route.ts` uses Vercel AI SDK. Claude receives a system prompt (`src/lib/prompts/generation.tsx`) and two tools:
- **`str_replace_editor`** (`src/lib/tools/str-replace.ts`) — create/view/edit files via exact string replacement (same protocol as Claude Code's own editor)
- **`file_manager`** (`src/lib/tools/file-manager.ts`) — rename and delete files/directories

Tool results feed back into the agentic loop; the client renders streamed text and tool-call state via `src/lib/contexts/chat-context.tsx`.

### Language Model Abstraction
`src/lib/provider.ts` exports `getLanguageModel()`. When an API key is present it returns a real `claude-haiku-4-5` model (with ephemeral prompt caching enabled). Without a key it returns a `MockLanguageModel` for development/demo use.

### JSX Preview Pipeline
`src/lib/transform/jsx-transformer.ts` uses `@babel/standalone` to transform JSX → JS at runtime, produces blob URLs, and builds an import map that resolves bare module specifiers via `esm.sh`. The sandboxed `<iframe>` in `src/components/preview/PreviewFrame.tsx` loads the resulting HTML with the import map and Tailwind CDN, then dynamically imports `App.jsx` from the blob URLs.

### Auth
Cookie-based JWT sessions (Jose + bcrypt). `src/middleware.ts` protects routes. Anonymous users get a session without a DB record; their work is not persisted. `src/lib/auth.ts` contains token creation/verification.

### Data Layer
Prisma with SQLite (`prisma/dev.db`). Two models: `User` (email/password) and `Project` (owner FK, `messages` JSON for chat history, `data` JSON for serialized VirtualFileSystem). Server actions in `src/actions/` are the only client-facing DB interface.

Always consult `prisma/schema.prisma` first when understanding data models or relationships. Prisma with SQLite (`prisma/dev.db`). Two models: `User` (email/password) and `Project` (owner FK, `messages` JSON for chat history, `data` JSON for serialized VirtualFileSystem). Server actions in `src/actions/` are the only client-facing DB interface.

### Key Boundaries
- `src/app/api/chat/route.ts` — only server-side AI streaming; never import client hooks here
- `src/lib/transform/` — browser-only (Babel standalone); do not call from Server Components or API routes
- `src/lib/contexts/` — client-only contexts; files using them need `"use client"`

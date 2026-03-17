# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It's a full-stack Next.js 15 application that uses Claude AI to generate React components based on user descriptions, with a virtual file system for managing code without writing to disk.

## Commands

```bash
npm run setup          # Initial setup: install deps, generate Prisma client, run migrations
npm run dev            # Start dev server with Turbopack (http://localhost:3000)
npm run build          # Production build
npm run lint           # Run ESLint
npm run test           # Run Vitest tests
npm run db:reset       # Reset database to initial state
npx prisma studio      # Open Prisma UI at http://localhost:5555
npx prisma generate    # Regenerate Prisma client after schema changes
```

## Architecture

### Core Data Flow
1. User describes a component in chat UI
2. Chat messages sent to `/src/app/api/chat/route.ts` API endpoint
3. Claude AI receives system prompt + history, uses tools to create/edit files
4. Tool calls manipulate the virtual file system (in-memory, no disk I/O)
5. Response streamed back via Vercel AI SDK
6. Preview renders components in sandboxed iframe with client-side Babel JSX transform

### Key Architectural Patterns

**Virtual File System** (`/src/lib/file-system.ts`): In-memory Map-based file tree with create/read/update/delete operations. Serializes to JSON for database persistence. No actual disk writes.

**AI Tools** (`/src/lib/tools/`): Claude uses `str_replace_editor` and `file_manager` tools to manipulate the virtual file system during generation.

**Preview Rendering** (`/src/components/preview/PreviewFrame.tsx`): Isolated iframe sandbox uses Babel standalone for JSX transformation and esm.sh import maps for runtime dependencies.

**State Management**: React Context API - `FileSystemContext` for file state, `ChatContext` for chat state. No external state library.

**Authentication** (`/src/lib/auth.ts`, `/src/actions/index.ts`): JWT-based with 7-day expiration, HttpOnly cookies. Server actions: `signUp()`, `signIn()`, `signOut()`, `getUser()`.

### Directory Structure
- `/src/app/` - Next.js App Router pages and API routes
- `/src/actions/` - Server actions for auth and project CRUD
- `/src/components/` - React components (chat/, editor/, preview/, auth/, ui/)
- `/src/lib/` - Utilities, contexts, AI prompts, tools, transformers
- `/prisma/` - Database schema (SQLite)

### Database
Prisma with SQLite (`prisma/dev.db`). Models: User, Project. Projects store messages and file data as JSON strings. The database schema is defined in `prisma/schema.prisma` - reference it to understand the structure of stored data.

## Environment

Set `ANTHROPIC_API_KEY` in `.env` for real AI generation. Without it, the app uses a mock provider returning static component templates.

## Code Style

Use comments sparingly. Only comment complex code.

## Tech Stack
- Next.js 15 (App Router, Turbopack)
- React 19, TypeScript 5
- Tailwind CSS v4, Radix UI primitives
- Prisma 6 with SQLite
- Vercel AI SDK 4.3, @ai-sdk/anthropic
- Monaco Editor, Babel standalone
- Vitest + React Testing Library

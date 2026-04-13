# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### Panel Engineering Checker (`artifacts/panel-checker`)
- **Purpose**: Structural boundary wall panel validation tool
- **Stack**: React + Vite + Tailwind CSS v4 (frontend only, no backend)
- **Port**: 21370 (set via `PORT` env var in development)
- **Preview Path**: `/`
- **Workflow**: "Panel Checker" — `pnpm --filter @workspace/panel-checker run dev`
- **Key files**:
  - `src/lib/engineRules.ts` — All type-case engineering rules (DEFAULT_RULES, EngineSettings)
  - `src/lib/validator.ts` — Panel validation logic (validatePanel function)
  - `src/App.tsx` — Main UI: panel input table, rules editor, settings editor, JSON export
- **Features**:
  - Multi-panel input table with columns: #, Type, Case, Length, Std Top H, Total Panel H, Exc. D, Ftg Type, Ftg W/T, S1 Left, S2 Right, S3 Mid, Max Δ, Exp H, Len OK, Ftg Type, Ftg Size OK, Wall H OK, Soil OK, Status
  - Real-time validation against engineering rules
  - In-app editable engineering rules (Edit Rules modal)
  - In-app editable engine settings (tolerances, PCC thickness)
  - JSON export of full analysis results
  - Pass/Fail/Incomplete status with issue details on hover

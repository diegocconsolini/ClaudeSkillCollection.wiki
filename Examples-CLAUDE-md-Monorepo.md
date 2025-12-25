# CLAUDE.md - Monorepo Example

Complete CLAUDE.md setup for a monorepo with multiple packages.

---

## Root CLAUDE.md

Place at repository root:

```markdown
# MonorepoName

Monorepo with shared packages and applications.

## Structure
```
packages/
├── core/              # Shared utilities
├── ui/                # Component library
├── api/               # Backend API
└── web/               # Frontend app
```

## Global Commands
```bash
pnpm install          # Install all dependencies
pnpm build            # Build all packages
pnpm test             # Test all packages
pnpm lint             # Lint all packages
```

## Package Manager
Using pnpm workspaces. All package commands via `pnpm --filter`:
```bash
pnpm --filter @mono/api dev
pnpm --filter @mono/web build
```

## Conventions
- Package names: @mono/package-name
- Shared types in packages/core/types/
- Cross-package imports via workspace protocol
```

---

## Package-Level CLAUDE.md

Each package gets its own CLAUDE.md:

### packages/api/CLAUDE.md

```markdown
# @mono/api

Express API server.

## Commands
```bash
pnpm dev              # Start dev server (port 3001)
pnpm test             # Run API tests
pnpm build            # Build for production
```

## Structure
```
src/
├── routes/           # API routes
├── controllers/      # Request handlers
├── services/         # Business logic
├── models/           # Database models
└── middleware/       # Express middleware
```

## Database
- PostgreSQL via Prisma
- Migrations: `pnpm prisma migrate dev`

## Environment
Requires: DATABASE_URL, JWT_SECRET, PORT
```

### packages/web/CLAUDE.md

```markdown
# @mono/web

Next.js frontend application.

## Commands
```bash
pnpm dev              # Start dev server (port 3000)
pnpm build            # Production build
pnpm test             # Run tests
```

## Structure
```
src/
├── app/              # Next.js App Router
├── components/       # React components
├── hooks/            # Custom hooks
└── lib/              # Utilities
```

## Uses
- @mono/ui for components
- @mono/core for utilities
```

### packages/ui/CLAUDE.md

```markdown
# @mono/ui

Shared component library.

## Commands
```bash
pnpm dev              # Storybook dev
pnpm build            # Build library
pnpm test             # Component tests
```

## Structure
```
src/
├── components/       # UI components
│   ├── Button/
│   ├── Input/
│   └── Modal/
├── hooks/            # Shared hooks
└── styles/           # Theme/tokens
```

## Adding Components
1. Create folder in components/
2. Export from index.ts
3. Add Storybook story
```

---

## Memory Architecture

Monorepos use nested CLAUDE.md files:

```
monorepo/
├── CLAUDE.md                    # Root (applies everywhere)
├── packages/
│   ├── api/
│   │   └── CLAUDE.md            # API-specific
│   ├── web/
│   │   └── CLAUDE.md            # Web-specific
│   └── ui/
│       └── CLAUDE.md            # UI-specific
```

When working in `packages/api/`:
- Root CLAUDE.md loads first
- `packages/api/CLAUDE.md` loads second
- Instructions merge (don't override)

---

## Tips

1. **Root for globals** - Put shared conventions in root
2. **Package for specifics** - Put commands and structure per-package
3. **Keep it DRY** - Don't repeat root content in packages
4. **Update together** - Keep package CLAUDE.md files in sync

---

## Turborepo Addition

For Turborepo projects, add to root:

```markdown
## Build System
Using Turborepo for task orchestration.

```bash
turbo run build        # Cached parallel builds
turbo run test         # Cached parallel tests
turbo run dev          # Start all dev servers
```

## Pipeline
- build depends on ^build (dependencies first)
- test depends on build
- lint has no dependencies
```

---

## Nx Addition

For Nx projects:

```markdown
## Build System
Using Nx for task orchestration.

```bash
nx build api           # Build API
nx affected --target=build  # Build affected
nx graph               # View dependency graph
```

## Generators
```bash
nx g @nx/react:component Button --project=ui
nx g @nx/node:app new-service
```
```

---

## See Also

- [Minimal Example](Examples-CLAUDE-md-Minimal) - Single file
- [TypeScript Example](Examples-CLAUDE-md-TypeScript) - TypeScript project
- [Memory Architecture](Configuration-Memory-Architecture) - How files merge

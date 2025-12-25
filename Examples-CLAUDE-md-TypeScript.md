# CLAUDE.md - TypeScript Project Example

Complete CLAUDE.md for a TypeScript/React project.

---

## Template

```markdown
# ProjectName

React/TypeScript web application with Node.js backend.

## Tech Stack
- TypeScript 5.x
- React 18 with hooks
- Node.js 20 LTS
- PostgreSQL 15
- Tailwind CSS

## Project Structure
```
src/
├── components/       # React components
│   ├── ui/          # Reusable UI components
│   └── features/    # Feature-specific components
├── hooks/           # Custom React hooks
├── services/        # API and business logic
├── types/           # TypeScript types/interfaces
├── utils/           # Helper functions
└── pages/           # Page components (if using Next.js)

server/
├── routes/          # API routes
├── controllers/     # Request handlers
├── services/        # Business logic
└── models/          # Database models
```

## Commands
```bash
npm run dev          # Start dev server (frontend + backend)
npm run build        # Production build
npm run test         # Run tests
npm run lint         # Run ESLint
npm run type-check   # TypeScript check
```

## Coding Standards

### TypeScript
- Enable strict mode
- No `any` type - use `unknown` if needed
- Prefer interfaces over types for objects
- Use const assertions for literals

### React
- Functional components only
- Use hooks, no class components
- Props interfaces named `{Component}Props`
- Custom hooks prefixed with `use`

### Naming
- Components: PascalCase
- Functions/variables: camelCase
- Constants: UPPER_SNAKE_CASE
- Files: kebab-case.ts(x)

## Important Files
- `src/config/index.ts` - Environment configuration
- `src/types/index.ts` - Shared type definitions
- `src/services/api.ts` - API client setup
- `.env.example` - Required environment variables

## Environment Variables
```
DATABASE_URL=postgresql://localhost/mydb
API_BASE_URL=http://localhost:3001
JWT_SECRET=your-secret-here
```

## Testing
- Jest for unit tests
- React Testing Library for components
- Test files: `*.test.ts(x)` next to source

## Don't
- Don't use `any` type
- Don't commit .env files
- Don't modify node_modules/
- Don't use class components
- Don't skip TypeScript errors
```

---

## Customization

### For Next.js

Add to Tech Stack:
```markdown
- Next.js 14 (App Router)
```

Update Commands:
```markdown
npm run dev          # Start Next.js dev server
npm run build        # Production build
npm run start        # Start production server
```

### For Express Backend

Add structure:
```markdown
server/
├── middleware/      # Express middleware
├── routes/          # API routes
└── config/          # Server configuration
```

### For Monorepo

See [Monorepo Example](Examples-CLAUDE-md-Monorepo).

---

## See Also

- [Minimal Example](Examples-CLAUDE-md-Minimal) - Bare minimum
- [Python Example](Examples-CLAUDE-md-Python) - Python project
- [CLAUDE.md Guide](Configuration-CLAUDE-md) - Complete documentation

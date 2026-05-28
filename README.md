# PepsiCo Web

React 19 · TypeScript · Vite · Material UI · React Router

## Requirements

- Node.js 20+
- npm 10+

## Getting Started

```bash
npm install
npm run dev       # http://localhost:5173
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Dev server |
| `npm run build` | Production build |
| `npm run lint` | ESLint |
| `npm run preview` | Preview production build |

## Project Structure

```
src/
├── components/
│   ├── atoms/         # Base UI elements
│   ├── molecules/     # Composed components
│   ├── organisms/     # Complex sections
│   └── templates/     # Page layouts
├── hooks/             # Custom hooks
├── pages/             # Route-level components
├── services/
│   └── mocks/         # JSON mock data
└── theme/
    └── muiTheme.ts    # Design tokens (colors, spacing, typography)
```

## Architecture

Atomic Design pattern. Theme tokens live exclusively in `muiTheme.ts` — never hardcode values. Mock data in `services/mocks/` will be replaced by Axios + React Query in Stage 2.

## Branch Strategy

- `main` — production
- `develop` — integration
- `feat/xxx` · `fix/xxx` — feature and fix branches

PRs require 1 approval to merge into `develop`.

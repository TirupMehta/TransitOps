# TransitOps

Transit operations app with an AdonisJS API and a React web client, managed as a Turborepo monorepo.

## Structure

- `apps/backend` — AdonisJS API: authentication, roles and permissions, drivers, fleet managers, safety managers, financial analysts, and tRPC endpoints.
- `apps/web` — React + Vite client using TanStack Query, tRPC, and Tailwind CSS.

## Requirements

- Node.js 24 or newer
- npm

## Development

```bash
npm install
npm run dev
```

Root scripts: `dev`, `build`, `test`, `lint`, `format`, `typecheck` (run through Turborepo).

For the backend, copy `apps/backend/.env.example` to `apps/backend/.env` and fill in the values.

## License

MIT

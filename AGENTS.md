## Cursor Cloud specific instructions

This is a React/TypeScript SPA (single-page application) for an e-commerce PetShop, built with Vite. There is no backend—all data is hardcoded and auth/cart use localStorage.

### Running the dev server

```
npm run dev
```

Starts at http://localhost:3000 (configured in `vite.config.ts` with `host: true` for network access).

### Available scripts

See `package.json` scripts: `dev`, `build`, `lint`, `preview`.

### Key notes

- No `.env` file is required; `env.example` exists but none of its variables are actually consumed in application code.
- Node.js 18+ is required (see `DEPLOY_README.md` and `.github/workflows/deploy.yml`).
- Package manager is **npm** (lockfile: `package-lock.json`).
- No database, no API server, no Docker—purely client-side.
- Auth is simulated: any email/password combo works for registration/login (stored in localStorage).
- Product catalog is hardcoded in `src/data/products.ts`.

# Frontend

## Stack

From `frontend/package.json`:

- React 19 + TypeScript
- Vite 7 (`@vitejs/plugin-react-swc`)
- React Router
- Tailwind CSS v4 + Radix UI/shadcn-style components
- TanStack React Table / react-hook-form / zod
- Axios REST client

Scripts:

- `npm run dev` — Vite dev server
- `npm run build` — `tsc -b && vite build`
- `npm run lint` — ESLint
- `npm run preview` — Vite preview

## App structure

- Entry: `frontend/src/main.tsx` mounts `App` with `TooltipProvider`.
- Routing: `frontend/src/React/App.tsx` uses `BrowserRouter` and route guards:
  - public-only: `/login`
  - protected: `/`, `/account`
  - admin-only: `/admin`
  - protected routes: `/types/*`, `/objects/*`, `/instances/*`, `/events/*`, `/backups`
  - fallback: `*` -> `NoPage`
- Service/store wiring: `frontend/src/Kernel/Storage/Zustand/ServicesStore.ts` creates a singleton `Services` instance.

## API/service layer

`frontend/src/Rest/Services/Services.ts` selects provider by `VITE_SERVICES_PROVIDER`:

- `mock`: uses local mock services and `MockDataStore` (no REST client).
- any other value (default behavior is REST): creates `AxiosClient` with `VITE_API_BASE_URL` and refresh URL `${VITE_API_BASE_URL}/auth/refresh`.

`AxiosClient` behavior (`frontend/src/Rest/AxiosClient.ts`):

- Uses Axios with `withCredentials: true` and custom query serializer.
- Adds `Authorization: Bearer <localStorage token>` request header.
- On 401 (non-retry), attempts refresh via a plain Axios client to refresh endpoint; stores new access token and retries original request.
- Converts API/network failures to `RestApiError`.

## Environment variables

`frontend/.env.example`:

| Variable | Example/default | Purpose |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:8000` | Base URL for REST backend API. |
| `VITE_SERVICES_PROVIDER` | `mock` | Selects mock vs REST service implementations (`mock` => mock). |

Compose frontend build passes `VITE_API_BASE_URL` as a build arg (default in compose: `http://localhost:8000`).

## Build/runtime notes

- `frontend/Dockerfile` builds the SPA (`npm run build`) and serves static files with `npx serve -s dist` on port 3000.
- Vite config includes alias mapping for `@/`, `@Rest`, `@React`, `@Schemas`, etc., and a manual chunk for MUI.
- This workspace did not have `frontend/node_modules` installed during the documentation pass, so `npm run build` could not be executed here.

## Frontend docs already present

The frontend folder contains detailed internal docs (`frontend/docs/README.md`, data table and Entity DSL docs). Those are component-specific; root docs in this `/docs` directory describe repository-level integration and verified behavior.

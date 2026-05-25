# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Cursor Translate is a real-time speech translation web app with a React/Vite frontend and an Express backend, both in TypeScript in a single `package.json`. No Docker, no database — persistence is file-based JSON (`data/sessions.json`).

### Running the app

```bash
npm run dev
```

This starts both services concurrently via `concurrently`:
- **Frontend** (Vite): http://localhost:5173
- **Backend** (Express via tsx): http://localhost:3001

### Key commands

| Task | Command |
|------|---------|
| Dev (both) | `npm run dev` |
| Frontend only | `npm run dev:frontend` |
| Backend only | `npm run dev:server` |
| Lint | `npm run lint` |
| Build (typecheck + vite) | `npm run build` |

### Environment variables

The `GOOGLE_TRANSLATE_API_KEY` secret is configured in Cursor Cloud Secrets and injected as an environment variable. The Express server reads it via `process.env.GOOGLE_TRANSLATE_API_KEY` (dotenv will not override an existing env var). If you need to override it locally, create `.env` from `.env.example`. Without the key, the server still starts but returns 503 with a placeholder for translation requests — all other functionality (sessions CRUD, health check, UI) works normally.

### Gotchas

- The backend uses `dotenv` and reads `.env` at startup. If you change `.env`, restart the backend (or the entire `npm run dev` process).
- ESLint has 1 pre-existing error (`no-unused-vars` in `useSpeechRecognition.ts`) and 1 warning. These are in the existing codebase and should not block development.
- There are no automated tests in this codebase (no test framework or test files).
- The `openai` dependency in `package.json` is unused — it's never imported anywhere.
- The frontend hardcodes `http://localhost:3001/api` as the backend URL in `TranslatePage.tsx`.
- Session data is stored in `data/sessions.json` (auto-created on first write).

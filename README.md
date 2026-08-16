# Narrative Nexus

A Vite + React + TypeScript app with a writing interface inspired by your mockup (Lore panel, Zen Canvas editor, soul-check slider, and generate control).

## Tech Stack

- Vite
- React
- TypeScript
- Tailwind CSS
- Framer Motion

## Local Development

```sh
npm install
npm run dev
```

## Production Build

```sh
npm run build
npm run preview
```

## Deploy To Vercel

This repository is configured for Vercel with `vercel.json`.

```sh
npx vercel
```

For production deployment:

```sh
npx vercel --prod
```

Vercel will:

- run `npm run build`
- serve `dist`
- rewrite SPA routes to `index.html`

## Configuration and secrets

Copy `.env.example` to `.env.local` for local development, then set `AI_API_KEY`. The
application reads provider configuration only at runtime:

| Variable | Required | Purpose |
| --- | --- | --- |
| `AI_API_KEY` | Yes | Server-side AI provider credential. |
| `AI_API_URL` | No | Provider-compatible chat-completions endpoint. |
| `AI_MODEL` | No | Primary model name. |
| `AI_FALLBACK_MODELS` | No | Comma-separated fallback model names. |

Do not use a `NEXT_PUBLIC_` prefix for `AI_API_KEY`, and never commit any `.env` file.

### Deployment secret setup

- **GitHub Actions:** In the repository, go to **Settings → Secrets and variables → Actions** and add each required `AI_*` value as a repository secret. Workflows must pass secrets only to server-side deployment steps.
- **Vercel:** In **Project Settings → Environment Variables**, add the required `AI_*` values for each applicable environment, then redeploy. Do not expose `AI_API_KEY` to browser code.
- **Supabase Edge Functions:** Set the values with `supabase secrets set AI_API_KEY=... AI_API_URL=... AI_MODEL=... AI_FALLBACK_MODELS=...`, then deploy the `chat` function. Keep these values in Supabase's secret store, not `supabase/config.toml`.

> **MANUAL ACTION REQUIRED:** Treat every credential previously committed to this repository as exposed. If the historical Supabase publishable/anonymous client key remains active, rotate it through the Supabase project dashboard according to your organization policy, update any GitHub, Vercel, and Supabase secret stores that use a replacement credential, and verify Supabase Row Level Security and Edge Function authorization. Published Git history has not been rewritten.

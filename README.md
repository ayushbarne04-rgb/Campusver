# CampusVerse

CampusVerse is an AI-powered smart campus ecosystem for the campus vertical. It unifies maintenance complaints, virtual queues, career preparation, lost and found, library reservations, teammate discovery and an intelligent campus assistant.

## Campus problem

Students repeatedly switch between disconnected campus services and lack timely, accurate operational information. CampusVerse provides one authenticated student workspace and role-aware administrative tools.

## Target users

- Students for submissions, reservations, queues and collaboration.
- Staff for assigned operational work.
- Administrators for moderation, reporting and service management.

## Technology stack

- React, Vite, Tailwind CSS and React Router
- Supabase Auth, PostgreSQL, Storage and Row Level Security
- Gemini 1.5 Flash through a server-side Supabase Edge Function
- Recharts and Framer Motion

## Workflows

The dashboard exposes all six modules. Demo mode stores changes in browser local storage and is explicitly labelled. When Supabase variables are configured, authentication and database operations use Supabase. The included SQL migration defines profiles, complaints, queues, resumes, lost items, library resources, team profiles, notifications and chat records with RLS policies.

## Setup

1. Install dependencies: `npm install`
2. Copy `.env.example` to `.env.local`
3. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` when ready
4. Run `npm run dev`

For full backend setup:

1. Create a Supabase project.
2. Run `supabase/migrations/202612070001_campusverse.sql` in the SQL editor.
3. Deploy `supabase/functions/gemini` and set the server-only secret `GEMINI_API_KEY`.
4. Configure Storage and authentication redirect URLs.

## AI configuration

Gemini credentials belong only in Supabase secrets. Never place the Gemini key in `VITE_*` variables or frontend code. Verse AI validates requests and provides a labelled fallback when AI or configuration is unavailable.

## Assumptions and limitations

- Demo mode is deterministic and is not live campus data.
- Supabase credentials and deployment are environment-specific.
- Resume text extraction and image matching require additional PDF/image processing integrations for production-scale use.
- AI recommendations are decision support and require authorized review for consequential campus actions.

## Scripts

- `npm run dev` starts the local development server.
- `npm run build` creates the production bundle.
- `npm run preview` previews the production bundle.

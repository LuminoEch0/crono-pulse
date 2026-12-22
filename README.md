# ChronosPulse

**A time-budgeting and productivity application built around recurring goals rather than one-off task lists.**

ChronosPulse lets users set daily or weekly time targets, record time against each goal, and monitor progress through a dashboard, history and analytics. Time can be entered manually or captured with a live session timer.

## Features

- **Recurring time budgets:** create daily and weekly goals with a target duration in minutes.
- **Progress tracking:** see logged and remaining time, progress rings and quota status.
- **Flexible time logging:** use quick-add intervals or enter a custom amount of time.
- **Live session timer:** start, pause, resume and stop a timer against a budget. An active session is saved locally so it can be recovered after a page reload.
- **Dashboard:** view daily progress, remaining time, completed budgets, streak information and activity summaries.
- **History:** browse time entries by day and budget, and remove entries with the current-period total adjusted accordingly.
- **Analytics:** view daily, weekly and all-time summaries, a 14-day activity chart and per-budget performance.
- **Personalisation:** dark/light theme, JSON export, reset controls and installable PWA support.
- **Two operating modes:** Supabase-backed cloud accounts or a local demo mode that does not require an account.

## Screens and application flow

The app uses a storage adapter so the main budgeting experience can work in either mode:

```text
                    ChronosPulse (React)
                            │
                  Budget and timer logic
                            │
                    Storage adapter
                     /           \
              Demo mode        Cloud mode
                 │                 │
          Browser storage     Supabase Auth
          (localStorage)           │
                              PostgreSQL
                          tasks + optional
                             time_logs
                                  │
                           Realtime updates
```

In demo mode, data remains in the browser on the current device. In cloud mode, Supabase Auth identifies the user and Row Level Security policies restrict access to that user's records.

## Technology stack

- React 19
- Vite 8
- Tailwind CSS 4
- Supabase JavaScript client (authentication, PostgreSQL access and Realtime)
- lucide-react
- Browser Local Storage
- Progressive Web App manifest and service worker

## Run locally

### Prerequisites

- Node.js and npm
- A Supabase project for cloud mode (optional; demo mode works without one)

### 1. Install dependencies

Clone the repository and run:

```bash
npm install
```

### 2. Configure Supabase (optional)

Create a `.env.local` file in the repository root:

```dotenv
VITE_SUPABASE_URL=https://YOUR-PROJECT-REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR-SUPABASE-ANON-KEY
```

The application resolves its configuration from Vite environment variables. It also supports `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` when used in a compatible Next.js environment, plus a `window.chronospulseConfig` runtime override.

The Supabase anon key is intended for use in client applications; it must be paired with correctly configured Row Level Security policies. Never put a Supabase service-role key in browser code.

### 3. Create the database schema

In the Supabase SQL Editor, create the required `tasks` table and enable Row Level Security:

```sql
create table if not exists public.tasks (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users (id) on delete cascade,
  title text not null,
  cadence text not null check (cadence in ('daily', 'weekly')),
  target_minutes integer not null default 60,
  logged_minutes integer not null default 0,
  created_at timestamptz not null default now()
);

alter table public.tasks enable row level security;

create policy "Users manage their own tasks"
  on public.tasks for all
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);
```

Enable the Email provider under **Authentication → Providers** in Supabase.

#### Optional: cloud-synced time history

The app can use an additional `time_logs` table for cross-device history and analytics. Without this table, the app keeps history locally on the device.

```sql
create table if not exists public.time_logs (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users (id) on delete cascade,
  task_id uuid not null references public.tasks (id) on delete cascade,
  minutes integer not null,
  logged_at timestamptz not null default now()
);

alter table public.time_logs enable row level security;

create policy "Users manage their own logs"
  on public.time_logs for all
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);
```

For live cross-device updates, add both tables to the `supabase_realtime` publication in the Supabase dashboard. ChronosPulse detects whether `time_logs` is available and uses cloud history when configured.

### 4. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite. Without Supabase configuration, choose **Explore in demo mode** to use the app with local sample data.

## How time budgets work

Each budget stores a cadence (`daily` or `weekly`), a target in minutes and the amount logged in the current period.

- Daily budgets roll over at local midnight.
- Weekly budgets roll over on Monday at 00:00 local time.
- Logging time updates the budget progress immediately; the interface also provides an undo action.
- The timer records elapsed time when a session is stopped and can restore an in-progress session after reload.
- Budgets can exceed their target; the interface marks the over-quota state rather than preventing additional logging.

## Build and quality checks

```bash
npm run lint
npm run build
npm run preview
```

The repository currently defines lint, production-build and preview scripts. It does not include a dedicated automated test script.

## Project structure

```text
.
├── public/
│   ├── manifest.webmanifest
│   ├── sw.js
│   ├── icon.svg
│   └── PWA icons
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   ├── main.jsx
│   └── assets/
├── index.html
├── package.json
└── vite.config.js
```

The service worker is registered for production builds. The PWA manifest and icon assets support installation on compatible devices.

---
*ChronosPulse is a portfolio project exploring recurring time budgets, client-side state, cloud persistence and an installable React application.*
# yoursite.lk Dashboard

Agency dashboard for yoursite.lk, a web development agency in Sri Lanka. It is one static file, `index.html`, with no build step.

## Features

- **Dashboard:** today's schedule, next onboarding step for each client, items needing attention, next 14 days.
- **Clients:** a page per client with an onboarding to-do list (new website, redesign or care plan), follow-ups, calls and notes.
- **Auto numbers:** related unique IDs such as `YS-2026-012`, `YS-INV-2026-012-1` (deposit) and `YS-INV-2026-012-2` (final).
- **Outreach:** drag-and-drop board. A card dropped on Success becomes a client.
- **Calendar, Projects, Messages:** bookings and reminders, a project pipeline with payment tracking, and message templates.

## Deploying

Put `index.html` in the root of the repository. On Vercel, import the repository and keep the defaults (Framework: Other, no build command, no output directory).

## Where data is saved

- Opened on claude.ai as an artifact, it uses the built-in artifact database.
- Opened anywhere else (Vercel, GitHub Pages, a local file), it saves to this browser's `localStorage`. Data stays on one device and browser, and is lost if site data is cleared.

For shared, multi-device data, replace the small store at the top of the page with a real backend such as Supabase, with sign-in and row-level security.

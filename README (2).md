# yoursite.lk Dashboard

Agency dashboard for yoursite.lk, a web development agency in Sri Lanka. It is one static file, `index.html`, with no build step.

## Features

- **Dashboard:** today's schedule, next onboarding step for each client, items needing attention, next 14 days.
- **Clients:** a page per client with an onboarding to-do list, follow-ups, calls and notes, client documents (view and download), and an encrypted vault for domain, hosting and website logins.
- **Auto numbers:** related unique IDs such as `YS-2026-012`, `YS-INV-2026-012-1` and `YS-INV-2026-012-2`.
- **Outreach:** drag-and-drop board. A card dropped on Success becomes a client.
- **Calendar, Projects, Messages.**

## Deploying on Vercel

Put `index.html` in the root of the repository. Import the repository in Vercel with the defaults (Framework: Other, no build command, no output directory).

## Data and sign-in (Supabase)

The page saves to the Supabase project `bxkwgjuzmyfaddagieyg` in the `documents` table. You sign in with an email and password. Row-level security means each account can read and write only its own rows, so the public anon key in the file is safe to publish.

First-time setup in the Supabase dashboard (Authentication):

1. **URL Configuration:** set **Site URL** to your Vercel address, for example `https://your-project.vercel.app`.
2. **Sign In / Providers → Email:** either keep **Confirm email** on and press the link in the email, or turn it off for a quicker first sign-in.
3. Open the site and press **Create account** with your own email.
4. Once your account exists, you may turn off **Allow new users to sign up** so nobody else can register.

Vault passwords are encrypted in the browser with your vault passphrase before they reach Supabase. The passphrase is never stored and cannot be recovered.

If you remove the `CONFIG` url and key at the top of the script, the page falls back to saving in this browser only (localStorage).

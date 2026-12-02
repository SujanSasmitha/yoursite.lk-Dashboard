# yoursite.lk Dashboard

Agency dashboard for yoursite.lk, a web development agency in Sri Lanka. It is one static file, `index.html`, with no build step.

## Features

- **Dashboard:** today's schedule, next onboarding step for each client, items needing attention, next 14 days.
- **Clients:** a page per client with an onboarding to-do list, follow-ups, calls and notes, client documents (view and download), and an encrypted vault for domain, hosting and website logins.
- **Auto numbers:** related unique IDs such as `YS-2026-012`, `YS-INV-2026-012-1` and `YS-INV-2026-012-2`.
- **Outreach:** drag-and-drop board. A card dropped on Success becomes a client.
- **Calendar, Projects, Messages.**
- **Project page:** Projects, then Open on a project. Everything for building the site lives here: website assets, encrypted logins and handover checklist, payments, notes and stage. The client page keeps only the client's own details, onboarding, documents, follow-ups, projects and calls.
- **Website assets:** on each project page, upload the logo, photos, brand files and website text (up to 25 MB each) or add links. Files sit in a private Supabase storage bucket, only active team members can open them, and a checklist shows what is still missing.
- **Team:** invite people, give each a role, assign clients, projects, follow-ups, prospects and bookings, and see who did what. A **My work** panel shows each person their own tasks.

## Deploying on Vercel

Put `index.html` in the root of the repository. Import the repository in Vercel with the defaults (Framework: Other, no build command, no output directory).

## Data and sign-in (Supabase)

The page saves to the Supabase project `bxkwgjuzmyfaddagieyg`. Everyone on the team shares one workspace, and every save goes through database functions that check the person's role. The public anon key in the file is safe to publish because nothing can be read or written without a signed-in, active team member.

First-time setup in the Supabase dashboard (Authentication):

1. **URL Configuration:** set **Site URL** to your Vercel address, for example `https://your-project.vercel.app`.
2. **Sign In / Providers → Email:** keep **Confirm email** on (recommended). New people press the link in their email once.
3. Sign in with `bmsujansasmitha@gmail.com`. That account is the **super admin**.
4. Open **Team → Invite a member**, add each person's name, email and role, and copy the invite message from their card. They open the site, press **Create account** with that same email, confirm it, and are let in automatically.

## Interface

Dialogs and notifications are built in and styled after the coss ui look (coss.com/ui is React-only, so its design is matched rather than installed): confirmation dialogs for every delete, toast messages, a progress bar for each upload and a progress dialog with a Cancel button for each download. No external UI library is loaded.

## Roles

| Role | What they can do |
|---|---|
| Super admin | Everything, including other admins and the vault |
| Admin | Day to day management, the team (not super admins) and the vault |
| Project manager | Clients, projects, outreach, calendar, deleting projects |
| Sales | Outreach, new clients, bookings, follow-ups |
| Developer / Designer | Projects, follow-ups, notes, editing clients |
| Viewer | Look only, no vault |

Vault access is switched on per person (admins always have it). People who are not on the team, or whose access is turned off, see a message and no data. Someone who signs up without being invited gets nothing.

Vault passwords are encrypted in the browser with your vault passphrase before they reach Supabase. The passphrase is never stored and cannot be recovered.

If you remove the `CONFIG` url and key at the top of the script, the page falls back to saving in this browser only (localStorage).


Interface polish follows the unslop checklist by Damir Sokolovsky (@heydamir, CC BY 4.0): neutral grey surfaces, the logo blue as the only accent, sentence-case labels, a 4px spacing grid, one type scale, and proposal and invoice numbers in a mono font.

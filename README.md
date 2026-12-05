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

## Client portal

Each client gets one private link, so they can follow their website and send you what you need without an account.

- **Create it:** open the client page, then Client portal, then Create portal link. Copy the link and send it to your client yourself.
- **What the client sees:** a progress bar for each of their projects, your message, progress updates, what you still need from them, an upload box, and the list of files they have sent. Prices, invoices, notes, logins and your other files are never shown.
- **Write what they see:** open a project, then Shared with the client. Add a message, post progress updates, and list what you need (for example "Company logo"). Each request shows Waiting until the client sends a file for it.
- **Files from the client** appear on that project's Website assets with a "From client" label, and the dashboard shows a notice for new ones.
- **Turn it off or replace the link:** both are on the client page. The old link stops working straight away. Anyone who has the link can open the portal, so only send it to your client.
- **Limits:** 25 MB per file, 500 files per client, 80 uploads per hour.
- **Files to upload to GitHub:** `index.html`, `portal.html` and this README. The portal link points to `portal.html` on the same site.
- The portal needs the live Supabase site. It does not work in the preview inside Claude.

### Ant Design look
The dashboard and the client portal follow Ant Design (v5) styling: its blue (#1677ff), 6px corners, 32px inputs and buttons, tags, a flush full-height side menu, modal confirms, top-centre messages and dropdown menus, with Poppins for headings, buttons and menus and Inter for fields and data (loaded from Google Fonts). Ant Design itself is a React library, so the look is matched in plain CSS rather than installed. The dashboard stays one file with no build step.

### Right-click menus
Right-click a client, project, outreach card or campaign for quick actions (open, edit, move stage or section, WhatsApp, copy phone or email, delete). Right-click empty space for New, Search and Go to. Menus follow each person's role, so a viewer sees no edit or delete items. Hold Shift while right-clicking to get the browser's normal menu. Text fields and selected text keep the normal menu too. Arrow keys, Enter and Esc work.

### Marketing
The Marketing tab tracks campaigns (channel, status, budget, spent, leads, clients won) with cost per lead, plus a breakdown by channel. Super admin, admin, manager and sales can edit it; everyone else can view it. Run this in the Supabase SQL editor if you built your database before this version: the `private.can_write` function now allows the `campaigns` collection for those roles (the migration is `marketing_campaigns_write`).

### QR codes
Every active portal link (client or project) shows a QR code that is generated in the browser, with no external service. "Download QR" saves a 1000px PNG you can print or send. The code is removed when the link is turned off and changes when you replace the link.

### Portal layout, preview link and content checklist
The client portal has a side menu (Overview, Website preview, Content checklist, Send files) and a "Hi [first name]" bar at the top. On a phone the menu becomes a row at the top.

- **Website preview**: on a project page, paste the preview address (must start with https://) under "Website preview link" and press Save link. The client sees the link, an Open preview button and a QR code they can scan with a phone.
- **Content checklist**: it is the list of requests on the project. Press "Add standard content checklist" to add the usual items (logo, colours and fonts, photos, page text, contact details and so on). An item ticks itself when the client uploads a file for it.
- Database: the `portal_view` function now also returns the preview link. It is already applied to your live Supabase project. A copy is in `sql/portal_view.sql` for a brand-new database.

### Project portals
Each project can have its own private portal link too (open the project, then "Client portal"). A project link shows only that project and sends uploads to it. The client-wide link on the client page still shows all of the client's projects. Links are separate, so you can turn one off without touching the other. Deleting a project removes its link.

## Analytics (super admin only)

The Analytics tab shows revenue, spend and profit for this month, the last 3 months, this year, the last 12 months, or all time, with a monthly chart, revenue by service, spend by category, top clients and a CSV download.

- **Revenue** is counted from project payments. Tick "Received" for the 30% deposit and the 70% final payment on a project page (or in the project form). The date you tick it is the payment date. Payments you ticked before this update use the project's last update date.
- **Spend** comes from expenses you add on the Analytics tab: hosting, tools, contractors, ads and so on, with an optional project.
- **Access:** only the super admin sees the tab and the expense records. The database enforces this, so other roles cannot read or write expenses even by calling the API. Project values and payment ticks remain visible to the roles that already see projects.
- The tab is hidden on phone-sized screens, like the Team tab.

## UI kit, dark mode and animations
All three pages share one small kit (no libraries). Each page has a theme switch (Light / System / Dark) and an Animations switch; both are remembered in the browser. The dashboard gained: count-up stats, a notification bell fed by "Needs attention", jump-to-client search, a Cards/Table clients view with sorting, paging, row menu and a quick-view drawer, service chips, date-picker popups on every date field, form hints, Analytics donut and profit line chart, and a collapsible sidebar. The portal gained a step tracker, a progress ring on the checklist, a Common questions section and a loading skeleton. The campaign page gained dark mode, scroll-in motion and a smooth FAQ. Not used: the board, bulk-select table and drag-and-drop pieces of the kit, which do not fit these pages.

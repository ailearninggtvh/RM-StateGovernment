# NPCI GR Hub

A government relationship management web app for NPCI state-government work. Covers pipeline tracking, official directories, relationship cadence, meeting prep, case studies, and an editable master-list system. Mobile-first, runs entirely in the browser, data persists in your browser's local storage.

---

## Quick deploy — get a public URL in under 10 minutes

You have three good options. Pick whichever is easiest for you.

### Option A: Vercel via GitHub (recommended for long-term use)

This gives you a permanent public URL and auto-redeploys whenever you update the code.

1. **Create a GitHub account** at https://github.com (free, takes 1 minute).
2. **Create a new repository:** click the `+` icon (top right) → "New repository" → name it `npci-gr-hub` → keep it Private if you prefer → click "Create repository".
3. **Upload these files:** on the repo page click "uploading an existing file" → drag the entire contents of this folder (everything inside `npci-gr-hub/`, including `src/`, `package.json`, `index.html`, etc.) → scroll down → "Commit changes".
4. **Sign up at Vercel:** go to https://vercel.com → "Sign up" → choose "Continue with GitHub" → authorize.
5. **Import the project:** Vercel dashboard → "Add New" → "Project" → find `npci-gr-hub` → click "Import" → leave all defaults → click "Deploy".
6. **Wait ~60 seconds.** When done, Vercel shows a URL like `https://npci-gr-hub-xxxxx.vercel.app`. That's your link.

Bookmark the URL. Open it on your phone or laptop. Done.

### Option B: Netlify Drop (fastest, no GitHub needed)

Best if you just want a URL without setting up GitHub. You'll need to build the app once locally.

1. **Install Node.js** (one-time setup): download from https://nodejs.org (LTS version) and install.
2. **Open a terminal** in this folder. On Mac: open Terminal app, then `cd` into this folder. On Windows: right-click the folder → "Open in Terminal" or "Open in Command Prompt".
3. **Run these commands:**
   ```
   npm install
   npm run build
   ```
   This creates a `dist/` folder with the production-ready site.
4. **Go to https://app.netlify.com/drop** in your browser.
5. **Drag the `dist` folder** onto the Netlify Drop page.
6. You get an instant URL. Sign up (free) to keep the URL permanent.

### Option C: Run locally only (no public URL)

If you want to use it just on your own laptop without deploying:

1. Install Node.js (https://nodejs.org).
2. Open terminal in this folder.
3. Run:
   ```
   npm install
   npm run dev
   ```
4. Open http://localhost:5173 in your browser.

To stop, press Ctrl+C in the terminal.

---

## How to use the app

The sidebar (or hamburger menu on mobile) has 10 sections:

- **Dashboard** — at-a-glance view of pipeline value, overdue actions, touchpoints due, and upcoming milestones.
- **Pipeline** — opportunity tracker, filterable by state and stage, with auto-calculated weighted value.
- **Officials** — directory of contacts with sentiment chips and free-text search.
- **Cadence** — relationship-health view; tap "Log touch" after every interaction.
- **Actions** — follow-up tracker with priority, status, and due-date countdown.
- **Meeting Prep** — structured brief templates that auto-pull state context.
- **Case Studies** — searchable library of NPCI implementations across states.
- **State Profiles** — keep these refreshed quarterly; the Meeting Prep brief reads from here.
- **Product Fit Matrix** — read-only reference grid mapping NPCI products to department use cases.
- **Settings** — edit every master list (products, states, departments, stages, sentiments, priorities, statuses, touch frequencies). Changes apply everywhere immediately.

### Editing master lists

Open Settings. Each list shows current values, an inline editor (click any value to rename), a delete button, and an "Add" input at the bottom. Pipeline stages can be reordered with the up/down arrows. Touch frequencies have an editable "days" value that drives the Cadence health calculation.

### Backups

The app stores data in your browser's localStorage. That means data is **per-browser, per-device** — if you clear your browser's site data, the data is gone. To protect against this:

- Use **Export JSON** (in the sidebar) at least once a week. It downloads a file with everything: master lists, opportunities, officials, actions, cases, meetings.
- Use **Import JSON** to restore from a backup or move data between browsers/devices.

---

## Updating the app later

If you deployed via Vercel + GitHub, just edit the files in your GitHub repo (you can edit directly in the GitHub web UI). Vercel auto-redeploys. Your data is in the browser, not the code, so it survives updates.

---

## Troubleshooting

**`npm install` fails:** make sure you have Node.js 18 or newer (`node --version` to check).

**Vercel build fails:** the most common cause is a missing file. Make sure you uploaded everything including `package.json`, `index.html`, the entire `src/` folder, and config files (`vite.config.js`, `tailwind.config.js`, `postcss.config.js`).

**Data disappeared:** browsers can clear localStorage when storage gets full or when you use private/incognito mode. Always keep a recent JSON export.

**Want to share data with a teammate:** export JSON, share the file, they import it. (If you need real multi-user sync, that's a different architecture — happy to help build one when you're ready.)

---

## Tech stack

- React 18 + Vite (fast build tool)
- Tailwind CSS (utility styling)
- lucide-react (icons)
- Fonts: Fraunces (serif headings), IBM Plex Sans (body), IBM Plex Mono (data)
- No backend, no database, no API keys — runs entirely in the browser.

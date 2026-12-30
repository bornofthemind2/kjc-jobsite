# KJC Jobsite

Job, estimate and invoice management for an independent renovation and moving
contractor. One self-contained HTML file — no build step, no dependencies, no
server code.

## What a first-time visitor sees

The first visit opens a **welcome page** explaining what the app is for, with two
ways in:

- **See it in action** — loads a sample company (5 customers, 6 jobs, 4 invoices,
  3 estimates, a 29-line price book) and runs an eight-step guided tour that
  walks the dashboard, schedule, job detail, invoices and the importer.
- **Start with my own data** — goes straight to an empty app.

After that first visit the app opens directly. The tour can be replayed from the
sidebar ("Take the 60-second tour") or from **Settings → Show me around**, which
also reopens the welcome page. Sample data is removed by **Settings → Erase
everything**.

## Editing it

`index.html` is generated — edit `jobsite.html` (the artifact source) and run
`node build.js`, which wraps it in a standalone `<html>` document and refuses to
write the file if the script does not parse.

## Deploying to Render

### 1. Create an empty repo on GitHub

Go to <https://github.com/new>

- **Repository name**: `kjc-jobsite`
- Leave **Add a README**, **.gitignore** and **license** all unchecked —
  the push below expects an empty repo
- Public or private both work; Render can deploy either

### 2. Push these files

Open a terminal in the folder holding `index.html`, `render.yaml` and this
file, then run:

```bash
git init
git add -A
git commit -m "KJC Jobsite"
git branch -M main
git remote add origin https://github.com/bornofthemind2/kjc-jobsite.git
git push -u origin main
```

If Git asks for a password, use a Personal Access Token, not your account
password — GitHub stopped accepting passwords over HTTPS. Create one at
<https://github.com/settings/tokens> with the `repo` scope.

### 3. Deploy on Render

At <https://dashboard.render.com>:

1. **New +** → **Static Site**
2. Connect GitHub and pick `bornofthemind2/kjc-jobsite`
3. **Publish directory**: `.`
4. **Build command**: leave empty
5. **Create Static Site**

You get `https://kjc-jobsite.onrender.com` (Render appends a suffix if that
name is taken). Static sites are free and do not sleep.

`render.yaml` is included, so **New +** → **Blueprint** pointed at the repo
works too and skips the form.

## Where your data lives — read this

This app stores everything in the browser's `localStorage`.

- Data never leaves the device it was entered on.
- **It does not sync.** Jobs added on your phone will not appear on your laptop.
- Clearing browsing data, or "clear site data", erases it.
- Anyone who opens the URL gets their own empty copy — they cannot see yours.

The URL is public. That does not expose your records (they are not on the
server), but anyone with the link can open a blank copy of the app.

If you need one shared, synced set of records across devices, this static
deployment is the wrong shape for it and needs a real backend and a login.

## Backing up

Settings → **Jobs CSV / Invoices CSV / Customers CSV** downloads your data.
Do this regularly — browser storage is not a backup.

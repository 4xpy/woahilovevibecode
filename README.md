# RBXM Hub

A Roblox script and model hub with username accounts, safe-word password reset, script uploads, moderation, an admin area, data export, account deletion and legal pages.

The backend is Node.js with Express and the built-in SQLite database. The frontend is plain HTML, CSS and JavaScript, served by the same server.

## What is included

- **Accounts:** username and password sign-up (no email needed). A **safe word**, chosen at sign-up, resets a forgotten password. Change your password or safe word from the account page. Account deletion.
- **Security:** bcrypt password hashing (cost 12), passwords 10 to 72 characters, random session tokens stored hashed, httpOnly SameSite cookies, CSRF tokens and a required request header on every state-changing call, login lockout after 10 failures, rate limiting, security headers with a Content-Security-Policy, login timing equalization, generic responses on login and reset.
- **Uploads:** one file per script: `.lua`, `.txt`, `.html` or `.js` (256 KB limit), plus an optional preview image (PNG, JPEG or WebP, 2 MB, checked by file content). HTML and JS are stored and shared as text and never run on the site, must be UTF-8 text with no NUL bytes, stored under random names outside the web folder, downloads served as text with `nosniff`, private scripts visible only to their owner and admins.
- **Look and feel:** light and dark mode (follows the device by default, with a toggle in the top bar that is remembered in the browser), smooth page and card transitions, and motion turned off for visitors who set reduced motion.
- **Library:** public scripts with search and category filter, view, copy, download and report.
- **Admin:** overview, report queue, an editable table of every script (name, description, category, tutorial, visibility, with Save, Hide/Restore and Delete), user list with role changes, audit log. Every admin edit and delete is recorded. Every admin change and every admin view of a script is logged.
- **Privacy:** data export as JSON (includes script contents, never password hashes), account deletion that removes files.
- **Legal pages:** privacy policy, terms, cookie policy and imprint, as drafts with clearly highlighted placeholders. They are not legal advice and are not claimed to be compliant.

## Requirements

- Node.js 22.13 or newer. Node prints an "ExperimentalWarning" for its built-in SQLite module. This is expected on Node 22.

## Install and run locally

```bash
npm install
cp .env.example .env        # optional for local use; defaults work
npm start                   # http://localhost:3000
```


Run the tests:

```bash
npm test
```

## Create an admin

Admin is not granted from the website, so nobody can promote themselves. Register on the site first, then run this on the computer or server that runs the site:

```bash
npm run make-admin -- your_username
```

Restart the server and log in again to see the Admin link.


## Deploy

### Easiest: Render (about four steps, public URL like https://rbxm-hub.onrender.com)

1. Create a GitHub repository and upload the project files. Unzip the project first, and upload the files inside it, not the zip itself. `.env` and `data/` are excluded automatically by `.gitignore`.
2. In Render, choose **New → Blueprint**, connect the repository, and click **Apply**. The `render.yaml` file sets up the service, the disk, and the settings.
3. When Render asks for `ADMIN_USERNAME`, type the username you will register with. That account becomes the admin when it signs up.
4. Open the URL Render shows, register with that username, and you have admin access.

The Blueprint uses Render's free plan. Free plans have no disk, so accounts and uploads are erased whenever the site restarts or redeploys, and the site sleeps after inactivity. For permanent data, change the plan to `starter`, add a disk at `/var/data`, and set `DATA_DIR=/var/data`.

### Other hosts


1. **Use a server with HTTPS.** Put Nginx, Caddy or another reverse proxy in front of the app, with a certificate (Let's Encrypt works well). Set `COOKIE_SECURE=true` and `APP_URL` to the `https://` address.
2. **Set `TRUST_PROXY=true`** only when the proxy sets `X-Forwarded-For`. Otherwise rate limits see the proxy's address for every user.
3. **Keep the safe word safe.** There is no email reset. Anyone who knows a user's username and safe word can reset that account's password.
4. **Keep data out of the web root.** `DATA_DIR` holds the database and uploads. Do not point Nginx or any static server at it. Restrict permissions (`chmod 700 data`).
5. **Run under a process manager** such as systemd or pm2, so the app restarts after crashes or reboots.
6. **Back up `DATA_DIR`** regularly (database and uploads together). Test a restore.
7. **Create the admin** with `npm run make-admin -- you@example.com`.
8. **Complete the legal pages** (see below) before inviting anyone.

Example Nginx location for the app on port 3000:

```nginx
server {
    listen 443 ssl;
    server_name scripts.example.com;
    # ssl_certificate and ssl_certificate_key lines from your certificate setup
    client_max_body_size 300k;
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $host;
    }
}
```

## Project layout

```
src/
  index.js        server entry point
  app.js          Express setup, security headers, error handling
  routes.js       all API routes (accounts, scripts, admin)
  auth.js         sessions, CSRF, password hashing, access checks
  db.js           database schema
  config.js       environment settings
  make-admin.js   grants the admin role from the command line
public/
  index.html, app.js, style.css   frontend (SF Pro fonts in public/fonts)
  legal/          privacy, terms, cookies, imprint (drafts)
tests/
  app.test.js     backend tests
```

## Testing status

- **Backend tests (23):** all pass with `npm test`. They cover sign-up with username and safe word, login lockout, safe-word password reset, password and safe-word changes, upload validation, private and public access, RBXM models and thumbnails, views and trending, reporting, admin access and moderation, data export without password hashes, and account deletion.
- **Browser checks (14):** run in a simulated browser (jsdom) against the live server. They cover sign-up, login, logout, password reset with the safe word, uploads, the library, "View code" and trending. They were **not** run in a real browser, so layout and mobile are untested.
- **Not tested:** HTTPS and the reverse proxy, load under traffic, a penetration test, and the upload form from a real file picker.

## Remaining issues and items to verify

**Legal (needs a qualified lawyer before launch):**
- Privacy policy: controller details, legal basis per purpose, retention periods (including backups and logs), processors, data processing agreements, the DPO or privacy contact, and the Article 13 information.
- Terms: minimum age, liability clause, governing law and jurisdiction, and the handling of uploaded content and copyright (DMCA or equivalent notice process if needed).
- Imprint: under German law (§ 5 DDG) a commercial site needs an imprint with the operator's details. All fields are left blank on purpose.
- Trademark: the site says it is not affiliated with Roblox. Check that wording.
- Cookies: only the strictly necessary `sid` cookie is set, so no consent banner is included. Re-check this if you add analytics or embeds.

**Font:** the SF Pro files come from your zip. Apple's font licence must allow use on a public website. Check it before launch.

**Product gaps:**
- Uploads are text-only and are not scanned for malicious Lua. Reports and moderators are the only safeguard. Consider automated checks and clear rules.
- No two-factor authentication.
- The admin audit log is never pruned. Set a retention policy.
- Uploads are limited to 200 per user, but there is no total storage quota.
- Only SQLite. For many users, move to PostgreSQL and object storage.
- Accessibility has been partly considered (labels, focus outlines, contrast) but not audited.
- Dark mode works, but the design has not been reviewed in a real browser.

**Operational:** monitoring, error alerting, and an uptime check are not included.

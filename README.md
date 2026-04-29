# LinkProbe — Broken Link Crawler

Web UI wrapper for the broken link crawler.  
**Backend**: Railway (Node.js + Puppeteer)  
**Frontend**: Vercel (React + Vite)

---

## Project structure

```
crawler-app/
├── backend/
│   ├── server.js        Express API
│   ├── crawler.js       Crawler logic (extracted from original script)
│   ├── package.json
│   └── nixpacks.toml    Railway build config (installs Chromium)
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── App.css
    │   └── main.jsx
    ├── index.html
    ├── package.json
    ├── vite.config.js
    └── vercel.json      API proxy rewrite rules
```

---

## Deploy: Backend on Railway

1. Push the `backend/` folder to a GitHub repo (or the whole monorepo).
2. Go to [railway.app](https://railway.app) → New Project → Deploy from GitHub.
3. Select the repo. Railway auto-detects `nixpacks.toml` and installs Chromium.
4. Set these **environment variables** in Railway dashboard:
   ```
   PORT=3001
   PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
   PUPPETEER_EXECUTABLE_PATH=/run/current-system/sw/bin/chromium
   ```
5. After deploy, copy your Railway public URL, e.g.:
   `https://crawler-backend-production.up.railway.app`

---

## Deploy: Frontend on Vercel

1. Push the `frontend/` folder to GitHub.
2. Go to [vercel.com](https://vercel.com) → New Project → Import repo.
3. Set the **root directory** to `frontend/` if using a monorepo.
4. Add this **environment variable** in Vercel:
   ```
   VITE_API_URL=https://YOUR_RAILWAY_URL
   ```
5. In `vercel.json`, replace `YOUR_RAILWAY_URL` with the actual Railway URL.
6. Deploy. Vercel gives you a free `.vercel.app` domain.

---

## Local development

```bash
# Terminal 1 — backend
cd backend
npm install
node server.js

# Terminal 2 — frontend
cd frontend
npm install
npm run dev
# Opens at http://localhost:5173
# VITE_API_URL defaults to http://localhost:3001
```

---

## How it works

1. User fills the config form in the React UI.
2. Frontend POSTs the config to `POST /api/crawl` on Railway.
3. Railway starts the Puppeteer crawler in the background and returns a job ID.
4. Frontend opens a Server-Sent Events stream (`GET /api/crawl/:id/stream`).
5. Progress lines stream in real-time into the log view.
6. When done, stats appear and an "Open report" button fetches the HTML report
   (`GET /api/crawl/:id/report`) in a new tab.

---

## Notes

- Jobs are stored in-memory on Railway. If the Railway instance restarts mid-crawl,
  the job is lost. This is fine for personal use — just re-run.
- Railway free tier sleeps after inactivity. First request may take ~10s to wake.
- Passwords are sent over HTTPS but stored in Railway's memory only for the duration
  of the crawl. Do not use this for highly sensitive production credentials.

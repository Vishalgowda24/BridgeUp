# Deploy BridgeUp to Render (free demo)

This repository is configured as two Render services: a static React/Vite frontend and a FastAPI API. It includes the curated SQLite demo database.

## Important free-plan behavior

The free API service's filesystem is temporary. The app can write to SQLite while running, but edits can disappear when the service spins down, restarts or redeploys. The bundled database restores the curated demo records on a fresh deploy. Free services may also take about a minute to wake after 15 minutes without requests.

## 1. Put this folder in a Git repository

Create a private GitHub repository and upload the contents of this folder. Keep `backend/bridgeup.db` in the repository because it contains the curated demo data. Do not upload `.env` files, API keys or passwords.

## 2. Create both services from the Blueprint

In Render, select **New → Blueprint**, connect the repository and apply `render.yaml`. It creates:

- `bridgeup-api`: FastAPI service, with `/api/health` as its health check.
- `bridgeup-web`: Vite static site, configured to call `https://bridgeup-api.onrender.com/api`.

If Render cannot use either suggested service name and assigns a different URL, update both environment values:

- On `bridgeup-web`, set `VITE_API_BASE_URL` to `https://<actual-api-host>/api`, then redeploy the static site.
- On `bridgeup-api`, set `BRIDGEUP_ALLOWED_ORIGINS` to `https://<actual-frontend-host>`, then redeploy the API.

The Blueprint generates a placement staff key. Find it in the API service's environment settings if you need the placement staff view.

## 3. Verify

Open `https://bridgeup-api.onrender.com/api/health`. The response should show `status: "ok"` and `database: "connected"`. Then open `https://bridgeup-web.onrender.com` and check the student profiles, roadmap, experiences, projects, Circles, analytics and alumni/company demo sections.

If the frontend loads but API requests fail, check that `VITE_API_BASE_URL` ends in `/api`, that `BRIDGEUP_ALLOWED_ORIGINS` exactly matches the frontend URL, and redeploy both services after changing either value.

## Data and demo disclosures

- Company records are reference demo data; verify recruitment details with official sources.
- Alumni profiles are fictional demo profiles.
- Do not use this public demo with real student records or credentials.
- This free setup is for a hackathon demo, not persistent production use.

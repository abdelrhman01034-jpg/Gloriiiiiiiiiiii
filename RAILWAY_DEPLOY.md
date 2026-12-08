# Bodi V2 — Railway Deployment

## Deploy
1. Push this folder to a private GitHub repository and connect it to Railway.
2. Add a Railway Volume and mount it at `/data`.
3. Set these Railway variables:
   - `ADMIN_PASSWORD`: a strong, unique password (at least 12 characters).
   - `BODI_DATA_DIR`: `/data` (keeps users, squads, accounts, and token data across deploys).
   - `PORT`: leave unset; Railway supplies it automatically.
4. Deploy using the included `railway.json` (`python app.py`).

## First login
Open the service URL. The administrator username is `admin`; use the `ADMIN_PASSWORD` variable as its password. The server refuses to authenticate anyone until `ADMIN_PASSWORD` is configured.

## User management
Public registration is disabled. Create standard accounts from the Admin Panel. Each user has an individual squad limit. The limit is checked server-side when a squad is created. Lowering a limit never deletes existing squads.

## Data and security
- The Railway Volume mounted at `/data` is required for persistence. Without it, runtime JSON data may be lost on redeploy.
- Do not commit `users.json`, account files, token caches, or secrets.
- Only the `admin` record has administrator privileges; accounts created in the panel are always standard users.
- Guest account name/password prefixes are set to `3m_Bodi`.

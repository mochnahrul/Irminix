# Deployment Guide (Vercel + Google Cloud Run)

Because **Irminix** is completely stateless (no database), it deploys cleanly to **Google Cloud Run** (Backend) and **Vercel** (Frontend) with near-zero or free-tier operating costs.

---

## 1. Backend Deployment — Google Cloud Run

### Prerequisites
- Google Cloud CLI (`gcloud`) installed and authenticated (`gcloud auth login`)
- A GCP Project with Cloud Run & Cloud Build APIs enabled (`gcloud config set project YOUR_PROJECT_ID`)
- Ensure [`backend/.gcloudignore`](../backend/.gcloudignore) is present so `.venv/`, `__pycache__/`, and `.env` are **not** uploaded during source deployment.

### Initial Deploy (from `backend/`)

```powershell
cd backend

gcloud run deploy irminix-api `
  --source . `
  --region asia-southeast1 `
  --allow-unauthenticated `
  --min-instances 0 `
  --max-instances 3 `
  --memory 512Mi `
  --cpu 1 `
  --timeout 60 `
  --set-env-vars "ENKA_USER_AGENT=Irminix/1.0,FRONTEND_URL=https://your-app.vercel.app" `
  --set-env-vars "GEMINI_API_KEY=your_gemini_api_key_here"
```

### Cost & Performance Notes
- `--min-instances 0`: Scales to zero when idle so you stay within Cloud Run's **free tier** (2 million requests / 360,000 vCPU-seconds per month).
- `--memory 512Mi`: Holds the bounded in-memory `TTLCache` (`max_size=2000`) comfortably.
- `--workers 1` (default in `Dockerfile`): Required so all requests in an instance share the same in-memory `TTLCache`.
- After deployment, copy the generated Cloud Run URL (e.g., `https://irminix-api-xxxx-as.a.run.app`) and verify `https://irminix-api-xxxx-as.a.run.app/health`.

### Updating an Existing Backend Deployment (Redeploy)

Whenever you change backend code (e.g., updating `TIER_OVERRIDES` in `tierlist_service.py` or fixing a service):

```powershell
cd backend

# Ensure the active GCP project is selected
gcloud config set project YOUR_PROJECT_ID

# Rebuild & deploy new revision (preserves existing env vars)
gcloud run deploy irminix-api `
  --source . `
  --region asia-southeast1
```

- **Updating environment variables only** (without rebuilding code):
  ```powershell
  gcloud run services update irminix-api `
    --region asia-southeast1 `
    --update-env-vars "KEY=VALUE"
  ```
- **Verify the new revision**:
  - Check `/health` (returns `status: "healthy"` and `cache.active_entries`).
  - To clear in-memory caches on a running revision without redeploying, call `POST /api/cache/clear`.

---

## 2. Frontend Deployment — Vercel

1. Push the repository to GitHub (ensure `.env` is ignored via `.gitignore`).
2. In **Vercel Dashboard → Add New Project**, import your repository and set:
   - **Root Directory**: `frontend`
   - **Framework Preset**: `Vite`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
3. Add the **Environment Variable** in Vercel:
   - `VITE_API_URL` = `https://irminix-api-xxxx-as.a.run.app` *(no trailing slash)*
4. Deploy!

---

## 3. Post-Deploy CORS Check

Once Vercel assigns your production domain (e.g. `https://irminix.vercel.app`), update `FRONTEND_URL` on Cloud Run so `CORSMiddleware` allows requests from your exact Vercel origin:

```powershell
gcloud run services update irminix-api `
  --region asia-southeast1 `
  --update-env-vars "FRONTEND_URL=https://irminix.vercel.app"
```

---

## 4. Production Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `gcloud run deploy` hangs on `Uploading sources...` | Missing `.gcloudignore` causes `.venv/` to be zipped & uploaded | Ensure `backend/.gcloudignore` exists and ignores `.venv/`, `__pycache__/`, `.env` |
| `PoolTimeout()` in Cloud Run logs | Connection pool saturated by concurrent upstream calls | Verified fixed in `http.py` (`max_connections=100`, `pool=30s`), lazy heavy indexing in `main.py`, and `Semaphore(3)` in `database_service.py` / `planner_service.py` |
| `404 Character '...' not found` during Yatta hiccup | `/avatar/{id}` timed out on Cloudflare | `catalog_service.py` now falls back to `/avatar` summary + Helper Team builds with a 30s retry TTL |
| Browser CORS error calling Cloud Run from Vercel | `FRONTEND_URL` mismatch or trailing slash | Update `FRONTEND_URL` via `gcloud run services update` to match the exact Vercel origin |

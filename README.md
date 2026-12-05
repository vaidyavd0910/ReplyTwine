# ReplyTwine

## Deploy frontend and API as separate Vercel projects

Create two Vercel projects from this repository:

1. **Frontend:** Set the Root Directory to `frontend/my-react-app`. Vercel
   should detect Vite; use `npm run build` and `dist` if prompted. Add
   `VITE_API_URL` with the deployed API base URL, ending in `/api` (for example,
   `https://your-api.vercel.app/api`).
2. **API:** Create another project from the same repository and set its Root
   Directory to `backend`. It should detect the Node.js API functions.

Add these environment variables to the **API** project:

- `OPENAI_API_KEY`
- `SUPABASE_URL`
- `SUPABASE_SECRET_KEY`
- `FRONTEND_URL` — the deployed frontend's origin, such as
  `https://your-frontend.vercel.app` (no trailing slash).

`OPENAI_MODEL` and `OPENAI_VISION_MODEL` are optional. Redeploy both projects
after adding or changing environment variables. The frontend uses
`http://localhost:5000/api` during local development; `VITE_API_URL` points it
to the separately deployed API in production.

The screenshot extraction endpoint accepts up to 10 images of 5 MB each, but
Vercel Functions have a smaller request-body limit. Large or multiple screenshot
uploads may therefore fail after deployment; use direct object-storage uploads
if that workflow needs to support large batches.

The root `vercel.json` remains available for deploying the frontend and API
together as one Vercel project instead.
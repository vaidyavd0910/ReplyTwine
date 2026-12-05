# ReplyTwine

## Deploy to Vercel

Create one Vercel project from this repository and keep the **Root Directory**
at the repository root (`.`). The root `vercel.json` builds the Vite frontend
and serves the Express API from the same project. Do not select `frontend` or
`backend` as the project root.

Add these environment variables to the Vercel project:

- `OPENAI_API_KEY`
- `SUPABASE_URL`
- `SUPABASE_SECRET_KEY`

`OPENAI_MODEL` and `OPENAI_VISION_MODEL` are optional. Redeploy after adding or
changing environment variables. The frontend uses `/api` on Vercel and
`http://localhost:5000/api` during local development, so no `VITE_API_URL` is
needed for production.

The screenshot extraction endpoint accepts up to 10 images of 5 MB each, but
Vercel Functions have a smaller request-body limit. Large or multiple screenshot
uploads may therefore fail after deployment; use direct object-storage uploads
if that workflow needs to support large batches.
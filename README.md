# ReplyTwine

## Deploy to Vercel

Import this repository into Vercel with the repository root (`.`) as the project
root. The root `vercel.json` builds the Vite frontend and routes `/api/*` to the
Express serverless function.

Add these environment variables in the Vercel project settings for each
environment you deploy:

- `OPENAI_API_KEY`
- `SUPABASE_URL`
- `SUPABASE_SECRET_KEY`

`OPENAI_MODEL` and `OPENAI_VISION_MODEL` are optional. Redeploy after adding or
changing environment variables. The frontend uses `/api` on Vercel and
`http://localhost:5000/api` during local development; set `VITE_API_URL` only
when you need to override that API base URL.

The screenshot extraction endpoint accepts up to 10 images of 5 MB each, but
Vercel Functions have a smaller request-body limit. Large or multiple screenshot
uploads may therefore fail after deployment; use direct object-storage uploads
if that workflow needs to support large batches.
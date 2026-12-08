# OXVRI Portfolio
Responsive React + Vite portfolio connected to the existing OXVRI Supabase project.

## Features
- Public portfolio, About and Contact sections
- All / landscape 16:9 / portrait 9:16 gallery filters
- Supabase email/password admin sign-in
- Admin create, edit, publish/hide and delete projects
- Video and thumbnail uploads to `oxvri-media`
- Mobile responsive layout and Vercel SPA rewrite

## Supabase setup
1. Copy `.env.example` to `.env`.
2. In Supabase Dashboard → Project Settings → API Keys, copy the **publishable key** (starts `sb_publishable_`).
3. Paste it into `VITE_SUPABASE_PUBLISHABLE_KEY` in `.env`.
4. Never put a secret/service-role key in this frontend. The existing `projects` table and `oxvri-media` bucket must retain the admin-only RLS and Storage policies already configured.

## Run
Install Node.js, then run `npm install`, `npm run dev`. Build using `npm run build` (output folder `dist`).

## Deploy free on Vercel
Push this folder to GitHub, import the repository in Vercel, use build command `npm run build` and output directory `dist`. Add `VITE_SUPABASE_URL=https://kajlkwvtuxmahssfpucy.supabase.co` and your `VITE_SUPABASE_PUBLISHABLE_KEY` as Vercel environment variables, then deploy.

## Before launch
Replace the sample social URLs and `hello@oxvri.com` contact email in `src/main.jsx` with your real business links. The source package is not itself a live/deployed website. Vercel assigns the public URL after deployment.

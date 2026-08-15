# Archita's 20th Birthday Site

A single-page static site (HTML/CSS/JS all in `index.html`).

## Deploy on Render

1. Put the contents of this folder into a GitHub (or GitLab) repo.
   - `index.html` — the site itself (renamed from `archita-20th-bts.html` so Render serves it as the homepage)
   - `render.yaml` — optional config Render reads automatically
   - `song.mp3` — **add this yourself**, see note below
2. Go to https://dashboard.render.com → **New +** → **Static Site**.
3. Connect the repo.
4. Settings:
   - **Build Command:** leave blank
   - **Publish Directory:** `.`
5. Click **Create Static Site**. Render will give you a live `.onrender.com` URL in a minute or two.

If you commit `render.yaml`, Render will pick up these settings automatically via "New + → Blueprint" instead of step 4.

## About the background music

The page looks for a file called `song.mp3` in the same folder as `index.html`
(see the `<audio>` tag). It isn't included here — drop your own MP3 into the
repo as `song.mp3` before deploying, or the site will just show a small
"add a song.mp3 file" note and play silently.

## Everything else

All images are already hosted on Cloudinary and the fonts load from Google
Fonts, so no other paths or code needed to change — this is a plain static
site with no build step and no backend.

StreetSpark Media — Static Site (Deployable)
===========================================

What's included
---------------
- index.html — Full static site using Tailwind CDN.
- assets/logo.svg — Simple gradient logo.
- README.md — this file.
- LICENSE — MIT

How to get full access
----------------------
You've been given the full site source. To modify the site:
- Edit index.html directly (text changes, images, links).
- Replace assets/logo.svg for a new logo.
- For hosting, follow one of the deployment options below.

Deploying (Vercel) — fastest
----------------------------
1. Go to https://vercel.com and sign up / log in.
2. Click "New Project" → "Import Git Repository".
3. Create a new Git repository (GitHub/GitLab/Bitbucket) and push the project folder.
4. In Vercel, import the repo. For a static site, Accept defaults and deploy.
5. Vercel gives you a live URL. You can connect your custom domain in Settings.

Deploying (Netlify)
-------------------
1. Go to https://app.netlify.com and sign up / log in.
2. Click "New site from Git" and connect your repo (GitHub/GitLab/Bitbucket).
3. Select the repository and deploy the site (no build command needed).
4. Configure domain settings in Netlify dashboard.

Deploy locally (dev)
--------------------
- Open index.html in any browser to preview.
- Use a simple static server for local testing:
  - Python 3: `python -m http.server 8000` in the project folder.
  - Node: `npx serve` (install serve if needed).

Editing suggestions
-------------------
- Images: replace the Unsplash URLs with your own hosted images (in assets/).
- Contact form: replace the Formspree action with your own or integrate via Zapier.
- Add Google Analytics or Pixel by inserting the script tags in <head>.

Want me to deploy for you?
--------------------------
I can't directly deploy to your hosting account without credentials, but I can:
- Provide step-by-step commands to deploy to Vercel/Netlify.
- Create a GitHub repo and push code if you authorize a GitHub connection (instructions).
- Walk you through every step while you paste me outputs.

If you want, tell me which deployment option (Vercel or Netlify) and I will give exact, copy-paste commands to finish the deploy.

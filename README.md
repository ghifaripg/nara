# NARA Interior website

A responsive, bilingual portfolio site built with plain HTML, CSS, and JavaScript. No build step or dependency install is needed.

## Run locally

From this folder, run `python -m http.server 8000`, then open `http://localhost:8000`.

## Update the portfolio

- Replace or add project photographs in `images/` and update the `photos` list in `main.js`.
- Project videos are in `videos/`; update the video sources in the portfolio section of `index.html` when adding or replacing clips.
- WhatsApp contact is configured as `https://wa.me/6281383946594`. The inquiry form opens a WhatsApp chat with the visitor's message prefilled.

## Deploy to Vercel

This is a static site, so it has no build step:

1. Put the contents of this project folder in a GitHub repository and push the repository.
2. Sign in to [Vercel](https://vercel.com/), choose **Add New → Project**, and import the repository.
3. Set **Framework Preset** to **Other**, leave **Build Command** and **Output Directory** empty, and set the project root to the folder containing `index.html`. Vercel can serve the plain HTML/CSS/JS files directly.
4. Select **Deploy**. Vercel will provide a public URL; future pushes to the connected branch will redeploy the site.

You can also deploy with the Vercel CLI from this folder: install the CLI, run `vercel`, follow the prompts, then run `vercel --prod` for the production deployment.

## Supplied assets

The logo and six interior photographs are in `images/`. Three supplied project videos are in `videos/`. Original files remain in `decor/`.

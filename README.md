# Sarakpy Ny — personal website

Astro portfolio prepared locally with profile content as of December 2026.

## Local preview

Requires Node.js 22.12 or newer. From this folder:

```sh
npm install
npm run dev
```

Open the local URL printed in the terminal (normally http://localhost:4321).
Edits reload automatically. Press Ctrl+C to stop the preview.
If dependencies are already installed, only `npm run dev` is needed.

To check the production build:

```sh
npm run build
npm run preview
```

## Publishing

Local edits and preview commands do not publish the website. The GitHub Actions
workflow deploys the site when changes are pushed to `main`, or when the workflow
is manually triggered.

## Chatbot

`chatbot-backend/` is a separate Git repository deployed to Vercel. Its local
knowledge base has also been updated for December 2026. The website currently
calls the live Vercel endpoint, including during local preview, so chatbot answers
will reflect the deployed backend until that project is separately updated.

For local preview of the updated chatbot backend, optional logging configuration,
and automated tests, see [the chatbot backend guide](chatbot-backend/README.md).
Set `PUBLIC_CHAT_API_URL` when starting Astro to point it at the local backend.


## Merge and publish the December update

Commit any pending changes on each update branch first, then run:

```sh
cd ~/sarakpyny.github.io/chatbot-backend
git fetch origin
git switch main
git pull --ff-only origin main
git merge december-2026-update
git push origin main

cd ~/sarakpyny.github.io
git fetch origin
git switch main
git pull --ff-only origin main
git merge december-2026-update
git push origin main
```

# Sarakpy Ny — personal website

Personal academic website built with Astro: [sarakpyny.github.io](https://sarakpyny.github.io/).

## Local preview

Requires Node.js 22.12 or newer.

```sh
npm install
npm run dev
```

Open the local URL printed in the terminal. If dependencies are already installed,
only `npm run dev` is needed.

To build and preview the production version:

```sh
npm run build
npm run preview
```

## Deployment

Pushing changes to `main` automatically deploys the website through GitHub Actions
and GitHub Pages. Local edits and previews do not publish changes.

## Chatbot

The chatbot backend is a [separate repository](https://github.com/sarakpyny/sarakpy-chatbot-backend)
deployed to Vercel. Backend changes must be committed and deployed separately.
See its README for setup and testing instructions.

The website uses the live chatbot by default, including during local preview.
Set `PUBLIC_CHAT_API_URL` to use a local backend instead.

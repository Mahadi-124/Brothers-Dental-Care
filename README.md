# Brothers Dental Care — Website

This project contains a Next.js frontend and a Google Apps Script web app for integrating with Google Sheets. Follow the README to set up the Sheets, deploy the Apps Script, and run the site locally.

Quick start:

1. Install dependencies:

```bash
cd "d:/vs projects aug 26"
npm install
```

2. Run dev server:

```bash
npm run dev
```

3. Create and deploy the Google Apps Script as described in `gapps/README.md`.

Deployment note:
- In Vercel, set the project root to the folder that contains `package.json`, `pages/`, `public/`, and `styles/`.
- Do not deploy a parent folder that lacks the Next.js app files.

Environment setup:

- Create a file named `.env.local` in the project root.
- Add `NEXT_PUBLIC_APPS_SCRIPT_BASE=https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec`

When deployed, the homepage will read offers, availability, and content from your Google Sheet.


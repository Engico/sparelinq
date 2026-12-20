# SPARELINQ demo

**Find. Connect. Procure.**

SPARELINQ is an AI-powered industrial spare-parts discovery network. It helps factories find spare parts held by nearby factories, dealers and repair workshops, and lets them request a quotation.

This repository is a working front-end demo built for the Junction 2027 Hackathon (presented by Advantage Vidarbha, Nagpur) by Team Chhole-Bhature: Supesh Khade, Om Athawale, Mrunali Gondane and Tanushree Wakde.

## What the demo does

- **Landing page** with the problem, how SPARELINQ works, and a "Try the demo" call to action.
- **Smart part search** for the demo inventory. Results are classified as exact matches or potential matches. Potential matches are flagged for technical validation and are never presented as confirmed replacements. Results can be sorted by match, distance, verification, price or quantity.
- **Request for quotation (RFQ)** flow. Send a request, simulate a supplier reply, and mark it completed.
- **Inventory** management. Search, update quantity and status, add a part, and delete a demo record.
- **Supplier network** list with verification summary.

All businesses, locations, prices and inventory are **fictional demo data**. No real partnerships are implied.

## Important limits

- This is a single static page (`index.html`). It has no backend, database or login.
- Changes (new parts, edited quantities, RFQs) live only in the browser tab. They reset when the page reloads.
- Not included yet: Supabase persistence, Gemini-based AI normalisation, CSV/Excel/PDF upload, the dashboard, a separate part-details page, a map view, and manufacturer filtering.
- No API keys or secrets are used. Nothing in this repository needs an environment variable.

## Project structure

```
sparelinq-demo/
├── index.html    The whole app: HTML, CSS and JavaScript in one file
├── README.md     This file
└── .gitignore
```

Fonts load from Google Fonts. If the page is offline, it falls back to system fonts.

## Run locally

No install or build step is needed.

- **Simplest:** double-click `index.html` to open it in a browser.
- **With a local server** (recommended, so every link behaves like the deployed site):
  ```bash
  cd sparelinq-demo
  python3 -m http.server 8000
  ```
  Then open http://localhost:8000.

## Deploy on Netlify

Option A, drag and drop (fastest):
1. Go to Netlify Drop (app.netlify.com/drop).
2. Drag the `sparelinq-demo` folder onto the page.
3. Netlify returns a public HTTPS link. Share that link with the judges.

Option B, from GitHub (repository must be pushed first, see below):
1. In Netlify, choose **Add new site → Import an existing project → GitHub**, and select the repository.
2. Leave **Build command** empty.
3. Set **Publish directory** to `.`
4. Click **Deploy**.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import the GitHub repository.
2. Set **Framework Preset** to **Other**.
3. Leave **Build Command** and **Output Directory** empty. Vercel serves `index.html` from the root.
4. Click **Deploy**. Vercel returns a public HTTPS URL.

## Put the code on GitHub

Create an empty repository on GitHub (set it to **Public** if the judges need to view it), then run from inside the `sparelinq-demo` folder:

```bash
git init
git add .
git commit -m "SPARELINQ demo for Junction 2027"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Or, without the command line, upload the files through GitHub's **Add file → Upload files** option.

## Using the demo

1. Open the **Search** page. The example query is pre-filled: SKF 6205 bearing, quantity 4, urgent, Butibori.
2. Review the three results. The verified exact match from Factory B ranks first. The potential match from Workshop D is flagged for technical validation.
3. Click **Request quotation** on the verified exact match. The RFQ form is pre-filled.
4. Send the RFQ, then open **RFQs** and click **Simulate supplier reply**.

## Notes

- Distances are fixed demo values and do not come from real geolocation.
- The "Simulate supplier reply" step is a demo action. It does not contact any supplier.

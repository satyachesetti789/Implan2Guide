# Implan2guide — Dental Implant Planning Website

A responsive, single-page website with India and International views, region-aware copy, implant-planning workflow, services, profile, and a client-side case enquiry that prepares an email draft.

## Preview locally

Open `index.html` in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

## Publish with GitHub Pages

1. Create a new GitHub repository (public is simplest for GitHub Pages).
2. Upload `index.html`, this `README.md`, `.nojekyll`, and `.github/workflows/pages.yml` to the repository's `main` branch.
3. In the repository, open **Settings → Pages**. Set the source to **GitHub Actions**.
4. The workflow deploys the site. Once it completes, the Pages URL appears under **Settings → Pages**.

The workflow runs on pushes to `main` and can also be started manually from **Actions**.

## Before going live

- Confirm all clinical copy, credentials, contact details, and service claims.
- The location selector uses an external IP lookup (ipapi.co) and falls back to the browser time zone. A visitor can select India or International manually; their choice is saved in browser local storage.
- The case enquiry form opens the visitor's email app; there is no server-side storage or secure file upload. Do not use it for patient-identifiable information. Add a compliant secure intake workflow before accepting patient records.
- Add your own domain and privacy notice if needed.

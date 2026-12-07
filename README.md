# Implan2guide — Dental Implant Planning Website

A responsive, single-page website with India and International views, region-aware copy, implant-planning workflow, services, profile, and a client-side case enquiry that prepares an email draft.

## Preview locally

Open `index.html` in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

## Publish with GitHub Pages

1. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**.
2. Push the site and `.github/workflows/pages.yml` to `main`, or run **Actions → Deploy static website to GitHub Pages → Run workflow**.
3. After a successful deployment, the Pages URL appears under **Settings → Pages**.

The workflow runs on pushes to `main` and can also be started manually. GitHub Pages availability for private repositories depends on the account plan; make the repository public or enable a plan that supports private Pages if required.

## Before going live

- Confirm all clinical copy, credentials, contact details, and service claims.
- The location selector uses an external IP lookup (ipapi.co) and falls back to the browser time zone. A visitor can select India or International manually; their choice is saved in browser local storage.
- The case enquiry form opens the visitor's email app; there is no server-side storage or secure file upload. Do not use it for patient-identifiable information. Add a compliant secure intake workflow before accepting patient records.
- Add your own domain and privacy notice if needed.

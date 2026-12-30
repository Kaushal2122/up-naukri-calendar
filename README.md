# UP Naukri Calendar — starter app

## Included
- Responsive installable-PWA starter
- Year/month calendar navigation
- Group, department, status and text filters
- Expandable recruitment cards with one-column action buttons
- Offline shell caching

## Important: demo data only
The records in `index.html` are illustrative placeholders. They are NOT real vacancies, official dates, or working application links. The buttons intentionally explain that official data is not connected yet.

## To publish on GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html`, `manifest.json`, and `sw.js` to the repository root.
3. In Settings → Pages, deploy from the `main` branch and `/ (root)`.
4. Open the published HTTPS URL in Chrome and use Install app / Add to Home screen.

## What is still required for a real public portal
- A backend or scheduled serverless job to monitor official recruitment sources.
- A curated source registry for UPPSC, UPSSSC, UP Police and each department.
- PDF/link/date extraction plus human verification before publication.
- Database and admin dashboard for approving/editing records.
- Login provider and notification subscription service for alerts.
- Consent-compliant ad integration.
- Privacy policy, terms, contact and correction/reporting process.

A static GitHub Pages site cannot securely run scheduled scraping, manage user accounts, send reliable push notifications, or safely store ad credentials. Do not publish unverified scraped data as official.

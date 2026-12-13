# CS25C12 – Algorithms

Independent course website for **CS25C12 – Algorithms**.

## Website
https://reikhac.github.io/CS25C12-Algorithms/

## Design system
The site uses a shared visual language aligned with the CP25C08-ASTQA course portal: a navy-and-green academic palette, Literata headings, Atkinson Hyperlegible body text, consistent 1120 px content width, responsive section navigation, and a full-width navy footer. The visual overrides are maintained in `site-theme.css`; the original interaction logic remains in `app.js`.

## Features
- Course overview, objectives and course outcomes
- Six-unit syllabus and learning modules
- Unit-wise quiz bank
- Assessment scheme and learning resources
- Weekly learning schedule
- Interactive Learn by Doing algorithm lab
- Daily exit-ticket learning dashboard
- Faculty assignment management and student workspace
- Responsive layout and accessible navigation

## Deployment
This repository is designed for GitHub Pages.

1. Open Settings → Pages.
2. Under Build and deployment, select Deploy from a branch.
3. Select branch main and folder /(root).
4. Save and wait for GitHub Pages to publish the site.

The site uses relative asset paths, so it works from the repository subpath.

## Backend configuration
The Class Agent and exit-ticket features may require their existing Google Apps Script web-app endpoint and Google Sheets configuration. Configure the endpoint in the website interface; do not commit API keys, faculty PINs, student data, or other secrets to this repository.

## Source and maintenance
The course content is based on the existing CS25C12 Algorithms course portal. This repository is maintained separately so that updates here do not overwrite the original reikhac.github.io site.
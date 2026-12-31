# Chakesar Education Academy Website

Public source repository for the official website of Chakesar Education Academy High School Danakool, Danakool, Chakesar, Shangla, Pakistan.

## Project
- Frontend: HTML, CSS and JavaScript
- Language support: English and Urdu (where translated)
- Responsive layout for mobile, tablet and desktop
- Accessibility: semantic sections, descriptive image text, keyboard focus styles and responsive navigation
- Pages include Home, About, Academics, Admissions, News & Updates, Gallery, Contact, FAQs, Results, Student Portal and Virtual Classroom.

## Deployment with GitHub Pages
1. Open repository **Settings → Pages**.
2. Under Build and deployment, choose **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`, then Save.
4. Wait for the deployment URL shown in Settings → Pages.

## Deployment with Cloudflare Pages
1. In Cloudflare, open Workers & Pages → Create application → Pages → Import an existing Git repository.
2. Select `malakaimal/cea` and production branch `main`.
3. This is a static HTML project: leave the build command blank (or use `exit 0`) and set the output directory to `/`.
4. Deploy. Cloudflare will redeploy when commits reach the production branch.

## Important implementation status
This repository currently contains a public-facing static website. Admission, results, login, accounts, live updates/CMS, and virtual-classroom scheduling are not production-connected unless a secure backend is explicitly configured and tested. Do not enter real student personal information into demo forms. Do not publish private student records, credentials, API keys or meeting links in this public repository.

## Next production steps
- Connect a secure backend and database with role-based staff permissions.
- Add authenticated CMS publishing for news, notices and gallery content.
- Connect admission and contact forms to a protected endpoint with spam controls.
- Integrate school-approved meeting provider with access controls and teacher-managed schedules.
- Confirm school contact details, academic offerings, official logo and approved photos before launch.

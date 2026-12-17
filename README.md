# Neelaxmi — Frontend Source Code

> The frontend codebase for **Neelaxmi The Helper**, an educational platform built to support NEET UG, JEE Main and CBSE students with free study resources and learning tools.

<p align="center">
  <a href="https://neelaxmi.vercel.app/">Visit Neelaxmi</a> ·
  <a href="https://m.youtube.com/@NEELAXMI-STUDIO">YouTube</a> ·
  <a href="https://telegram.me/neelaxmi_official">Telegram</a>
</p>

---

## About the project

**Neelaxmi The Helper** is a student-focused learning platform that brings study material and digital learning tools together in one place. The platform is designed to make useful preparation resources easier to access, especially for students preparing for **NEET UG, JEE Main and CBSE examinations**.

This repository, **Neelaxmi_source_code**, is a frontend-focused source copy. It contains the website's client-side pages, styles, scripts, assets and resource sections so the interface can be explored, maintained and developed independently.

It is not the private backend or MCP server repository. Some frontend features may communicate with configured third-party services (for example, Firebase); those services and their access rules are managed separately.

## What you'll find

- **Study resources** — notes, guides, mind maps and learning material.
- **Practice tools** — quizzes, flashcards and question-based practice experiences.
- **NCERT PYQ resources** — previous-year-question learning pages and related frontend tools.
- **Student support pages** — contact, community, feedback and information pages.
- **Progressive Web App support** — web app manifest, offline page and service-worker-related assets.
- **Responsive interface** — HTML, CSS and JavaScript designed for desktop and mobile browsers.

The exact resources available on the live website may change over time.

## Repository structure

The repository is organised by feature and asset type. Main folders and files include:

| Path | Purpose |
| --- | --- |
| `index.html` | Main website homepage |
| `Css/` | Stylesheets |
| `pictures/` | Images and visual assets |
| `Guides/` | Guide and learning-resource pages |
| `blogs/` | Blog-related pages |
| `notes/` | Notes and study material |
| `flashcards/` | Flashcard experience |
| `mindmap/` | Mind-map resources |
| `ncertpyq/` | NCERT-linked PYQ resources |
| `cbse/` | CBSE-related resources |
| `focustube/` | FocusTube frontend section |
| `community.html`, `contact.html` | Community and contact pages |
| `manifest.json`, `offline.html` | PWA and offline-support files |

There are additional HTML, JavaScript, JSON, text and static asset files throughout the repository.

## Tech stack

- **HTML5** for page structure
- **CSS3** for styling and responsive layouts
- **Vanilla JavaScript** for frontend interactions
- **Firebase client SDK** for frontend features that use Firebase services
- **Web platform APIs** for browser and PWA capabilities

No framework-specific build step is required for the basic static pages.

## Run locally

You can open `index.html` directly for a quick look at pages that do not depend on browser-server features. For a more reliable local preview, run a static HTTP server from the repository root.

For example, with Python installed:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Some features may require their configured external services, valid authorised domains, or the original hosting environment. A local preview does not automatically configure those services.

## Configuration and security

This repository is intended to contain frontend source code, not private server credentials.

- Never commit service-account JSON files, private keys, admin tokens, passwords or other server-side secrets.
- Browser-side Firebase configuration is not a substitute for security. Protect data with correctly configured Firebase Security Rules and restrict API keys where applicable.
- Keep privileged operations on a trusted backend; do not place admin credentials or privileged API secrets in browser JavaScript.
- Review third-party SDKs, analytics, notification and advertising configuration before deploying a fork.
- Do not assume that copying the frontend also copies or provisions the original Firebase project, databases, hosting settings or external services.

## Deployment

The project is made up primarily of static web files and can be served by a static hosting provider. Configure the hosting provider's publish/root directory to the repository root unless your deployment setup requires otherwise.

Before deploying a fork, check its canonical URLs, external service configuration, redirects, asset paths and any domain allowlists.

## Contributing

Suggestions and improvements to the frontend are welcome. Before opening a pull request:

1. Keep existing page paths, asset references and working navigation intact unless a change requires otherwise.
2. Test the affected page on both mobile and desktop sizes.
3. Check browser-console errors and verify links and forms that you changed.
4. Do not include private credentials, user data or production secrets in commits.

## Project links

- Website: https://neelaxmi.vercel.app/
- YouTube: https://m.youtube.com/@NEELAXMI-STUDIO
- Telegram: https://telegram.me/neelaxmi_official

## Disclaimer

Neelaxmi is an independent educational resource platform. Exam names and related marks belong to their respective owners. Content and features may be updated, moved or discontinued. Always verify important academic information with official examination and education-board sources.

---

Made with care for students preparing for NEET UG, JEE Main and CBSE examinations.

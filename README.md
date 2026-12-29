# Lersha website

Static site: `index.html` (home), `solutions.html` (services), `careers.html` and `admin.html`. No build step.

## Host on GitHub Pages
1. Push these files to the root of a repository.
2. Settings > Pages > Deploy from a branch > `main` / root > Save.

## Job openings
`careers.html` lists the openings in `data/openings.json` and `job.html?id=...` shows one of them. `admin.html` adds, edits, closes and deletes them.

To give someone access, they need write access to this repository and their own fine-grained GitHub token:
GitHub > Settings > Developer settings > Fine-grained tokens > Generate new token. Resource owner: Green-Agro.
Repository access: only `lersha-website`. Permissions: Contents, Read and write. Set an expiry date.
Paste the token on `admin.html`. Never put a token in these files. Everything in this repository is public, closed openings included.

## Before launch
- Replace the placeholder stories and photos on the homepage.
- Connect the contact form, then remove its "Preview only" note.
- Remove `<meta name="robots" content="noindex">` from `index.html`, `solutions.html`, `careers.html` and `job.html`. Keep it on `admin.html`.

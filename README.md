# Abdelhalim Mohamed — portfolio

Personal portfolio site for Dr. Abdelhalim Mohamed Abdelhalim, HR Generalist in Cairo, Egypt.
Live: https://maimahmoud-dev.github.io/abdelhalim-portfolio/

## What's here

- `index.html` — the page shell: meta tags, fonts, and the entry point for the built bundle.
- `assets/app.v3.js` — the compiled site (React, built with Vite).
- `assets/styles.v3.css` — the compiled stylesheet.

The page is a single scrolling site: hero with the current role card, key numbers, experience,
competencies, systems and skills, education and certifications, and contact. Contact is the
email address and LinkedIn profile only; no phone numbers are published.

Current role: HR Generalist at El Shawwa Trading Group (based in El Mansoura, Egypt). He is
based in Cairo.

## Build

Source is built with Vite (`base: /abdelhalim-portfolio/`). Asset filenames carry a version
suffix (`app.v3.js`, `styles.v3.css`) so a new deploy is never served from a browser cache;
bump the suffix in `vite.config.js` and update `index.html` when publishing a new build.

## Contact

- abdelhalim.muhamed.abdelhalim@gmail.com
- https://www.linkedin.com/in/dr-abdelhalim-mohamed

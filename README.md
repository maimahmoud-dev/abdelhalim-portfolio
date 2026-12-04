# Dr. Abdelhalim Mohamed — portfolio

Live: **https://maimahmoud-dev.github.io/abdelhalim-portfolio/**

A one-page portfolio for Dr. Abdelhalim Mohamed, DBA, MBA — Human Resources Generalist
(recruitment, payroll, personnel), based in Markaz Tanta, Al Gharbiyah, Egypt.

## Content

Everything on the page comes from his public LinkedIn profile: headline, degrees, employer,
university and location. No numbers, clients or skills were invented, and no contact details
are published.

## The build

A React single-page site built with Vite, styled from scratch (no UI kit), with scroll and
hover animation: an intro curtain, masked type reveals, a self-drawing organisation chart,
a rotating availability badge, a marquee band, a custom cursor and a scroll progress rule.
The ivory / ink / gold palette is taken from his own "Dr Halim" brand mark.

## Files

- `index.html` — the page
- `assets/index-*.css` — styles
- `2-index-*.js` — the compiled React bundle (the `2-` prefix came from GitHub's upload form)

## Running it locally

The page is static. Serve the folder and open it:

    python3 -m http.server

It must be served from a path matching `/abdelhalim-portfolio/` (the build's base path), or
rebuilt with a different `base` in `vite.config.js`.

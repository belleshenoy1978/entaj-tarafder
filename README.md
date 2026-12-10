# Entaj Tarafder: personal academic website

A single-page static site built from Dr Entaj Tarafder's curriculum vitae (dated 08 October 2026).

## Files

- index.html: all page content
- styles.css: layout, colours, responsive rules and print stylesheet
- main.js: small enhancements (email assembly, mobile menu, active nav link)
- .nojekyll: tells GitHub Pages to serve the files as they are

No build step, no frameworks. The only external request is Google Fonts (Source Serif 4 and Inter); the page falls back to Georgia and system sans-serif fonts if they do not load.

## Preview locally

Open index.html in any browser.

## Publish on GitHub Pages

1. Create a repository and upload these four files to the root of the main branch.
2. In the repository, go to Settings, then Pages, and set Source to "Deploy from a branch", branch "main", folder "/ (root)".
3. The site appears at https://USERNAME.github.io/REPOSITORY/ after a minute or two.

## Editing

- Publications: edit the ol.pubs list in index.html. Numbering is automatic. If a DOI is to be added, wrap it as a link, e.g. a href="https://doi.org/..." inside the list item.
- Headline figures (publications, citations, h-index): the stats section near the top of index.html. Update the "as stated in the CV dated ..." note when you change them.
- Email: the addresses are stored as data-u (name) and data-d (domain) attributes and joined by main.js, which keeps them out of plain-text scrapes.

## Printing

The page has a print stylesheet, so printing from the browser (or saving as PDF) gives a clean CV layout without the navigation, buttons or background art.

## Deliberately not included

Phone and messaging numbers, referee names and contact details, the photograph, and the job application line from the CV header are not on the site.

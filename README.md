# bbalog87.github.io

Personal website of Julien Alban Nguinkal, published with GitHub Pages at <https://bbalog87.github.io>.

One self-contained page (`index.html`) with no build step:

- `assets/` holds the photo, favicon and fonts (Bricolage Grotesque and Source Serif 4, SIL Open Font Licence, served from this site so no visitor data goes to a font service).
- Publications are a JSON list inside `index.html` (`const PUBS`). To add a paper, add one entry with year, journal, DOI, authors, title and topic (`outbreak`, `amr`, `onehealth` or `genomes`).
- The software section reads stars and update dates live from the public GitHub API; if the API is unavailable the descriptions still show.

To preview locally: `python3 -m http.server` in this folder, then open <http://localhost:8000>.

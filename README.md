# bbalog87.github.io

Personal website of Julien Alban Nguinkal, published with GitHub Pages at <https://bbalog87.github.io>.

One self-contained page (`index.html`) with no build step:

- `assets/` holds the photo, favicon and fonts (Bricolage Grotesque and Source Serif 4, SIL Open Font Licence, served from this site so no visitor data goes to a font service).
- Publications are a JSON list inside `index.html` (`const PUBS`). To add a paper, add one entry with year, journal, DOI, authors, title and topic (`outbreak`, `amr`, `onehealth` or `genomes`).
- The software section reads stars and update dates live from the public GitHub API; if the API is unavailable the descriptions still show.

To preview locally: `python3 -m http.server` in this folder, then open <http://localhost:8000>.

## Editing the site

Everything visible is in `index.html`. Each part of the page is a `<section>` with an id: `work`, `experience`, `software`, `publications`, `teaching`, `skills`, `community`, `contact` (search the file for `id="experience"` and so on).

**On the GitHub website (phone or computer):** open `index.html` in this repository, tap the pencil icon (Edit), change the text, then **Commit changes**. On a computer, pressing `.` on the repository page opens a full editor in the browser (github.dev). The live site updates about a minute after the commit.

**Common edits**

| To change | Look for |
|---|---|
| Current job | `<article class="current">` in the experience section |
| Earlier jobs | one `<li>` per job in `<ol class="timeline">`; the place goes in `<div class="org">`, written as `Organisation, City, Country` |
| A publication | one entry in `const PUBS = [...]` near the end of the file |
| A course | one `<tr>` row in the teaching table: year, course, `City, Country`, length |
| Links (LinkedIn, ORCID) | the contact section and the `sameAs` list at the top of the file |

Change only the text between the tags (between `>` and `<`); keep the tags themselves. If something looks wrong after a commit, open the file's History and press **Revert**, or edit again.

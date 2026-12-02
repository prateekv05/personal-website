# AI PM portfolio

Static HTML and CSS. No build step.

## Preview
    python3 -m http.server 4173
Then open http://localhost:4173

## Add a project
1. Copy `projects/_template.html` to `projects/<name>.html` and fill it in.
2. In `styles.css`, add a palette class next to the others (`.t-<name>`), and use it on the page's `.banner`.
3. In `index.html`, copy one `<article class="tile ...">` block under "ADD A PROJECT", update the class, text, stats, link and number.
4. Update the "product case studies" count in the hero.
5. Point the previous case study's "Next" link at the new page.

Label anything unmeasured, unlaunched or synthetic as such.

## Deploy (Vercel)
Import the repo and set the root directory to `ai-pm-portfolio`. Framework preset: Other.

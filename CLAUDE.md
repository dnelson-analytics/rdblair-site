# R. D. Blair author site

A single-page static site for the author R. D. Blair, whose debut series is *Hunter 17* (dark sci-fi
fantasy and light novels). The person working here is likely a writer, not a developer: explain
things in plain language and run the commands for them.

## Publishing

- GitHub Pages serves the root of `main` at https://dnelson-analytics.github.io/rdblair-site/.
  **A push to `main` changes the live site.** Push only when the user asks to publish.
- Before publishing, let the user see the page in their browser and check it at desktop and phone width.
- The repository is public, history included. Don't commit drafts, contact details or other personal
  information unless the user has said to make them public.
- The author's name on the site is "R. D. Blair". Check that `git config user.name` and `user.email`
  are what the user wants shown publicly before the first commit.

## How the page is built

Everything is in `index.html`: HTML, CSS and JavaScript. There is no build step, no dependency and no
test suite. Open the file in a browser to preview it.

- **Fonts:** Gloock (headings) and Newsreader (body) are embedded as long base64 lines in the
  `@font-face` rules near the top. Search for the text you need rather than printing the whole file,
  and leave those lines intact.
- **Header art:** the drowned city is drawn on a `<canvas>` by `scene()` in the script at the bottom.
  It is not an image file. It uses a fixed random seed, so adding or removing an `R()` call moves
  everything drawn after it. It redraws when the window is resized.
- **Sections:** the header, then `#about`, `#series` and `#coming`. The top menu links to these ids, so
  update the menu when a section is added, renamed or removed.
- **Phone layout:** the `@media(max-width:760px)` block in the CSS, and the `P` flag in `scene()`.
- **Colors:** deep teal `#0b2f2f` and `#082424`, pale green text `#e6f1df` and `#c3dacd`, and lantern
  yellow `#ffd34d` as the accent.
- **Search engines:** `<meta name="robots" content="noindex">` keeps the page out of search results.
  Remove it only when the user asks for the site to be findable.

## Making changes

- Keep the drowned-city look and the single self-contained file unless the user asks for something else.
- Don't invent plot details, characters, quotes, reviews or release dates. Ask the user for them.

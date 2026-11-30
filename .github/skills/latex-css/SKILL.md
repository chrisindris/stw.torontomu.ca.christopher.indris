---
name: latex-css
description: Use the installed latex.css npm package when creating or updating this site's HTML and styles.
---

# Use LaTeX.css in this project

Use the `latex.css` npm dependency already declared in `package.json` (currently `^1.14.0`). Do not switch to the CDN or add a second copy of the library. Only install it if the dependency is missing.

## Load the stylesheet

This site is plain HTML with a build script that copies files into `dist/`; it does not currently bundle CSS. When a page needs LaTeX.css:

1. Make the package stylesheet available in the built site, and link to it from the page's `<head>` using a relative URL. Do not link directly to `node_modules`, since that directory is not deployed.
2. Keep the stylesheet's `fonts/` directory alongside it at the relative location expected by the CSS. The package's font URLs are relative to the stylesheet.
3. Update the build script to copy the stylesheet and required font assets into `dist/` if they are not already included. Keep paths relative so the site works both at its domain root and under `/stw/`.
4. If the project later adopts a CSS-aware bundler, use its normal CSS import and asset handling instead of manually copying files.

Use the package's `style.min.css` for the published page. Optional language stylesheets are under `lang/`; only include one when the document needs localized theorem, definition, lemma, or proof labels, and set the page's `lang` attribute accordingly.

## Use the design

LaTeX.css is mostly classless: use semantic HTML elements and let the stylesheet provide their baseline appearance. Prefer its documented classes only when the content calls for them:

- `.author` and `.abstract` for document metadata and an abstract.
- `.theorem`, `.definition`, `.lemma`, and `.proof` for corresponding academic content.
- `.indent-pars` on an `<article>` for paragraph indentation; `.no-indent` to opt an individual paragraph out.
- `.text-justify` on `<body>` for justified text.
- `.latex-dark` or `.latex-dark-auto` on `<body>` only when a forced or system-preference dark theme is wanted.
- `.libertinus` on `<body>` only when choosing the optional Libertinus typeface.

Keep headings hierarchical, use real lists and tables for their intended content, and do not add classes just to recreate styling the library already supplies. Avoid custom CSS that overrides the library globally; add narrowly scoped page-specific styles only where the design requires them.

Math rendering and syntax highlighting are not included by the stylesheet. Add MathJax or Prism only when the page actually needs those features.

## References

- [LaTeX.css documentation and examples](https://latex.vercel.app/)
- [LaTeX.css source repository](https://github.com/vincentdoerig/latex-css)

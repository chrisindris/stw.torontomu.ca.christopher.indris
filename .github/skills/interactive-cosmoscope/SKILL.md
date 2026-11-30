---
name: interactive-cosmoscope
description: Add an interactive, navigable node-link graph (cosmoscope) to a webpage, using this repository's supplied examples as UX references.
---

# Add an interactive cosmoscope

Use this skill when asked to add an interactive graph or cosmoscope to a page. A cosmoscope represents items as nodes and their relationships as links, and lets visitors explore that network.

## Start with the page and data

1. Inspect the target page, its existing styles, build/deploy setup, and any graph or content data before choosing an implementation.
2. Identify the entities and meaningful relationships to visualize. Normalize them as nodes with stable unique IDs and human-readable labels, and links that refer to node IDs. Include optional metadata (such as descriptions, categories, or page URLs) only when it supports exploration.
3. Keep the graph data relevant to the site. Do not reuse the sample course graph's records, names, or machine-specific paths.

## Use the supplied examples

- [`sources/cosmoscope.html`](../shaharry-cosmoscope/sources/cosmoscope.html) is a Cosma-exported, self-contained graph. Use it to understand the full-page graph layout and possible exploration features; it includes a large bundled application and sample data, so do not copy the whole file or its bundled/minified implementation into the site.
- [`sources/Teaching – Harry Sha.html`](../shaharry-cosmoscope/sources/Teaching%20%E2%80%93%20Harry%20Sha.html) shows a page embedding a cosmoscope in an iframe. Treat this as a layout example, not a source of page content or site assets.
- The original example is [Harry Sha's cosmoscope](https://www.cs.toronto.edu/~shaharry/resources/cosmoscope.html).

Implement the graph using the site's existing stack and conventions. Reuse an existing graph library if the project already has one; otherwise choose a small, maintained option only when it materially helps. For a small graph, a focused native SVG implementation may be simpler. Avoid adding a framework or copying a generated export just to reproduce the example.

## Interaction and presentation

- Make the graph responsive and usable at the target page's actual size; avoid fixed desktop-only dimensions.
- Provide clear ways to explore: at minimum, select a node to identify it and reveal useful context. Add neighbor highlighting, pan/zoom, search, filters, or reset controls when appropriate to the dataset and request.
- Keep labels legible without overwhelming dense graphs. Use visual distinctions consistently, and explain categories or colors in the UI when they convey meaning.
- Support keyboard navigation and meaningful accessible names for graph controls and node details. Do not make color the only way to distinguish nodes or links.
- Respect the page's visual style and avoid blocking surrounding content. If using an iframe, give it a descriptive title, responsive sizing, and a useful fallback link.

## Assets and deployment

- Use local, relative asset URLs so the page works when hosted from a subpath as well as a domain root. Do not include machine-specific paths from the sample export.
- Keep dependencies and assets within the project's normal dependency and build workflow; do not rely on an unapproved CDN or a development-only server.
- In this repository, `npm run build` copies only `index.html` to `dist/`. If the graph needs separate files, update the build to copy those specific files and verify the resulting relative URLs. Do not modify unrelated dependency changes.

## Verify

Run the smallest relevant build or checks. Confirm the graph renders from the built output, node selection and any requested controls work, layout remains usable at narrow widths, and the page has no missing assets or browser-console errors.

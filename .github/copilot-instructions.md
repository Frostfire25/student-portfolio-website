# Copilot instructions

## Project context

- This is the Episode 02 portfolio demo for the Student AI Learning Series.
- The site is a framework-free single page. `index.html` contains all portfolio content, `styles.css` owns presentation and responsive behavior, and `script.js` provides progressive enhancement.
- `Jamie Rivera - Resume.pdf` is a checked-in site asset. Keep its URL-encoded references in `index.html` synchronized if the file is renamed.

## Development commands

- There are no dependencies, build step, automated tests, or lint configuration.
- Preview from the repository root with `python -m http.server 8000`, then open `http://localhost:8000/`.
- Validate changes in both themes and above and below the `900px` mobile-navigation breakpoint. Also check keyboard focus, anchor navigation, theme persistence, and both resume links.

## Architecture

- `index.html` is the content and document-structure source of truth. Header navigation links target section IDs in the same file.
- `styles.css` defines shared design tokens in `:root`; dark-mode overrides live in `:root[data-theme="dark"]`. Layout is composed from reusable classes such as `.container`, `.section`, `.cards`, `.grid`, `.card`, and `.panel`.
- `script.js` is loaded as a plain script at the end of the document. It coordinates the mobile navigation, theme persistence, dynamic footer year, and reveal-on-scroll behavior.
- Theme state is represented by the root `data-theme` attribute and persisted under the `portfolio-theme` local-storage key. The theme button's text, `data-mode`, `aria-pressed`, and `aria-label` are synchronized together.
- Elements with `.reveal` begin hidden in CSS and receive `.show` through `IntersectionObserver`; the fallback must reveal everything when that API is unavailable.

## Repository conventions

- Preserve semantic HTML and existing accessibility contracts: the skip link, landmark elements, heading order, descriptive iframe title, `aria-controls`/`aria-expanded` navigation state, and visible keyboard focus styles.
- When adding or renaming a section, update its `id` and the corresponding header link together.
- Add reusable colors, spacing, borders, and shadows through the existing CSS custom properties. Provide both light and dark values when a token is theme-dependent.
- Keep behavior progressively enhanced. Guard optional DOM elements before attaching behavior and retain feature-detection fallbacks.
- External links that open a new tab use `target="_blank"` with `rel="noopener noreferrer"`.
- Keep portfolio content and calls to action in `index.html`; do not generate content from JavaScript.

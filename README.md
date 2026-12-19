Personal Profile Card:
A simple, responsive personal profile card built as part of the AveFold Software Engineer practical assignment using OpenAI Codex.
Everything lives in a single `index.html` file with inline CSS and JavaScript—no frameworks, external libraries, or network requests.

Features:
- Responsive layout: Mobile-first centered card (`max-width: 420px`) that scales cleanly across desktop and mobile screens.
- Light & dark mode: Respects your system theme on first visit, saves your toggle choice in `localStorage`, and transitions smoothly using CSS variables.
- One-click email copy: Dedicated "Contact now" section displaying the email address alongside a Copy button using the Clipboard API (with a fallback for opening locally via `file://`) and a quick "Copied!" toast notification.
- Accessibility basics: Clear focus states, readable contrast in both themes, and `aria-label` attributes on interactive buttons.

How to Run:
1. Clone or download this repository.
2. Open `index.html` directly in any web browser.

That's it—no build step or local server required.

Tech Used:
- HTML5
- CSS3 (custom properties, Flexbox)
- Vanilla JavaScript

Author:
Krish Balani

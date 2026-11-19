# UI Showcase

A clean, modern landing page that shows off front-end fundamentals: layout structure, spacing systems, reusable card components, and subtle motion. Built with plain HTML, CSS, and JavaScript, with no frameworks.

**Live demo:** [fixedbits.github.io/ui-showcase](https://fixedbits.github.io/ui-showcase/)

![UI Showcase Hero](screenshots/showcase-hero.png)

![UI Showcase Content](screenshots/showcase-content.png)

## Features

- Responsive hero section with a smooth-scroll button
- Reusable card components with hover effects
- Scroll-triggered fade and slide animations
- Animated progress bar on the analytics card
- Modal popup that closes with the Close button, a click outside, or Escape
- Layout adjusts to a single column on small screens

## Tech Stack

- HTML
- CSS (custom properties, Grid, Flexbox, media queries)
- JavaScript (DOM events, IntersectionObserver)
- GitHub Pages

## How to Use

1. Click Explore Components to scroll to the card grid.
2. Hover over a card to see its lift effect.
3. Click View Details on the Info Card to open the modal.
4. Close the modal with the Close button, by clicking outside it, or by pressing Escape.

## Run Locally

```bash
git clone https://github.com/fixedbits/ui-showcase.git
cd ui-showcase
```

Open `index.html` in your browser, or use the Live Server extension in VS Code.

## Notes

- All colors, spacing, border radius, and shadows are defined as CSS variables at the top of `styles/main.css`, so the look is easy to adjust.
- Scroll animations use a shared `animate-init` and `animate-active` class pair.
- Deployed with GitHub Pages straight from the `main` branch, with no build step.

## Author

Built by [fixedbits](https://github.com/fixedbits).

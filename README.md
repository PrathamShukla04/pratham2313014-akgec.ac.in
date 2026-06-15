# JTGeats – Frontend Assignment

A pixel-perfect static website for a home-cooked food delivery service, built with vanilla HTML5, CSS3, and JavaScript.

## Tech Stack

- HTML5 (semantic tags)
- CSS3 (custom properties, flexbox, grid)
- Vanilla JavaScript (ES6+)
- Google Fonts – Open Sans, Squada One

## Project Structure

```
├── index.html
├── README.md
│
├── components/
│   ├── header.html
│   ├── hero.html
│   ├── home-kitchen.html
│   ├── popular-items.html
│   ├── video-section.html
│   ├── contact.html
│   ├── footer.html
│   └── modal.html
│
├── css/
│   ├── global.css          # CSS variables, reset, typography
│   ├── header.css
│   ├── hero.css
│   ├── home-kitchen.css
│   ├── popular-items.css
│   ├── video.css
│   ├── contact.css
│   ├── footer.css
│   └── modal.css
│
├── js/
│   ├── script.js           # Component loader, contact form
│   ├── carousel.js         # Carousel + quantity counter
│   ├── modal.js            # Modal open/close
│   └── video.js            # Video play/pause toggle
│
└── assets/
    ├── icons/              # PNG icons (cart, search, arrows, etc.)
    ├── images/             # Food and illustration images
    └── videos/             # cooking.mp4
```

## Sections

- **Header** – Sticky nav with logo, links, search and cart icons
- **Hero** – Full-width banner with search bar
- **Home Kitchen** – 4-column dish card grid with discount badges
- **Popular Items** – Auto-sliding carousel with quantity counter and dots
- **Video Section** – Embedded video with custom play button
- **Contact** – Form with name, email, message fields
- **Footer** – Nav links, social icons, copyright
- **Modal** – Request a Dish overlay form

## Features

- Component-based architecture via `fetch()` – each section is a separate HTML file injected at runtime
- Working carousel with prev/next buttons, dot indicators, auto-slide (5s), keyboard arrow support, and drag/swipe
- Quantity counter on carousel cards – add button toggles to −qty+ control
- Arrow hover swap (light ↔ dark icon) on carousel buttons
- Modal with keyboard (`Escape`) and overlay-click dismiss, focus trap on open
- Video play/pause with custom button, hides on play
- Cross-browser compatible – Chrome, Firefox, Safari
- Pixel-perfect at 1440px viewport (matched using PerfectPixel at `scale(0, 0, 1.0)`)
- Responsive layout down to 480px

## Pixel-Perfect Workflow

Pixel-perfect matching was done using the [PerfectPixel](https://www.welldonecode.com/perfectpixel/) browser extension with the overlay configured at `scale(0, 0, 1.0)` — meaning no X/Y offset and 1:1 scale — to align the design overlay directly on top of the 1440px viewport.

## Getting Started

No build step required. Open `index.html` directly in any modern browser.

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/JTGeats.git

# Open in browser
cd JTGeats && open index.html
```

## Live Demo & Repository

| | Link |
|---|---|
| **Live Site** | [https://pratham2313014-akgec-ac-in.vercel.app/](https://https://pratham2313014-akgec-ac-in.vercel.app/) |
| **GitHub Repo** | [github.com/PrathamShukla04/pratham2313014-akgec.ac.in](https://github.com/PrathamShukla04/pratham2313014-akgec.ac.in) |

> Replace the placeholder links above with your actual deployed URL and GitHub repo URL.

## Browser Support

Chrome, Firefox, Safari (latest versions)

## Author

pratham2313014@akgec.ac.in
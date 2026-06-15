# JTGeats

A pixel-perfect, component-based frontend for a home-cooked food delivery service, built with pure HTML5, CSS3, and Vanilla JavaScript as part of the Josh Technology Group (JTG) Frontend Assignment.

---

## Links

| | |
|---|---|
| Live Site | [pratham2313014-akgec-ac-in.vercel.app](https://pratham2313014-akgec-ac-in.vercel.app/) |
| GitHub | [github.com/PrathamShukla04/pratham2313014-akgec.ac.in](https://github.com/PrathamShukla04/pratham2313014-akgec.ac.in) |

---

## Features

**Component Architecture**
Each section is a separate HTML file dynamically injected via `fetch()`, keeping the codebase modular and maintainable.

**Interactive Carousel**
Previous/Next buttons, auto-slide every 5 seconds, dot indicators, keyboard arrow support, and drag/swipe on touch devices.

**Quantity Counter**
The Add button on carousel cards transforms into an inline `− qty +` counter with live updates.

**Modal**
Opens on CTA click, dismisses on overlay click or Escape key, with full focus trapping for accessibility.

**Video Section**
Custom play button overlaid on the thumbnail — auto-hides when video is playing.

**Responsive Design**
Optimized across 1440px, 1024px, 768px, and 480px breakpoints.

**Cross-Browser Support**
Tested on Chrome, Firefox, and Safari (latest versions).

---

## Sections

| Section | Description |
|---|---|
| Header | Sticky nav with logo, links, search and cart icons |
| Hero | Full-width banner with search bar |
| Home Kitchen | 4-column dish card grid with discount badges |
| Popular Items | Auto-sliding carousel with quantity counter |
| Video Section | Embedded video with custom play/pause button |
| Contact | Form with name, email, and message fields |
| Footer | Nav links, social icons, copyright |
| Modal | Request a Dish overlay form |

---

## Pixel-Perfect Implementation

UI matched against the Figma design using the [PerfectPixel](https://www.welldonecode.com/perfectpixel/) Chrome extension.

```
Scale:    1.0
X Offset: 0
Y Offset: 0
Viewport: 1440px
```

---

## Tech Stack

- HTML5 — semantic elements throughout
- CSS3 — custom properties, flexbox, grid
- Vanilla JavaScript — ES6+
- Google Fonts — Open Sans, Squada One

### Constraints

Built strictly within assignment requirements:

- No React, Angular, or Vue
- No Bootstrap, Tailwind, or any CSS framework
- No JavaScript libraries
- Pure HTML5, CSS3, and Vanilla JS only

---

## Project Structure

```
JTGeats/
│
├── index.html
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
│   ├── global.css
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
│   ├── script.js
│   ├── carousel.js
│   ├── modal.js
│   └── video.js
│
└── assets/
    ├── icons/
    ├── images/
    └── videos/
```

---

## Running Locally

No build process required.

```bash
git clone https://github.com/PrathamShukla04/pratham2313014-akgec.ac.in.git
```

Open `index.html` in any modern browser, or use VS Code Live Server.

---

## Author

Pratham Shukla
pratham2313014@akgec.ac.in
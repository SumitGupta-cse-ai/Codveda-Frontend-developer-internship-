# Codveda Frontend Developer Internship

All 9 tasks across Level 1 (Basic), Level 2 (Intermediate), and Level 3 (Advanced),
built as a single fictional product — **Nimbus Notes** — so every task shares
one consistent brand, color palette, and typography instead of feeling like
disconnected exercises.

Every file is a **single, self-contained HTML file** (CSS + JS included) so it
can be opened directly in a browser with no build step, no npm install, and no
server required — just double-tap the file, or view it live via GitHub Pages
(see below).

## Live demo (recommended way to view these)

Once uploaded to GitHub, turn on **GitHub Pages** (Settings → Pages → Deploy
from branch → `main` → `/ (root)`) and every task becomes a clickable link, e.g.:

```
https://your-username.github.io/codveda-frontend-developer-internship/level1-basic/task1-responsive-landing-page.html
```

## Repository structure

```
codveda-frontend-developer-internship/
├── README.md
├── level1-basic/
│   ├── task1-responsive-landing-page.html   → Responsive landing page
│   ├── task2-interactive-form.html          → Validated sign-up form
│   └── task3-dom-manipulation-counter.html  → Counter app (vanilla JS DOM)
├── level2-intermediate/
│   ├── task1-spa-react.html                 → React SPA (Home/About/Contact)
│   ├── task2-rest-api-integration.html      → Live GitHub REST API search
│   └── task3-css-frameworks-bootstrap.html  → Custom-themed Bootstrap 5 page
└── level3-advanced/
    ├── task1-component-library.html         → Documented Nimbus UI components
    ├── task2-performance-optimization.html  → Lazy loading + perf techniques
    └── task3-advanced-animations.html       → GSAP scroll + hover animations
```

## Task-by-task notes

### Level 1 — Basic
| Task | What it does | Tech |
|---|---|---|
| 1. Responsive landing page | Nav, hero, features, footer. Mobile-first with Flexbox/Grid and media queries. | HTML, CSS, vanilla JS |
| 2. Interactive form | Real-time validation for name, email, phone, password with a live strength meter — no page reload. | Vanilla JS |
| 3. DOM manipulation counter | Increment/decrement/reset, count never goes below zero, all state rendered manually to the DOM. | Vanilla JS |

### Level 2 — Intermediate
| Task | What it does | Tech |
|---|---|---|
| 1. Single Page Application | Three "pages" (Home, About, Contact) switched via hash-based routing with no full reload, shared state via React Context. | React 18 (CDN + Babel standalone) |
| 2. REST API integration | Live search against the public GitHub Users API, debounced input, loading spinner, and error handling. | Fetch API |
| 3. CSS framework | A Bootstrap 5 page fully re-themed with custom colors, type, and components via CSS variable overrides. | Bootstrap 5 (CDN) |

### Level 3 — Advanced
| Task | What it does | Tech |
|---|---|---|
| 1. Component library | Documented Button, Card, Input, Badge, Toggle, and Modal components with ARIA attributes and Storybook-style usage notes. | Vanilla JS/CSS |
| 2. Performance optimization | Lazy-loaded image gallery (IntersectionObserver + native `loading="lazy"`), inlined critical CSS, preconnect hints, and a written report of caching/minification strategy. | Vanilla JS |
| 3. Advanced animations | Page-load timeline, scroll-triggered reveals, staggered entrances, cursor-tilt hover cards, and a pinned scroll-progress section. Respects `prefers-reduced-motion`. | GSAP + ScrollTrigger (CDN) |

## How to run locally
No install needed — just open any `.html` file in a browser. For the tasks
that call live APIs (Level 2, Task 2) or load CDN libraries (React, Bootstrap,
GSAP), an internet connection is required.

## Author
Submitted for the Codveda Frontend Developer Internship.

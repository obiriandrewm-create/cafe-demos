# Cafe UI Demos

A collection of 22 standalone cafe UI demo pages built with HTML, CSS, and JavaScript. Each page demonstrates a complete cafe website layout — from the home page hero and menu to hours, about, and contact information.

## What it is

A demo repository showcasing cafe-style web page designs. Each of the 22 pages is a self-contained HTML file that can be opened in a browser, featuring consistent visual design, typography, and layout patterns across all demos. The pages use CSS custom properties for theming and include interactive elements such as status indicators and WhatsApp contact buttons.

## Who it is for

Front-end developers and designers looking at cafe-inspired UI patterns, responsive layouts, and mobile-first design approaches. The demos illustrate how to build one-page cafe websites with accessible markup, keyboard-friendly interactions, and no build step required.

## How to run

No build step or installation required. Open any page in a browser:

```bash
# Open the overview page
open index.html

# Or open a specific cafe demo
open available-cafe/index.html
```

All pages are static HTML. For local development with live reload, a simple static server is available:

```bash
npx serve
```

The server will serve the repository at `http://localhost:3000` by default. Opening pages directly via `file://` may work but some interactive features (status tracking, dock animation) require a server environment.

## File tree

```
cafe-demos-deploy/
├── index.html                    # Overview page linking all 22 demos
├── assets/
│   ├── fonts.css                 # Font face definitions (EB Garamond, DM Mono, etc.)
│   ├── fonts/                    # WOFF2 font files
│   └── photos/                   # Hero images for each cafe demo
└── [22 cafe demo directories, each with]:
    ├── index.html                # Page markup
    └── (assets referenced via ../assets/...)
```

Key demo pages include: `available-cafe`, `brew-and-harmony-cafe`, `cafe-amka`, `eco-cafe`, `ignite-specialty-coffee`, `keyz-cafe`, `lava-latte`, `noma-cafe`, `pointzero-coffee`, `roots-cafe`, `sand-cafe`, `sigh-coffee`, `vert-specialty-coffee`, `wacup-coffee-hub`, and more.

## Known limitations

- **Demo data only**: Menu items, prices, and hours are placeholders. Not affiliated with any real business.
- **Static only**: No backend, no CMS, no dynamic content. Each page is hand-crafted HTML.
- **No interactivity beyond stated features**: Features like the open/closed badge, WhatsApp buttons, and map links work as demonstrated; no additional functionality is included.
- **Placeholder imagery**: Hero photos are generic stock images, not actual cafe photos.
- **Fixed theming**: Each cafe has its own color scheme (--ground, --accent, etc.) but switching themes across demos is not supported.
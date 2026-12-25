# Muhammed Aadil Afrid — Responsive Developer Portfolio

A clean, minimalist, single-page developer portfolio built with pure **HTML5** and **CSS3** (zero frameworks and zero JavaScript). Designed for **Muhammed Aadil Afrid**, a second-year B.Tech Computer Science & Business Systems student at Dhaanish Ahmed College of Engineering, Chennai.

## Project Overview

This portfolio presents Muhammed Aadil Afrid's academic background, areas of interest, technical and business tools, featured project concepts, and contact channels in a responsive, accessible layout optimized across mobile, tablet, laptop, and desktop viewports.

## Features

- **Pure HTML5 & CSS3**: No React, Next.js, Bootstrap, Tailwind CSS, or JavaScript dependencies.
- **Responsive Mobile Navigation**: Pure CSS checkbox-driven dropdown menu with animated hamburger-to-close icon transition and keyboard focus support.
- **Fluid Responsive Layout**: Built with CSS Grid, Flexbox, media queries, `clamp()` typography, `box-sizing: border-box`, and `max-width: 100%` safeguards.
- **Minimalist Light Aesthetic**: Crisp white and soft slate backgrounds paired with subtle blue and violet accents, soft elevation shadows, rounded cards, and accessible contrast.
- **Custom Local SVG Artwork**: Handcrafted vector favicon, hero developer illustration, and project illustrations stored locally in `assets/`.
- **Subtle Motion & Accessibility**: Gentle CSS entrance animations, smooth hover states, semantic landmarks, skip-to-content link, and `prefers-reduced-motion` support.
- **Honest Placeholder Links**: GitHub and LinkedIn links use semantic placeholder anchors (`role="link" aria-disabled="true"`) with inline HTML comments showing where to insert real URLs later.

## Technologies Used

- HTML5 (semantic markup)
- CSS3 (Grid, Flexbox, custom properties, `clamp()`, media queries, keyframe animations)
- Local SVG vector illustrations
- Google Fonts (`Plus Jakarta Sans` and `Inter`) with system font fallbacks

## Folder Structure

```text
Task-01-Responsive-Landing-Page/
├── assets/
│   ├── favicon.svg
│   ├── hero-profile.svg
│   ├── project-freshvision.svg
│   ├── project-nexora.svg
│   └── project-tn-auto-connect.svg
├── index.html
├── style.css
└── README.md
```

## Running Locally

### Option 1: Direct Browser Open
Open `index.html` directly in any modern web browser.

### Option 2: Local HTTP Server (Recommended)
Run a lightweight local server from the project folder:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

## Updating Placeholder Links

Search for `<!-- Replace with:` in `index.html` to add real repository and profile URLs for:

- FreshVision AI GitHub repository
- Nexora GitHub repository
- TN Auto Connect GitHub repository
- GitHub profile
- LinkedIn profile

## Responsive Testing

Target viewports verified during QA:

- **Mobile**: `375 × 812`
- **Mobile**: `425 × 812`
- **Tablet**: `768 × 1024`
- **Laptop**: `1366 × 768`
- **Desktop**: `1920 × 1080`

Checks covered across viewports:

- Zero horizontal scrolling (`scrollWidth <= clientWidth`)
- No text, button, card, or image overflow
- Working mobile navigation toggle and anchor scrolling
- All local SVG assets loaded with crisp aspect ratios
- Zero console errors in browser developer tools

> **Note on Pure CSS Mobile Menu**: Because no JavaScript is used, tapping an anchor link inside the expanded mobile dropdown scrolls smoothly to the selected section while leaving the menu toggle state controlled by the user.

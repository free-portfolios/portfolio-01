# A Portfolio That Takes Its Time

A dark, cinematic developer portfolio built around a layered intro sequence and a "parental advisory" visual theme. One self-contained HTML file, no build step, no framework.

## Features

**Intro sequence**
- Multi-phase camera-dive animation through a bordered frame, a winged portal mask, a grid of icon cards, and a rotating sigil
- The dive reverses, unwinding back to black before a skull reveal and the final logo reveal
- GSAP-driven timeline with eased, synced transitions
- Respects `prefers-reduced-motion` and skips straight to the site when set

**Visual design**
- Custom dark/red/ink color system defined with CSS variables
- Anton + Work Sans typography pairing
- Page-wide cursor-following ambient glow (desktop/hover only)
- Scrolling advisory-phrase marquee
- Scroll-triggered section reveals via `IntersectionObserver`

**Sections**
- Hero with animated line-reveal headline and a rotating sigil graphic
- Selected Work grid with category tags and hover states
- About with tabbed Identity / Projects panels, stacked via CSS grid so switching tabs never shifts the layout
- Elsewhere — direct links out to socials
- Contact button that opens a pre-filled Gmail compose window

**Responsive**
- Breakpoints for small phones, short/landscape viewports, tablets, and large desktop
- Mobile hamburger menu with a full-screen nav overlay

**Other**
- Right-click, text-selection and copy are disabled, and common DevTools shortcuts are blocked at the JS level — a deterrent against casual copying, not real protection, since any browser has to download the full source to render the page at all

## Tech stack

HTML5, CSS3 (custom properties, Grid & Flexbox), vanilla JavaScript, GSAP 3.12.5, Google Fonts (Anton, Work Sans).

## Usage

Open the HTML file directly in a browser, or serve the folder with any static file host. For GitHub Pages, rename it to `index.html`.

## License

MIT — free to use, but a credit to Fallinguilt or a star on the repo is always appreciated.

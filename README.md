# Personal Profile Card

A responsive, single-file personal profile card built with semantic HTML5, modern CSS (custom properties + glassmorphism), and vanilla JavaScript. No frameworks or build steps required.

## Features
- **Glassmorphism UI:** Layered frosted-glass surfaces, ambient radial background orbs, and `@supports` fallbacks for older browsers.
- **Custom Light / Dark Toggle:** Animated pill-shaped switch (`role="switch"`) with inline Sun/Moon icons and a sliding glass thumb. Respects system preference (`prefers-color-scheme`) by default, prevents theme flash on load, and persists manual toggles in `localStorage`.
- **Interactive Tabs:** Switch between **Overview** (bio and core skills) and **Selected Work** (*DocuShield AI* and *Multi-Agent Customer Support System*).
- **Quick Actions:** Clickable email (`mailto:`) and phone (`tel:`) chips in the header, plus a one-click **Copy Profile URL** button with a toast notification.
- **Responsive & Accessible:** Adapts cleanly down to `320px` mobile viewports with WCAG AA contrast, keyboard navigation (`Tab` / `Space` / `Enter` with visible focus rings), and `prefers-reduced-motion` support.

## Tech Stack
- HTML5
- CSS3 (Flexbox, Grid, Custom Properties, `backdrop-filter`)
- Vanilla JavaScript

## Getting Started
1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser.

---

Built by **Shivaji Chakravorty** · [GitHub](https://github.com/shivajichakravorty) · [LinkedIn](https://www.linkedin.com/in/shivajichakravorty/)

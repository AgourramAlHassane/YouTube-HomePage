# YouTube Homepage Clone

A responsive, static clone of the YouTube homepage built with standard HTML5 and CSS3. This project demonstrates clean UI reproduction, CSS Grid, Flexbox layouts, tooltips, and responsive design techniques across desktop and tablet screen sizes.

---

## Features

- **Responsive Navigation Sidebar:** Automatically toggles between a expanded sidebar layout (>1200px) and a collapsed mini sidebar layout (≤1200px).
- **Video Grid Layout:** Adapts dynamically using CSS Grid (3 columns on desktop, 2 columns on mobile/tablet screens under 750px).
- **Interactive Elements & UI Feedback:**
  - Dynamic tooltips on header icons and action buttons on hover.
  - Interactive channel preview cards (popover tooltips) displaying subscriber counts when hovering over channel profile pictures.
  - Hover effects on video preview cards and buttons.
- **Header Section:** Includes search bar with voice search layout, notification count badge, and action icons.

---

## Tech Stack

- **HTML5:** Semantic structural layout (`<header>`, `<nav>`, `<main>`, `<section>`).
- **CSS3:** Custom styling using CSS Grid, Flexbox, media queries, CSS transitions, absolute/relative positioning, and custom fonts.
- **Typography:** Integrated Google Fonts (`Roboto`, `Montserrat`).

---

## Project Structure

```text
YouTube HomePage/
├── index.html                 # Main HTML structure
├── Styles/
│   ├── General.css            # Base styles, body resets, main padding breakpoints
│   ├── Header.css             # Navigation bar layout and fixed top positioning
│   ├── Sidebar.css            # Left navigation bar styles and media query states
│   └── Video.css              # Video grid layouts, card previews, and channel popovers
├── YouTube-icons/             # UI icons (search, mic, notifications, SVG logos, etc.)
├── thumbnails/                # Video thumbnail images (.webp)
└── channel-picture/           # Channel avatar images (.jpeg)

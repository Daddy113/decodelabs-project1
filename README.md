# DecodeLabs -- Project 1: Responsive Frontend Interface

A responsive frontend interface for the DecodeLabs Intern Registry web application, built with **HTML5**, **CSS3**, and **vanilla JavaScript**. Designed mobile-first with modern 2025 aesthetics.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Design Highlights](#design-highlights)
- [License](#license)

---

## Features

- **Responsive Layout** -- Mobile-first design that adapts to all screen sizes (mobile, tablet, desktop)
- **Dark Mode** -- Toggle between light and dark themes with system preference detection
- **Statistics Dashboard** -- Real-time counters for total interns and per-track breakdowns with animated counters
- **Search and Filter** -- Search interns by name or email, filter by development track
- **Sorting** -- Sort by newest, oldest, name (A-Z / Z-A), or development track
- **Custom Modals** -- Registration form and delete confirmation modals with overlay dismiss
- **Animated UI** -- Smooth transitions, staggered card reveals, counter animations, and micro-interactions
- **Accessibility** -- ARIA labels, roles, keyboard navigation (Escape to close modals), and live regions
- **Mock Data Mode** -- Fully functional with built-in mock data (no backend required)
- **Semantic HTML5** -- Proper use of header, main, section, article, nav, and footer elements
- **Clean UI** -- User-friendly interface with form validation, character counters, and avatar generation

---

## Tech Stack

| Layer      | Technology                              |
|------------|-----------------------------------------|
| Structure  | HTML5 (Semantic elements)               |
| Styling    | CSS3 (Grid, Flexbox, CSS Variables, Animations) |
| Logic      | JavaScript ES6+ (DOM manipulation, Fetch API) |
| Fonts      | Google Fonts (Montserrat, Roboto, Share Tech Mono) |

---

## Project Structure

```
decodelabs-project1/
├── frontend/
│   ├── index.html      # Main HTML page with semantic structure
│   ├── styles.css      # Complete stylesheet (dark mode, responsive, animations)
│   └── app.js          # Application logic (CRUD, search, theming, mock mode)
└── README.md           # This file
```

---

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari)

### Run the Application

Open `frontend/index.html` directly in your browser, or use a local server:

```bash
cd frontend
python -m http.server 5500
```

Then navigate to `http://localhost:5500` in your browser.

The application runs fully in mock mode with sample intern data -- no backend needed.

---

## Design Highlights

- **Color Palette**: Warm earth tones inspired by 2025 Mocha Mousse trend
- **Typography**: Montserrat for headlines, Roboto for body text, Share Tech Mono for code elements
- **Layout**: CSS Grid for macro layout, Flexbox for micro components
- **Responsive Breakpoints**: Mobile-first with tablet (768px) and desktop (1024px) breakpoints
- **Dark Mode**: Full dark theme with automatic system preference detection
- **Avatars**: Deterministic color-coded initials based on intern names

---

## Key Skills Demonstrated

- Frontend development with HTML, CSS, and JavaScript
- Responsive design for different screen sizes
- Clean and user-friendly UI/UX
- Mobile-first design approach
- Accessibility (WCAG compliance)
- CSS Grid and Flexbox layouts

---

## License

This project is part of the **DecodeLabs Full Stack Developer Program -- Batch 2026**.

---

<p align="center">
  <strong>DECODELABS</strong> // PROJECT 1 -- Responsive Frontend Interface<br>
  Batch 2026
</p>

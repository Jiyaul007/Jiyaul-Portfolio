# EdBytes Milestone 2 — Responsive Portfolio

A two-section personal portfolio page built with semantic HTML and responsive CSS. JavaScript is not required for this milestone; `app.js` is intentionally empty.

## Run locally
1. Extract the project folder.
2. Open `index.html` in a modern browser.
3. Resize the browser or use device emulation to check the mobile layout.

## Required checks
- About: contains a personal introduction for Jiyaul Saifi.
- Project: includes FinanceFlow Pro with a short description and technologies being explored.
- Responsive: layout changes to a single column on screens 700px wide and below; smaller screens receive additional spacing and type adjustments.
- Evidence: see the desktop and mobile screenshots supplied with this submission.

## Basic tests performed
- Ordinary case: viewed at a desktop viewport (1440 × 1100); both sections remain readable and the project card fits the content width.
- Boundary case: viewed at a narrow mobile viewport (390 × 844) and checked at a 320px viewport; the document remained within the viewport without horizontal scrolling. CSS includes a further breakpoint at 380px for very small screens.

## What changed and what I learned
I replaced the starter placeholders with a personal introduction and a project card, then added a responsive grid-to-single-column layout, readable spacing, and accessible focus styling. I learned how CSS Grid, flexible sizing, and media queries help a page adapt to different screen widths without JavaScript.

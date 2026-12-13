CivicPulse is an independent neighbourhood issue-reporting prototype built with HTML, CSS and vanilla JavaScript.

## Run
Open `index.html`, or run `python3 -m http.server 8000` from the project folder. The Lab Switcher routes back to the December Projects Hub locally and on GitHub Pages; adjust `LAB_CONFIG` at the top of `js/app.js` if hosting paths change.

## Features
- Simulated neighbourhood selector for Igboora, Ogbomoso, Ibadan North, Ibadan South-West and Oyo Town.
- Community issue feed with category filters, search and status filters.
- Report creation with title, category, neighbourhood and description.
- Verification votes and one-way Reported → In Review → Resolved progression.
- Area snapshot, responsive layout, persistent light/dark themes and custom civic SVG favicon.
- Keyboard focus states and reduced-motion support.

## Data boundary
Reports, verification votes and status changes are stored in this browser only. Neighbourhood selection is simulated; no GPS, council integration, moderation service, accounts or shared backend are connected.

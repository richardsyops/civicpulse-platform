# CivicPulse

A light-first neighbourhood feed prototype for community reporting and visible follow-through.

## Run
Open `index.html` directly, or run `python3 -m http.server 8000` from the parent folder. The Lab Switcher routes to the sibling December Projects Hub locally and to `https://richardsyops.github.io/december-projects-hub/` on GitHub Pages. Adjust `LAB_CONFIG` at the top of `js/app.js` to change routing.

## Features
- Simulated neighbourhood selector; no browser geolocation or GPS collection.
- Community report feed with area, category and status filters.
- Create reports, support/vote on reports, and advance their demo status through Reported, In Review and Resolved.
- Persistent light/dark theme and browser-local report data.
- Responsive layout, labelled inputs, focus-visible states and reduced-motion support.

## Data boundary
This is a front-end concept using localStorage. Reports and status changes are local to the current browser and are not sent to a council, public authority or shared community backend.
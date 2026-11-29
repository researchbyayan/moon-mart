# Moon Mart

A small static prototype for Moon Mart: a public-facing store landing page at `/` and the employee scheduling and time clock interface at `/admin/`. The supplied Moon Mart logo is used as provided, cropped to remove its white page background. The store page carries the supplied tagline, Kirksville address, hours, and phone number.

## Run it

Open `index.html` in a browser, or start a local static server in this directory:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000/` and `http://localhost:8000/admin/`.

## Prototype behavior

- Weekly team roster and an individual employee view
- Add, edit, or remove shifts from the calendar
- Start/end choices are in 30-minute increments; overlapping shifts are caught
- Week navigation, current week, schedule totals, and a simple clock in/out interaction
- Schedule, selected profile, and clock state are kept in the current browser's local storage

This is a front-end prototype. It has no sign-in, shared database, manager permissions, or payroll connection. Each browser/device keeps its own changes; use a real backend and authentication before relying on it for staff scheduling or timekeeping.

## Hosting

The `/admin/` path keeps the team tool short and under the same site. For GitHub Pages' repository hosting mode, the Pages base address is `https://researchbyayan.github.io/moon-mart/` and the team tool lives under `/moon-mart/admin/`. A shorter custom domain would need to be configured on the GitHub repository separately.

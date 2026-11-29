# Moon Mart

A static Moon Mart storefront and a shift calendar prototype at `/admin/`.

## Shift calendar

The calendar opens blank with seven days displayed, currently 8 AM to 8 PM. Store hours can be changed. Team members are Amber, Ayan, Riyad, Tanvir, and Ashraf. No shifts are preloaded because the schedule has not been supplied yet.

Any person using the same browser can add, edit, or delete a daily shift record. Records can be opened by day, and the team view shows each person's recorded hours and the next Friday payday date. Start and end times use 30-minute increments.

Data currently lives in browser local storage. It does not sync between people or devices. A shared database and access rules are required before the team can use it as one live record system. This prototype does not calculate pay.

## Run locally

```sh
python -m http.server 8000
```

Open `http://localhost:8000/` and `http://localhost:8000/admin/`.

## Live site

- Storefront: https://researchbyayan.github.io/moon-mart/
- Shift calendar: https://researchbyayan.github.io/moon-mart/admin/

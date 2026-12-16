# 31 December — Jeevan's New Year Date Planner

A responsive Next.js website for planning a full day in Bengaluru on 31 December 2026. The guest can choose breakfast, places to explore, lunch, cinema, evening activity and dinner; add a movie preference, extras and a personal note; then preview and share the itinerary through WhatsApp.

## Run locally

Requires Node.js 18.17+.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Deploy free on Vercel

1. Create a GitHub repository and upload the contents of this folder. Keep `app/` and `package.json` at the repository root.
2. Sign in at https://vercel.com and choose **Add New → Project**.
3. Import the GitHub repository, keep the detected framework as **Next.js**, and click **Deploy**.
4. No environment variables or database are required.

## WhatsApp sharing

Enter Jeevan's WhatsApp number in international format without `+` or spaces, e.g. `919876543210`. If left blank, WhatsApp opens its recipient picker. Selections are not stored on a server; sharing happens from the guest's browser.

## Edit the options

Edit the `sections` array near the top of `app/page.jsx`. Update venue options, timings, wording and movie preferences as needed.

## Note

Venue names are suggestions, not bookings. Confirm New Year's Eve hours, access, prices, reservations, traffic and ticket availability before the day. Movie titles and showtimes are intentionally left for later because cinema schedules can change and may not yet be available.

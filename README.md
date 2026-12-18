# Daymate Garden Planner

Build "DayMate", a mobile-first responsive web app: a friendly personal planning assistant for busy university students who juggle classes, clinical postings, leadership meetings and chapel duties. Design for a 390px phone screen first, then scale up cleanly to tablet and desktop.

TECH: React + TypeScript + Tailwind, Supabase for auth and database. Make it an installable PWA (manifest + service worker).

STYLE: Soft pink (#F9A8D4 accent) and white, rounded cards, friendly casual tone that talks like a friend (e.g. "Drop your phone, go read 📚"). Show the name "DayMate" in the header of every screen. Bottom navigation bar: Home, Week, Focus, Garden.

DATA (Supabase tables):

- profiles: name, level, department, roles

- commitments: title, type (class/posting/meeting/chapel_duty), date, start_time, end_time, venue, repeat_rule (never/daily/mon_thu/weekly), travel_buffer_min (10/20/30), source (manual/whatsapp)

- tasks: title, date, done (bool), commitment_id (optional)

- reminders: type (leave/water/meal/study), trigger_time, message, snoozed_count

- focus_sessions: subject, duration_min, slides_goal, slides_done, started_at

- garden: days_on_plan, blooms

SCREENS:

1. Login / Sign up (email + password)

2. Home: greeting "Good morning, {name} 👋", next "Time to leave in X min" card, today's timeline, cards for water reminder, "Start focus session" and garden progress, floating pink + button

3. Week view: 7-day calendar grid (Mon–Sun) showing all commitments as coloured blocks by type, so the week is visible at a glance

4. Add Commitment form with all commitment fields, plus a "Paste from WhatsApp" button

5. Paste from WhatsApp: text box where the user pastes a copied group message; use AI to extract title, date, time and venue, then pre-fill the Add Commitment form for confirmation

6. Clash warning: on save, if the new commitment overlaps an existing one, show a dialog "Heads up, this clashes with {title} ({time})" with "Change time" and "Keep both"

7. Success screen: "Added to your day! I'll remind you {buffer} min before."

8. Time to Leave alert: shows next commitment, venue and travel time, with "On my way" and "Snooze 5 min"

9. Focus Timer: circular countdown (default 25 min), subject, slides goal (e.g. 5 slides in 10 min), Start / End buttons

10. Garden: flowers grow for each day the user completes their plan, with a progress bar and badges

BEHAVIOUR:

- Recurring commitments (e.g. Mon–Thu classes) auto-generate on the timeline and week view

- Browser notifications (with permission) for leave-now, water and meal reminders, each with a short friendly reason

- Ticking off all of today's tasks adds a bloom to the garden

- Seed demo data: Anatomy Lecture (Mon–Thu 8:30, LT2), Clinical Posting (Mon–Thu 2–5 PM, UCH Ward B), Chapel Meeting (Wed 1 PM, Chapel Hall)

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://daymate-garden-planner.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/6ea2c64f-d2a6-5938-aa27-bffc4149c4ea).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```

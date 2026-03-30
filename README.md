# 🎯 HabitStack

A lightweight, community-driven habit tracker — inspired by the 75Hard challenge but built to be fully adaptable to *your* goals.

Track what matters to you, celebrate your streaks, and stay accountable alongside others.

---

## What is HabitStack?

HabitStack started as a spreadsheet a friend put together to help people stay consistent with their health and fitness goals. The idea was simple: pick the habits you want to build, check them off each day, and see how far you can go.

This is that spreadsheet — turned into a web app.

It's not prescriptive. You choose what to track: exercise, water intake, no alcohol, fasting, sleep, steps, reading, meditation — or anything else that matters to you. The community feed means you can share wins, hit milestones publicly, and cheer each other on.

---

## Features

- **Custom habit tracking** — choose from a preset list or create your own
- **Daily check-in** — mark each habit as done ✓ or missed ✗, with optional notes
- **Progress view** — a weekly grid showing your full history, plus a score for the week
- **Streak tracking** — see your current streak for every habit, with a progress bar to the next milestone (3, 7, 14, 21, 30, 60, 75, 100 days)
- **Milestone celebrations** — toast notifications when you hit a streak milestone
- **Community feed** — a social feed where you can share updates, celebrate milestones, and like and comment on others' posts
- **No account needed** — your data lives in your browser. Just open the file and go.

---

## How to use it

### Option 1: Open locally

Download `habitstack.html` and open it in any web browser. No installation, no dependencies, no internet required.

### Option 2: Share via link

Host the file on [Netlify Drop](https://app.netlify.com/drop) by dragging the file onto the page. You'll get a public URL instantly — share it with anyone.

### Option 3: GitHub Pages

If this repo has GitHub Pages enabled, you can access the live app at:

```
https://<your-username>.github.io/habitstack
```

---

## Tech

Built as a single self-contained HTML file using:

- [React 18](https://react.dev) (via CDN)
- [Tailwind CSS](https://tailwindcss.com) (via CDN)
- Browser `localStorage` for data persistence

No build step. No backend. No framework boilerplate. Just open and use.

---

## Current limitations

This is a prototype. A few things to be aware of:

- **Data is local** — each person's habit data lives in their own browser. It doesn't sync across devices.
- **Community feed is simulated** — the feed shows demo data. Posts and likes don't persist across users in this version.
- **No accounts** — there's no login system, so data can't be shared or backed up automatically.

A backend (e.g. Firebase or Supabase) would unlock real cross-user community features — that's the natural next step.

---

## Roadmap ideas

- [ ] Real-time community feed with shared backend
- [ ] Accountability buddy system / private groups
- [ ] Weekly email or push notification reminders
- [ ] Weight tracking chart over time
- [ ] Export progress as PDF or CSV
- [ ] Mobile app (iOS / Android)

---

## Origin

This project was inspired by a habit tracker spreadsheet created to help friends stay consistent with health and fitness goals — adaptable to exercise, diet, water intake, alcohol reduction, morning routines, or anything else. If you'd like a copy of the original spreadsheet to customise for yourself, reach out.

---

*Built with [Claude](https://claude.ai)*

# SeatSignal — Find a seat that fits your brain

Built by Hariom Kushwaha for **Cosmo Hacks 2026** (theme: Tech for Student & Community Life).

Students lose time circling libraries for a seat that is quiet, powered, step-free or near. SeatSignal shows live study spaces with a personal fit score — noise, free seats, power, Wi-Fi, accessibility, walk time — then lets you reserve a seat for 20 minutes, report live conditions for community points, save spaces, and start a focus timer when you sit down.

**Honest demo note:** this is a working demo with 60 clearly labelled sample spaces. Live signals are simulated from student reports; a production version would connect campus sensors and real student check-ins.

## Features
- Personal fit score for Quiet / Power / Group / Accessible / Near me
- 60 sample spaces with search, ranking and load-more
- Reserve a seat, save spaces, live condition reporting with points
- Space detail drawer, community leaderboard, focus timer (15/25/50)
- Fast, responsive, English UI; gzip ~74 kB

## Run
```bash
npm install
npm run dev
npm test
npm run build
```

## How it works
Pick your need → spaces re-rank by fit score → reserve → walk → sit → focus. Reports from students already there keep signals fresh and earn points.

AI tools were used in building this project and are disclosed in the submission.

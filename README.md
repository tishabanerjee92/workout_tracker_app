# Workout Tracker App

A personal workout planner and tracker that runs on iPhone as a home-screen web app.

**Open it:** https://tishabanerjee92.github.io/workout-tracker-app/

## What it does

- **Coaches you**: a 4-week block (Base, Build, Peak, Deload), effort targets for every session, and a check-in after each workout that adjusts that day next week.
- **Blends your favourite styles**: strength training, HIIT, Zumba-style dance cardio, yoga, Pilates, boxing and stretching, with strength days kept in when your goal or health needs them.
- **Checks your progress every two weeks**: a short fitness test (push-ups, squats, a hold), weight, waist, energy, sleep and any new pain. The coach then moves your level up or down, swaps out moves that hurt, adds a recovery week when you're run down, and rotates in new exercises.
- **Custom workouts**: pick exercises, reps or time, rounds or sets, rest, and which days they show up.
- **Plans your week** from your age, height, weight, fitness level, goal, health conditions, equipment, training days and session length.
- **Picks a format** (timed circuit, Tabata, strength sets, low-impact circuit or mobility flow) and explains why.
- **Leaves out risky moves** for the conditions you tick (knee, back, shoulder, wrist, blood pressure, heart, PCOS, pregnancy, postpartum, osteoporosis and more) and tells you to check with your doctor. It is not medical advice.
- **Tracks the workout**: exercise, reps or time, set or round, a big countdown for every work and rest step, and what's next.
- **Talks to you**: spoken cues for each exercise and rest, "10 seconds left", "halfway", plus countdown beeps.
- **Plays nicely with music**: cues mix over YouTube Music (or any music app) instead of stopping it.
- **Form help**: every exercise has a one-line form cue plus links to an ACE Fitness guide and technique videos.
- **AI coach**: a chat with Claude that knows your profile, plan, workouts and progress checks, searches trusted health sources (WHO, NIH, NHS, ACOG, ACSM, Mayo Clinic and others) and shows its sources. It can also review your plan and suggest exercise swaps you apply with one tap.
- **History** of finished workouts. All data stays on your phone.

## Install on iPhone

1. Open the link above in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.
3. Open it from the home-screen icon. It works offline after the first visit.

## Using it with music

1. Start YouTube Music.
2. Switch to the app and tap **Start workout**.
3. The app keeps the screen awake during a workout. If your phone still locks, set **Settings › Display & Brightness › Auto-Lock** to **Never** while training.

### iOS limit

iOS pauses web apps while the phone is locked. The timer uses real clock time, so it stays correct and catches up when you unlock, but voice cues can't play while locked. Keeping the screen on avoids this.

## AI coach setup

- **Inside the Claude app** (the artifact preview) the coach works with no setup.
- **In the installed app** (GitHub Pages) add your own Anthropic API key in **Settings › AI coach**. Create it in the Claude Console under API keys and set a monthly spend limit there. The key is stored only on your phone and is sent only to Anthropic. Never commit a key to this repository.

## Files

- `index.html` – the whole app (planner, exercise library, tracker)
- `manifest.webmanifest`, `icon-*.png` – home-screen install
- `sw.js` – offline cache
- `anthropic-sdk.mjs` – the official Anthropic TypeScript SDK (v1.16.0) bundled for the browser, used by the AI coach

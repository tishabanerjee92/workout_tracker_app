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
- **AI coach**: an open-source model (Llama 3.2 1B or Qwen3 1.7B) that runs on your iPhone through WebLLM and WebGPU. It knows your profile, plan, workouts and progress checks, and looks up trusted sources (NIH MedlinePlus and recent reviews and guidelines from Europe PMC) with no API keys. It can also review your plan and suggest exercise swaps you apply with one tap. Built-in safety checks flag warning signs whatever the model says.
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

- Needs **iOS 26 or later** (Safari WebGPU). Open the app from your home screen, go to **Coach** and tap **Download model** on Wi-Fi.
- **Lite** (Llama 3.2 1B, about 0.7 GB) is the default. **Smarter** (Qwen3 1.7B, about 1 GB) gives better answers on newer iPhones. Switch in **Settings › AI coach model**.
- Your profile and chats stay on the phone. Only the key words of your question go to NIH MedlinePlus and Europe PMC to find sources.
- In the Claude preview the coach runs on Claude instead, because the preview can't download models.

## Files

- `index.html` – the whole app (planner, exercise library, tracker)
- `manifest.webmanifest`, `icon-*.png` – home-screen install
- `sw.js` – offline cache
- `web-llm.mjs` – WebLLM 0.2.89 (MLC, Apache-2.0) bundled for the browser; runs the on-device model

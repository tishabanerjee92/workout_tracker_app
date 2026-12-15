# Workout Tracker App

A personal workout planner and tracker that runs on iPhone as a home-screen web app.

**Open it:** https://tishabanerjee92.github.io/workout_tracker_app/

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
- **AI coach**: a free open-source model (Google Gemma 4) reached through OpenRouter with your own free key, so nothing big downloads to your phone. It knows your profile, plan, workouts and progress checks, and looks up trusted sources (NIH MedlinePlus and recent reviews and guidelines from Europe PMC). It can also review your plan and suggest exercise swaps you apply with one tap. Built-in safety checks flag warning signs whatever the model says. An experimental on-phone mode (WebLLM) is still in Settings.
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

## AI coach setup (free)

1. Sign in at [openrouter.ai](https://openrouter.ai) (a Google account works, no card needed).
2. Open [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys), tap **Create API key** and copy it (it starts with `sk-or-`).
3. In the app, open **Coach** (or **Settings › AI coach**), paste the key, tap **Save key**, then **Test**.

- Free limits: 50 questions a day and 20 a minute on free models. The daily count resets at midnight UTC. Don't add credits and it stays free.
- If a free model is busy, the app retries automatically through several free open models (Gemma, Nemotron, plus any new free open models OpenRouter lists, then OpenRouter's free router).
- **Optional backup:** a free [Cerebras](https://cloud.cerebras.ai) key (Settings › AI coach). It's used only when every OpenRouter model is busy or the daily limit is used up, and serves open models such as gpt-oss-120b, Llama and Qwen (about 14,000 requests a day free).
- If you see a privacy error, open [openrouter.ai/settings/privacy](https://openrouter.ai/settings/privacy) and allow free model endpoints.
- The key is stored only on your phone and is never in this repository. Your question, profile and plan go to OpenRouter and the model host to get an answer; free hosts may keep that text.
- **On this phone (experimental)**: Settings › AI coach can switch to an on-device model (Llama 3.2 1B or Qwen3 1.7B, needs iOS 26). It can crash on phones with less memory.
- In the Claude preview the coach runs on Claude instead.

## Files

- `index.html` – the whole app (planner, exercise library, tracker)
- `manifest.webmanifest`, `icon-*.png` – home-screen install
- `sw.js` – offline cache
- `web-llm.mjs` – WebLLM 0.2.89 (MLC, Apache-2.0) bundled for the browser; runs the optional on-device model

# Workout Tracker App

A personal workout planner and tracker that runs on iPhone as a home-screen web app.

**Open it:** https://tishabanerjee92.github.io/workout_tracker_app/

## What it does

The app is driven by an AI coach (free Google Gemini and open models, see setup below). It has four tabs:

- **Workouts**: today's workout with a body map of the muscles it trains, your week at a glance, and a preview of every session (effort target, swap any exercise, then Start).
- **Coach**: chat with your coach. When you ask for a change, it shows a before-and-after card and nothing changes until you tap Apply.
- **Progress**: a weekly recap, sets per muscle group this week vs last, a calendar of workouts, progress checks and your history.
- **Me**: what the coach knows about you, step-by-step setup, your own workouts and settings.


- **Gets to know you in a chat**: goals, current fitness, age and body stats, health conditions (including PCOS, pregnancy and postpartum), workout styles you enjoy, equipment and your schedule. You confirm a summary before anything is built. A form is still there if you prefer.
- **Designs your whole plan**: the coach picks the format, exercises, sets, reps, work and rest for every training day and explains the approach. Every session is checked before you see it: only exercises that suit your equipment and health are allowed, numbers are kept in safe ranges, and sessions are trimmed to fit your time. Anything that fails is replaced by the built-in planner.
- **Revises it as you go**: after each two-week progress check the coach redesigns your sessions from your test results, how the workouts felt, energy, sleep and aches. You can also ask for changes in plain words on the Coach tab ("make Fridays dance", "I hurt my knee"), then review and apply.
- **Answers questions** on the Coach tab, using trusted sources (NIH MedlinePlus and recent reviews and guidelines from Europe PMC). Warning signs always get a fixed safety message.
- **Works without AI too**: if the coach can't be reached, the built-in rule-based planner builds and adjusts your plan.

- **Coaches you**: a 4-week block (Base, Build, Peak, Deload), effort targets for every session, and a check-in after each workout that adjusts that day next week.
- **Blends your favourite styles**: strength training, HIIT, Zumba-style dance cardio, yoga, Pilates, boxing and stretching, with strength days kept in when your goal or health needs them.
- **Checks your progress every two weeks**: a short fitness test (push-ups, squats, a hold), weight, waist, energy, sleep and any new pain. The coach then moves your level up or down, swaps out moves that hurt, adds a recovery week when you're run down, and rotates in new exercises.
- **Custom workouts**: pick exercises, reps or time, rounds or sets, rest, and which days they show up.
- **Built-in planner** (backup) plans your week from your age, height, weight, fitness level, goal, health conditions, equipment, training days and session length.
- **Picks a format** (timed circuit, Tabata, strength sets, low-impact circuit or mobility flow) and explains why.
- **Leaves out risky moves** for the conditions you tick (knee, back, shoulder, wrist, blood pressure, heart, PCOS, pregnancy, postpartum, osteoporosis and more) and tells you to check with your doctor. It is not medical advice.
- **Tracks the workout**: exercise, reps or time, set or round, a big countdown for every work and rest step, and what's next. Log the reps and weight you actually did for each set.
- **Talks to you**: spoken cues for each exercise and rest, "10 seconds left", "halfway", plus countdown beeps.
- **Plays nicely with music**: cues mix over YouTube Music (or any music app) instead of stopping it.
- **Form help**: every exercise has a one-line form cue plus links to an ACE Fitness guide and technique videos.
- **Health stats**: sleep, resting heart rate, steps, weight and energy, brought in from your Garmin watch through Apple Health with a one-tap iPhone Shortcut (Garmin Connect › Connected Apps › Apple Health), or typed in. Shows 14-day trends, suggests an easier session after short sleep or a raised resting heart rate, and the coach uses them when sharing is on. Setup steps are in the app under Progress › Health. Garmin-only scores (Body Battery, stress, HRV) aren't shared to Apple Health, so they don't come in.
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

If you add an **OpenAI** key (optional, paid from your own OpenAI credit), the coach uses it first: GPT-6 Luna for chat and GPT-6.1 Terra for designing and revising your plan. A chat costs well under a cent. If OpenAI fails, your key is wrong or your credit runs out, it falls back to the free providers.

Without OpenAI, the coach uses **Google Gemini** (AI Studio free tier) first. If Gemini is busy or out of free requests, it falls back to free open-source models on **OpenRouter**, if you've added that key too.

**OpenAI key (optional):** open [platform.openai.com/api-keys](https://platform.openai.com/api-keys), create a secret key and paste it into Settings › AI coach. Set a monthly budget in OpenAI's billing settings for a hard cap.

**Gemini key (main):**
1. Open [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign in with Google.
2. Tap **Create API key** and copy it (it starts with `AIza`). Don't turn on billing, and it stays free.

**OpenRouter key (backup, optional):** sign in at [openrouter.ai](https://openrouter.ai), open [Settings › Keys](https://openrouter.ai/settings/keys), tap **Create API key** and copy it (starts with `sk-or-`).

In the app, open **Settings › AI coach**, paste the keys, tap **Save keys**, then **Test**. You only do this once per phone.

- Keys are stored only in your phone's browser storage and are never in this repository. **Test** sends only the word "OK".
- Gemini: the app tries several free Flash models in turn (Gemini 3.8 Flash, 3.6 Flash, 3 Flash Preview, Flash-Lite and others your key can use). Free limits are per model, per minute and per day; see [aistudio.google.com/rate-limit](https://aistudio.google.com/rate-limit). The daily count resets at midnight Pacific time (1:30 PM India time).
- OpenRouter: 50 requests a day and 20 a minute on free models. It tries Gemma, Nemotron and other free open models, then OpenRouter's free router.
- On Google's free tier, Google may use what you send to improve its products and people may review it. Free OpenRouter hosts may keep what they receive.
- **Privacy switch:** "Share my details with the online coach" is off until you turn it on. Off: the coach sees only what you type, and the built-in planner makes and adjusts your plan. On: your profile, plan, recent workouts and progress checks go to OpenAI if you added that key, otherwise Google Gemini (or OpenRouter when Gemini is busy), only when you tap Send, Build, Update or save a progress check. Nothing is sent when the app opens.
- Source lookups send only the key words of your question to NIH MedlinePlus and Europe PMC, never your profile.
- **On this phone (experimental)**: Settings › AI coach can switch to an on-device model (Llama 3.2 1B or Qwen3 1.7B, needs iOS 26). It can crash on phones with less memory.
- In the Claude preview the coach runs on Claude instead.

## Files

- `index.html` – the whole app (planner, exercise library, tracker)
- `manifest.webmanifest`, `icon-*.png` – home-screen install
- `sw.js` – offline cache
- `web-llm.mjs` – WebLLM 0.2.89 (MLC, Apache-2.0) bundled for the browser; runs the optional on-device model

<p align="center">
  <img src="assets/icon.png" width="120" alt="Deezed icon" />
</p>

<h1 align="center">Deezed</h1>

<p align="center">
  A personal iOS + watchOS workout tracker that generates fresh training cycles for you.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.2.0-e74c3c" alt="Version" />
  <img src="https://img.shields.io/badge/platform-iOS%20%7C%20watchOS-blue" alt="Platform" />
  <img src="https://img.shields.io/badge/built%20with-Expo%20%2B%20SwiftUI-lightgrey" alt="Stack" />
  <img src="https://img.shields.io/badge/AI%20coach-Claude-orange" alt="AI" />
</p>

---

Deezed is a Strong-style lifting tracker I built to replace my subscription, then kept going. It plans my training, runs on my wrist, and logs everything to Apple Health. The source lives in a private repo; this page tracks what it does and what ships in each release.

## What it does

**Lifting tracker**
- Workout templates with a full exercise library (870+ movements, plus your own custom exercises)
- Crash-safe live sessions: every set hits the database the moment you log it
- Previous-performance autofill, rest timer with a boxing ring bell, plate math, swipe to delete
- Progress charts (estimated 1RM and volume) and a weekly training dashboard

**Auto-generated training cycles**
- A deterministic rule engine builds a fresh push/pull/legs cycle every two weeks from your equipment, history, and saved technique reels
- An optional Claude pass adds variety and short coaching notes, and falls back to pure rules offline
- Exercise reels saved from Instagram or TikTok get tagged and worked into future cycles

**Apple Watch companion**
- The whole workout on your wrist: check off sets (auto-filled from last time), edit weight and reps, add sets, skip rest, finish
- Live heart rate from a real watch workout session, written to Apple Health with no double entries
- Wrist haptics for rest timers, works with the phone locked in your pocket

**Activities beyond the barbell**
- Live sessions for cycling, rowing, running and more, recorded to Apple Health as the actual sport
- Retroactive logging for sports where the phone stays in the locker (jiu jitsu, basketball)

## Screenshots

| Watch: live activity | Watch: workout | Watch: rest timer |
|:---:|:---:|:---:|
| <img src="assets/watch-live-activity.png" width="220" /> | <img src="assets/watch-workout.png" width="220" /> | <img src="assets/watch-rest-timer.png" width="220" /> |

| Phone: log an activity | Phone: exercise library |
|:---:|:---:|
| <img src="assets/phone-log-activity.png" width="260" /> | <img src="assets/phone-library.png" width="260" /> |

## How it's built

| Layer | Tech |
|---|---|
| iOS app | Expo SDK 57, React Native 0.86, TypeScript, expo-router |
| Data | SQLite on device (drizzle-orm), local-first, no backend |
| Watch app | Native SwiftUI, WatchConnectivity bridge to the phone |
| Health | HealthKit on both phone and watch, HKWorkoutSession for live heart rate |
| AI coach | Claude API (structured outputs, validated against a candidate whitelist) |
| Exercise data | [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (public domain) |

Everything runs on device. There is no server, no account, and no analytics. Workout data never leaves the phone except into Apple Health.

## Releases

See [CHANGELOG.md](CHANGELOG.md) for what ships in each version.

## Source

The source code is private. If you want to know how something works, open an issue and ask.

<div align="center">
  <img src="assets/hero.webp" alt="GymBros fitness tracker preview" width="100%" />
  <h1>GymBros</h1>
  <p><strong>Your go-to fitness tracker for Android.</strong></p>
  <p>Log workouts, track daily activity and turn training consistency into progress you can see.</p>
  <p>
    <a href="https://github.com/SeNsXD/GymBros/releases/download/6.0/GymBros.6.0.apk"><strong>Download APK · v6.0</strong></a>
    &nbsp;·&nbsp; <a href="https://github.com/SeNsXD/GymBros/releases/tag/6.0">Release notes</a>
    &nbsp;·&nbsp; <a href="#screenshots">Screenshots</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Android-12%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 12+" />
    <img src="https://img.shields.io/badge/Version-6.0-10b981?style=flat-square" alt="Version 6.0" />
    <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  </p>
</div>

## What's new in 6.0

### Step counter and live routes · Beta

GymBros counts steps while open using device step sensors, with an accelerometer fallback during active sessions. Optional all-day sync helps catch up after the screen is off. Set a daily goal, see a seven-day chart and expand each day to review saved routes and sessions.

Start a walk or run to see your GPS trail, distance, elapsed time, live and average pace, calories and steps. A foreground notification keeps the session visible, and checkpoints help recover interrupted sessions. Distance contributes to the daily cardio goal. Step data, routes and preferences are included in encrypted Google Drive backups.

### Post-run summaries and share cards

Completed sessions receive an editable name and save their stats and music log. Choose a dark map card or use a photo, then drag and zoom the route and stats, choose an accent color and toggle individual details. Export a 1080 × 1920 PNG to Pictures or share it with another app.

### Daily quests and My Stats

The redesigned quest sheet shows completion, remaining XP and individual quest progress. My Stats brings streaks, level and XP milestones together with lifetime totals for training time, workouts, personal records, distance, cardio, water and songs played. Save or share the full stats page as an image.

### Smarter exercise selection

Add Exercise and Replace Exercise surface frequently completed movements first. Replacement suggestions highlight similar movements and equipment variations. Turn suggestions on or off under Profile → Preferences.

### Other improvements

Spotify seek and playback progress now stay in sync more reliably. Workout reordering has a clear Done action, and set editing handles the keyboard more cleanly. Home cards and navigation received visual refinements.

## Core features

- **Workout logging** — Start strength or cardio sessions, add exercises and sets, save layouts and review past workouts.
- **Progress** — Compare sessions and review performance, personal records and body-weight trends.
- **Hydration** — Log water and follow your daily target.
- **Spotify** — Control playback during training, browse playlists and search for music.
- **Home and widget** — Customize home cards and activity ring slots, including the beta step counter.
- **Backup** — Restore training data from an encrypted backup in your private Google Drive app data folder.

## Screenshots

<div align="center">
  <img src="assets/01-home.webp" width="24%" alt="Home dashboard" />
  <img src="assets/02-workout.webp" width="24%" alt="Workout overview" />
  <img src="assets/03-start-workout.webp" width="24%" alt="Start workout" />
  <img src="assets/04-active-workout.webp" width="24%" alt="Active workout" />
  <img src="assets/05-workout-complete.webp" width="24%" alt="Workout complete" />
  <img src="assets/06-saved-layouts.webp" width="24%" alt="Saved layouts" />
  <img src="assets/07-add-exercise.webp" width="24%" alt="Add exercise" />
  <img src="assets/08-past-workouts.webp" width="24%" alt="Past workouts" />
  <img src="assets/09-performance.webp" width="24%" alt="Performance" />
  <img src="assets/10-workout-comparison.webp" width="24%" alt="Workout comparison" />
  <img src="assets/11-my-stats.webp" width="24%" alt="My Stats" />
  <img src="assets/12-daily-quest.webp" width="24%" alt="Daily quest" />
  <img src="assets/13-water.webp" width="24%" alt="Water tracking" />
  <img src="assets/14-progress.webp" width="24%" alt="Progress" />
  <img src="assets/15-run-tracker.webp" width="24%" alt="Run tracker" />
  <img src="assets/16-music-player.webp" width="24%" alt="Music player" />
  <img src="assets/17-gym-checklist.webp" width="24%" alt="Gym checklist" />
  <img src="assets/18-profile.webp" width="24%" alt="Profile" />
</div>

## Tech stack

- Android 12+ (SDK 31+), Kotlin and Jetpack Compose with Material 3
- MVVM, Kotlin Coroutines and Flow
- Spotify App Remote SDK and Spotify Auth
- Google Drive REST API for encrypted backup

## Installation

1. Download [GymBros.6.0.apk](https://github.com/SeNsXD/GymBros/releases/download/6.0/GymBros.6.0.apk) from the release.
2. Open the APK and allow installation from your browser or file manager if Android asks.
3. Launch GymBros. Cloud backup is optional.

## Community and support

Share feedback on [Discord](https://discord.gg/X9b6TSYdVk) or open a [GitHub issue](https://github.com/SeNsXD/GymBros/issues).

<p align="center">Part of <a href="https://github.com/SeNsXD"><strong>xdNOT-Labs</strong></a>.</p>

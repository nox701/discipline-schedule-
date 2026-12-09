# PlanX — Smart Daily Schedule, Focus & Discipline Tracker

![Status](https://shields.io)
![Platform](https://shields.io)
![Offline](https://shields.io)
![License](https://shields.io)

**PlanX** is a lightweight, offline-first personal discipline and time-management application built for web browsers and Android devices. Designed to eliminate procrastination and digital distractions, it combines an automated daily schedule, custom audio alarms, a Pomodoro focus engine, a full-screen distraction blocker, and a 7-day discipline analytics dashboard—all running locally on the client side without external servers or tracking.

🔗 **Live Demo:** [https://github.io](https://github.io)

---

## Key Features

### 1. Automated Daily Schedule & Background Alarms
* **Real-Time Task Tracking:** Automatically detects the active task based on the current time, displays a live countdown timer, and previews the upcoming activity.
* **Custom Audio & Offline Synth Alarm:** Supports uploading custom `.mp3` / `.wav` alarm tracks (stored locally via Base64/LocalStorage) alongside a built-in Web Audio API square-wave synthesizer fallback that works 100% offline.
* **Service Worker System Notifications:** Uses `ServiceWorkerRegistration.showNotification()` and vibration patterns to deliver persistent system alerts even when the app is minimized or the device screen is locked.

### 2. Focus Mode (Pomodoro Timer)
* **Structured Deep Work:** Includes built-in **25/5 min** and **50/10 min** work/break intervals with custom session goal tagging.
* **Session Logging:** Automatically tracks completed deep-work sessions and total focused minutes.

### 3. Focus Lock (Distraction Blocker Overlay)
* **Zero-Distraction Environment:** Locks the interface into a pitch-black, full-screen minimalist view displaying only the remaining time and current objective.
* **Friction-Based Exit:** Prevents impulsive quitting by requiring a **3-second press-and-hold** interaction to unlock and exit the screen.

### 4. Discipline Analytics & 7-Day History
* **Daily Completion Rate:** Tracks completed vs. scheduled tasks in real time and calculates a daily discipline percentage.
* **7-Day Performance Chart:** Visualizes weekly consistency trends using persistent client-side storage (`localStorage`).

### 5. Hardware & Localization Support
* **Screen Wake Lock API:** Prevents the mobile screen from dimming or sleeping during active study or coding sessions.
* **Bilingual Interface:** Instant switching between **Uzbek (`O'Z`)** and **Russian (`РУ`)**.

---

## Architecture & Tech Stack

PlanX is engineered with a **zero-dependency, privacy-first client-side architecture** so that user schedules, audio files, and productivity metrics never leave the device:

* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+)
* **Browser APIs:**
  * `Service Worker API` (Background system notifications & offline caching)
  * `Screen Wake Lock API` (Preventing device sleep during study sessions)
  * `Web Audio API` (Zero-asset offline alarm generation)
  * `Fullscreen API` & `LocalStorage API` (Distraction lock & persistent state)
* **Mobile Packaging:** Packaged as a standalone Android `.apk` with background execution and notification permissions.

---

## Project Structure

```text
discipline-schedule-/
├── index.html      # Complete UI, state management, Pomodoro, Focus Lock, and Analytics
├── sw.js           # Service Worker for background notifications and focus handling
└── README.md       # Project documentation
```

---

## Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Navigate to the project directory:
   ```bash
   cd discipline-schedule-
   ```
3. Serve via any local HTTP server (required for Service Worker & Wake Lock APIs):
   ```bash
   npx serve .
   ```

---

## Author

Developed by **[@nox701](https://github.com)** as part of a Computer Science & Cybersecurity software portfolio.

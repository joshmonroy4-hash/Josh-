# StudyPlan Alarm — Daily Lesson Scheduler & Alarm PWA

An installable Progressive Web App (PWA) for organizing your daily lessons with **real-time lesson alarms**, **live countdowns**, **custom ringtones**, **vibration alerts**, and a **Pomodoro focus timer**.

## Features
- **Live Real-Time Clock & Next Lesson Countdown**: Displays current time and exact countdown (`HH:MM:SS`) to your upcoming lesson.
- **Per-Lesson Alarm Toggle**: Enable or disable alarms individually for any scheduled lesson, with optional **5-minute early reminder**.
- **Full-Screen Ringing Alarm Modal**: Plays a repeating melodic chime via Web Audio API, triggers phone vibration, sends a system notification, and lets you **Start Lesson**, **Snooze 5 mins**, or **Dismiss**.
- **Test Alarm Button**: Preview and unlock browser audio/notifications with one tap.

## How to Host on GitHub Pages & Install on Chrome
1. Extract all 6 files from `studyplan-alarm-github-pwa.zip`.
2. Create a **Public** repository on GitHub (e.g., `study-planner-alarm`), upload all 6 files (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`), and click **Commit changes**.
3. Go to **Settings → Pages**, set **Source** to **Deploy from a branch** → **`main`** / **`/ (root)`**, and click **Save**.
4. Open your `https://<your-username>.github.io/study-planner-alarm/` link in **Google Chrome**, tap **⋮ → Add to Home screen → Install**, and tap **Enable Sound & Alerts** inside the app.

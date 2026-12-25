# My Life Planner (Android-friendly, local-first)

## Included
- Daily dashboard and due-today task list
- Tasks with due dates, priority, category, optional time and notes
- Monthly calendar with task counts and selected-day view
- Daily habit check-ins
- Personal goals
- Local JSON export/import backup
- Offline cache after first successful load

## Privacy and limitations
All planner records are stored in the browser's localStorage on this device. No account, server database, analytics or AI API is used. The "daily planning suggestion" is a simple on-device rule, not a generative AI feature. Browser notifications/alarms are not implemented; the optional time field is a planning detail only. Back up regularly. Clearing browser storage can erase records.

## Install on Android for free
1. Publish the contents of this folder to a static HTTPS host (for example, a private repository is not required; do not publish personal planner data because this folder contains only app code).
2. Open the HTTPS site in Chrome on Android.
3. Use Chrome menu ⋮ > Install app / Add to Home screen.
4. Open the installed app. Add your tasks; they remain in that browser profile on that device.

A static host is needed for PWA installation and service-worker offline caching. The app itself has no paid backend requirement. A local-only browser app does not sync between devices.

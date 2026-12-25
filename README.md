# Detention Timer

Simple offline-ready detention timer built for phones.

## What's included
- **Big Start / Stop / Resume buttons** with an explicit **segment & pause log** so stopping and resuming never hides a gap (even after a sub-second stop/restart) or shifts the `Billable at` timestamp.
- **Full dates & time zones**: Every timestamp in the copied summary includes the date, year, and time zone (e.g. `Dec 24, 2026, 8:00 AM PST`).
- **Edited-time audit markers**: Manually changing **In** or **Out** flags the timestamp on screen, in the time log, and in **Copy Summary** with the original tapped time (e.g. `In: 4:00 AM PST (edited, tapped 8:00 AM PST)`), and blocks future **In** / **Out** times.
- **Load & Rate Details**: Load #, facility, appointment time, **free time from Arrival or Appointment** (early arrivals wait until appt; resetting always reverts to Arrival and missing-appointment mode warns clearly), editable **free hours** and **$/hr rate** to match any ratecon.
- **Past Loads archive**: Resetting saves the completed load snapshot (with summary, dates, time zone, and edit markers) to **Past Loads** (up to 50 loads) so you can pull up a disputed claim weeks later. **Past loads live in this browser only**—clearing browser data or losing the phone erases them, so text or email yourself each summary.
- **Honest storage & safe Reset**: Tracks session and history saves independently and verifies writes to `localStorage`. If saving to **Past Loads** fails when you tap Reset, the active load stays on screen with a persistent warning, zero phantom history entries are added, and you can copy the summary before tapping **Reset anyway**.
- **True offline reload**: Includes a service worker (`sw.js`) and web app manifest (`manifest.webmanifest`) so once opened online, it reloads without cell signal and installs cleanly to your home screen.
- Automatic light and dark theme support.

## Usage

Open the live link once online so your phone caches it for offline use:
https://biscuittrash.github.io/detention-timer/

On your phone, add it to your Home Screen from Chrome (`⋮ → Add to Home screen` on Android) or Safari (`Share → Add to Home Screen` on iPhone).

> **Tip:** Always get your in and out times written and signed on the BOL as well—the timer records what you tapped, not proof you were on site.

## License

## Copyright

© 2026 Larry Stokes. All rights reserved. Drivers may use the live app free for their own loads. You may not copy, change, host or sell it without my written permission.

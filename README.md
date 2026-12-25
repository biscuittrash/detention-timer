# Detention Timer

Simple offline-ready detention timer built for phones.

## What's included
- **Big Start / Stop / Resume buttons** with an explicit **segment & pause log** so stopping and resuming never hides a gap (even after a sub-second stop/restart) or shifts the `Billable at` timestamp.
- **Full dates & time zones**: Every timestamp in the copied summary includes the date, year, and time zone (e.g. `Dec 24, 2026, 8:00 AM PST`).
- **Edited-time audit markers**: Manually changing **In** or **Out** flags the timestamp on screen, in the time log, and in **Copy Summary** with the original tapped time (e.g. `In: 4:00 AM PST (edited, tapped 8:00 AM PST)`), and blocks future **In** / **Out** times.
- **Load & Rate Details**: Load #, facility, appointment time, **free time from Arrival or Appointment** (early arrivals wait until appt; resetting always reverts to Arrival and missing-appointment mode warns clearly), editable **free hours** and **$/hr rate** to match any ratecon.
- **Past Loads archive**: Resetting saves the completed load snapshot (with summary, dates, time zone, and edit markers) to **Past Loads** (up to 50 loads) so you can pull up a disputed claim weeks later.
- **Honest storage status**: Verifies writes to `localStorage` and shows a persistent warning banner if the browser blocks storage or fills up—never claims a save succeeded when it didn't.
- **True offline reload**: Includes a service worker (`sw.js`) and web app manifest (`manifest.webmanifest`) so once opened online, it reloads without cell signal and installs cleanly to your home screen.
- Automatic light and dark theme support.

## Usage

Open the live link once online so your phone caches it for offline use:
https://biscuittrash.github.io/detention-timer/

On your phone, add it to your Home Screen from Chrome (`⋮ → Add to Home screen` on Android) or Safari (`Share → Add to Home Screen` on iPhone).

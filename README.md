# Detention Timer

Simple offline-ready detention timer built for phones.

## What's included
- **Big Start / Stop / Resume buttons** with an explicit **segment & pause log** so stopping and resuming never hides a gap or shifts the `Billable at` timestamp.
- **Full dates on every timestamp** (`In`, `Billable at`, `Out`, segment log, and copied summary—including years in the summary) so multi-day holds stay unambiguous.
- **Load & Rate Details**: Load #, facility, appointment time, **free time from Arrival or Appointment** (handles early arrivals accurately), editable **free hours** and **$/hr rate** to match any ratecon, and manual **In / Out** time correction.
- **Honest storage status**: Verifies writes to `localStorage` and shows a persistent warning banner if the browser blocks storage or fills up—never claims a save succeeded when it didn't.
- **True offline reload**: Includes a service worker (`sw.js`) and web app manifest (`manifest.webmanifest`) so once opened online, it reloads without cell signal and installs cleanly to your home screen.
- **Copy Summary** button (broker-ready audit trail with load details, rate, dates, and pause log) and two-tap **Reset** confirmation (clears the load/session while keeping your preferred rate settings).
- Automatic light and dark theme support.

## Usage

Open the live link once online so your phone caches it for offline use:
https://biscuittrash.github.io/detention-timer/

On your phone, add it to your Home Screen from Chrome (`⋮ → Add to Home screen` on Android) or Safari (`Share → Add to Home Screen` on iPhone).

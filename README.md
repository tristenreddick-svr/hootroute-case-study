# HootRoute: case study

HootRoute is an Android app for rideshare and delivery drivers. An offer shows up with a price, a distance and a few
seconds to decide. The driver says the numbers out loud, and HootRoute answers GOOD, OKAY or DECLINE based on that
driver's own costs and goals.

**The app's source code is private.** This page explains what it does and how some of the harder problems were solved.

![Four HootRoute screens with sample data: Home, a finished check, trip history, and the tax estimate](images/screens.png)

| | |
| --- | --- |
| Status | In development. Tested on a real phone during real drives. Not in an app store yet |
| Built with | Kotlin, Jetpack Compose, Room, MapLibre, on-device text recognition |
| Size | About 30,000 lines of Kotlin and 640 automated tests |
| My role | Product owner: what to build, the rules, the reviews and the phone testing |
| Code | Written with AI coding agents, mostly Claude Code |

## What it does

- **Checks an offer by voice or keypad** in a small panel that floats over the gig app. It shows dollars per hour,
  dollars per mile and what is left after car costs.
- **Logs trips and miles** by GPS, sorted into business and personal, with an exportable mileage log.
- **Tracks shifts, expenses and a rough tax estimate**, so drivers can see their real hourly pay.

![The verdict panel showing GOOD in blue with a check mark, and DECLINE in dark red with a cross](images/verdicts.png)

A verdict always uses a word, a color and a shape together, so it does not depend on seeing color.

## Three problems worth explaining

### 1. GPS went silent in the middle of drives

Trips were missing miles. The first suspect was Android putting the app to sleep, so a wake lock was added for the
length of a trip. Late check-ins stopped, but the silent stretches did not.

The app's own trip log was then compared with Android's location log from the same drive. The app was running and still
asking for GPS. Android had switched the request off, because the phone's Power saving mode turns GPS off for every app
while the screen is off.

No app can override that. So HootRoute now warns the driver when Power saving will stop GPS and writes the change to its
log. Miles from a silent stretch are kept separate and offered for review. They are never quietly added to the total.

### 2. Voice cut drivers off

Drivers pause while their eyes move from the price to the miles to the minutes. The app treated about one second of
quiet as "finished", so people had to rush.

A longer timer would have made every check slower. Instead, the words decide: the app keeps listening while a number is
missing or a phrase is unfinished ("twelve point..."), and stops soon after the offer is complete. The logic is plain
Kotlin with no Android code in it, so it is covered by fast unit tests.

### 3. Keeping the "no internet" promise

HootRoute has no internet permission. That is easy to say and easy to break, because any library can add the permission
during a build.

So the build checks the final merged manifest and fails if a network permission is in it. The promise is enforced by a
machine and not by memory. Speech recognition is done by the phone's own speech service, which is separate from the app.

## How I work with AI agents

- **Written rules first.** The hard limits live in the repository, so every agent session starts with them: no internet,
  never read or control another app, and never lose a driver's data in an update.
- **One feature, one branch, one agent.** Larger features get a written spec that I approve before any code.
- **A local gate before every merge:** unit tests, a release build and lint.
- **A second look at risky changes.** A separate review agent compares the change with the app's promises.
- **Database upgrades are tested** against real SQLite, so an update does not wipe history.
- **Screens are drawn in tests** and saved as pictures. The pictures on this page came from those tests.

---

All numbers in the pictures are sample data. HootRoute is independent and is not affiliated with Uber, Lyft, DoorDash
or Instacart. Text and images © 2026 Tristen Reddick, all rights reserved.

# Flight lifecycle

What happens from SimBrief import to a finished flight, step by step.

Last reviewed: 2026-12-27

| # | Step | How it works |
| --- | --- | --- |
| 1 | Import | The pilot imports their latest SimBrief plan and is checked in with its estimated times, without waiting for Operations. The briefing is generated: manifest, cargo, loadsheet, seat map, weather, NOTAMs, gate, stand, runway. While the flight is checked in or boarding, a newer plan the pilot makes in SimBrief is offered as a new F-PLN revision, which can be accepted until off-block; once boarding finishes, accepting it leaves the load as boarded. See "Newer SimBrief plans" in `briefing-content.md`. |
| 2 | Boarding | The Transponder is not expected to run yet. Real aircraft have it off while passengers board. The exception is a pilot using the GSX integration: the Transponder has to be running to see them request boarding through GSX, and it starts boarding when they do. With the integration on, the Preflight view shows boarding and cargo loading live, with an estimate of when they finish, and an empty departure stand is filled from the one GSX has the aircraft parked at. See `transponder.md`. |
| 3 | Doors closed | The pilot starts the Transponder once the doors are closed and boarding is finished, before pushback. This mirrors the real Mode S procedure, and the product teaches users how it works. |
| 4 | Off-block | Detected automatically from the first position report with ground speed above **3 knots**; below that the aircraft counts as standing. See "Why 3 knots" below. The pilot can also report off-block by hand and confirm it in a dialog; the time recorded is the moment they confirm. There's no typed time. |
| 5 | Taxi and takeoff | The actual takeoff runway is compared with the selected one (bonus if they match). Takeoff punctuality is appreciated, never punished. |
| 6 | Cruise | Position reports roughly every 15 to 30 seconds. |
| 7 | Live view | Built: the flight page moves through seven views with the flight, with a live map from off-block on. See "Tracking" in `platform-rules.md` and "Live view" below. |
| 8 | Emergency or diversion | Pilot-declared. A diversion ends the flight at the diversion airport. |
| 9 | Landing | Detected automatically. The target is zero missed landings. |
| 10 | On-block | The pilot reports it (chocks on) and confirms it in a dialog. It isn't reliably detectable, and a real tablet wouldn't know either. |
| 11 | Disembark | The pilot is prompted to disembark. With the GSX integration on, requesting deboarding through GSX starts it, and it finishes when GSX completes it. With the integration on, the Taxi in view shows deboarding live as GSX counts it, like crew counting passengers off, with an estimate of when it finishes, and an empty arrival stand is filled from the one GSX has the aircraft parked at. See `transponder.md`. |
| 12 | Finish | On Taxi in, the pilot enters the actual fuel burn by hand. This is deliberate realism: a real EFB has no link to aircraft systems, even though the sim could provide the number. |
| 13 | Cancelled | From check-in until landing, the captain or Operations can cancel the flight, saying why. It ends as Cancelled and stays in Operations' finished flights with its reason, but leaves the pilot's flight history, which keeps only flights flown to the end. A flight Operations planned can be flown again instead of dropped. See "Cancelling a flight" in `platform-rules.md`. |
| 14 | Not finished | The platform tidies up flights left behind, so stale flights don't show as live and the pilot can import the next one. A flight checked in but not boarded within 24 hours is cancelled as "Not boarded within 24 hours". A flight left between boarding and landing is cancelled as "Left unfinished" about 24 hours after its scheduled on-block. A flight that landed but never reached the stand is closed 24 hours after the last thing anyone did on it: the aircraft and the pilot are at the airport it landed at, but it has no block time and counts towards no statistics, passport stamp or postcard. A flight that reached the stand but was never closed is closed once 24 hours have passed since both its scheduled and its actual on-block, without the fuel burn. When the platform closes a flight, an open emergency is resolved with it, and an unsettled delay stays for Operations to allocate. A cancellation costs no points; if points ever penalise unfinished flights, only the platform's cancellations count, because a stated reason can't be checked. |

## Why 3 knots

Reported GPS positions are never exactly the same, as in the real world, so a parked aircraft jitters slightly; the threshold absorbs that. Average pushback speed is about 8 knots (from Oskar's research and conversations with airport people).

## Live view

The full flight plan is already shown well.

While the flight is in cruise, the pilot can enter the actual fuel on board at any fix of the flight plan, e.g. at the oceanic boundary between Shanwick and New York Oceanic. It's typed by hand, for the same reason as the fuel burn at the end of the flight, together with the time it was read, in UTC. The time starts at the current minute, so a pilot who reports over the fix leaves it, and one who reports later types when they read it; it can't be before takeoff or in the future. The figure shows beside the planned fuel for that fix, with the difference from it. A figure below the plan is tinted a pale amber and one above it a pale green. Below the minimum fuel for that fix it turns red with a warning sign. The pilot can correct the figure and the time until the flight lands, and it stays on the flight afterwards. The flight's fuel card lists every report with the time it was read and its difference from the plan, on the flight page, in the flight's history and for operations.

Coming: trend monitoring raises a high-priority warning when figures look dangerous (a possible fuel leak). The pilot in command always decides.

## When the manual off-block button is used

- The Transponder isn't working. The pilot can still track progress and sort out the Transponder later.
- The Transponder was started at the same moment as pushback, to speed things up.

The button records a time, nothing more. Someone could still fake it, so manual off-blocks are compared with the movement the Transponder later reports.

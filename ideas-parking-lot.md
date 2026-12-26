# Ideas parking lot

Undecided ideas and Claude's unconfirmed suggestions. **Nothing in this file is decided.**

Last reviewed: 2026-12-26

Add ideas from chats, GitHub issues and notes here. Move an item into `product/` only when Oskar decides it.

| Label | Meaning |
| --- | --- |
| Idea | Oskar's idea, not decided |
| Claude suggestion | Proposed by Claude, **not confirmed by Oskar** |

## Oskar's ideas

Every item in this section is labelled **Idea**.

### Briefing and data

- OFP reading help: hover tooltips for OFP abbreviations, plus docs on reading a SimBrief OFP (the first 2 or 3 pages matter most). Doubles as marketing.
- "Don't know SimBrief?" pop-up pointing to tutorials.
- Plain-language NOTAM translation as a paid add-on.
- ATIS notices in plain language from fixed templates, such as "Runway 18L is closed". A small AI model would only pick the template and its details, never write the text.
- Collect fuel-burn data now to detect per-aircraft bias later (e.g. the iniBuilds A350 burning about 1% more than its SimBrief profile) and suggest extra fuel next time. Share aggregated insights with SimBrief or add-on developers such as iniBuilds, to build relationships.
- Commercial aircraft-registration APIs (e.g. JetPhotos). Heavy work and agreements; not soon.
- Official AIP charts through a source like ChartFox or MSFS 2024's Lido charts. Terms unknown.
- Keep historic airlines such as Alitalia; some simmers want to fly them.
- Airline-specific loadsheet and flight-plan layouts, given format input.
- Oceanic clearance in the Oceanic briefing: request a track, level and Mach before the entry point and keep the clearance with the flight. The flight has nowhere to store a clearance yet.

### Tracking and events

- "Track any flight" mode: tracking only, no briefing, for aircraft outside the scope. Low priority.
- Write down the taxi clearance after landing, such as "17A via A, W, B, hold short 22L", and see the way drawn on the map. After the launch.
- Import a pilot's flight history from Volanta. Far future.
- **Flight card to share** (low priority). After a flight, one picture to post on Discord or social media: the route on the map, the aircraft's registration, what was carried and the touchdown figures, with a link to the flight. Pilots who share it bring others in, at no cost.
  - Only the captain can make one, because the debrief is theirs alone.
  - It shows figures, not a verdict on the landing.
  - **Open:** what the link does on a private flight.
- Automatic matching of flights to VATSIM events, once there are enough users.
- After a diversion, prompt the pilot to continue onward or ferry back.
- Bonus for landing at the declared diversion airport or making a good emergency landing.
- Automated community stats (busiest airport, busiest route).
- A ground-handling bill for each flight, taken from GSX. GSX keeps a running price for the ground services it performs, in US dollars and the airport's local currency. In the first test, in December 2026, 8 minutes on a Heathrow jetway came to £87, about $113.
  - Show the bill for the turnaround at each end of the flight, service by service, with the total.
  - Add it up over time: per flight, per airport and per aircraft.
  - The figures are GSX's own and are for display only. They never count towards points, and a flight flown without GSX simply has no bill.
  - So far only the jetway charge has been seen. What refuelling, catering and the other services charge still has to be checked on a full turnaround.

### Collectibles and profile

- Virtual type ratings: a short course per aircraft type (e.g. 10 sentences on operating the 777, then about 5 questions; a few hundred questions in total), shown as a certificate or badge on the profile. Content from AI, checked by airline experts or the community. Alternatively earned by experience, e.g. 25 flights on type.
- Yearly postcard editions, so pilots revisit cities to collect the new one.
- Physical postcards mailed to subscribers.
- Theme that follows daylight at the aircraft's position (bright while flying over LA, even when it's night at home). Build it, ship it, ask users.

### MyPreflight Maps

- Pin airport maps and share the pins, as another reason to have an account.

### Platform

- Virtual-airline integration (phpVMS, vAMSYS), both ways, e.g. combining VA PIREPs with MyPreflight.
- Facebook login.
- Marketing emails, e.g. win-back for lapsed subscribers with a discount; a newsletter.
- An installer for the Transponder, with extra features.
- A small server that gathers Transponder logs, to debug live what goes where. Not now (December 2026).
- In-app feedback system.
- Funnel and Hotjar-style UX analytics.
- Native mobile apps. Far future at most.
- X-Plane, German and Polish: only on demand.

### From the backlog

Open requests that aren't in progress. Work already in progress is tracked in `features/catalogue.md`.

- **Aircraft technical logbook.** Informational only; nothing blocks dispatch.
  - ATA chapter reference data: a curated ATA-chapter taxonomy used when a defect is filed.
  - Aircraft utilization ledger: total time since new, block time and cycles per airframe, accrued as flights complete.
  - Defect reporting: pilots who have flown an aircraft report defects against the ATA taxonomy.
  - Defect triage: operations confirm, reject or resolve reported defects, with a classification tied to the aircraft's ETOPS threshold.
  - Technical status and logbook feed: whether the aircraft is serviceable and ETOPS-ready, plus a chronological logbook.
  - A confirmed defect could limit the aircraft's ETOPS approval to a lower step, remove ETOPS, or ground it. The most restrictive confirmed defect would set the aircraft's status. Reports not yet reviewed would change nothing.
  - The utilization ledger would start at zero and count only flights flown in MyPreflight.
- Move airport management to the admin user.
- **Current flight summary.** On a wide screen, the dashboard's current flight card adds the load figures (passengers, cargo, crew, block fuel), marked preliminary or final, plus the destination and en-route alternates and the aircraft's ETOPS approval.

## Claude's suggestions (not confirmed by Oskar)

Every item in this section is labelled **Claude suggestion** and is not decided.

### Transponder and download page

- Sign the .exe, publish checksums, and put "open source, anyone can inspect it" next to the download button.
- The updater verifies the new file's signature before telling the user to run it. It already checks the published checksum.
- Send the aircraft's true ground track instead of its magnetic compass heading, so the track shown beside the vertical profile is the path flown, not where the nose points.
- Add figures from the sim to the Discord presence, such as the flight level in cruise ("Cruise FL360, landing at 15:50 UTC").
- We know which Transponder version each pilot runs, so very old versions can be refused once a breaking change comes.
- Tell users that old versions in Downloads can be deleted.
- One read for the Transponder: a single request returning only what it shows (the pilot's name, the current flight and the Discord presence), instead of the full profile and flight it fetches today.
- Keep "Transponder" as the public name and use it everywhere (download page, app, support, file name), with a one-line explanation for non-geeks. Download-page line: "Your own transponder, running on your PC."
- Three distinct connection states:
  - "your browser paused updates" (reconnect quietly when the tab is focused again);
  - "Transponder silent, waiting" (grace period with a visible countdown);
  - "sim stopped responding" (urgent; the Transponder is still online but the sim is gone, which is how it can tell a crash from an internet drop).
- Shorter grace period on the ground and in taxi, longer in cruise, where a few minutes of gap matter least.
- Show manual off-blocks visibly on the flight page.
- Note: many European airports (e.g. Frankfurt, Heathrow) want Mode S on at the gate before pushback is requested. The "after doors closed" rule fits that.
- Download page plan:
  - a hero line such as "Track your flights. Zero impact on your sim.";
  - one download button showing version, size and Windows 10/11, free, no installer;
  - trust badges: about 20 MB, lightweight, open source, kept up to date;
  - **the most important part:** a plain "what it reads / what it doesn't read" block;
  - three setup steps with a real console screenshot;
  - checksum and signing info;
  - FAQ: Windows SmartScreen warning, VATSIM, MSFS 2020 vs 2024, uninstalling = deleting the file;
  - footer with release notes, Discord support and the sim-only disclaimer.

### Turnaround progress

- Compare the boarding estimate with the estimated off-block, and say when boarding will run past it.

### Accounts, privacy and moderation

- Let pilots choose flight visibility during onboarding; never flip existing flights silently when the default changes to public.
- Warn on the delete screen that the email address can't be reused.
- Tell the pilot when a Transponder is signed in to their account: by email, and by Discord message when Discord is linked, naming the computer with a link to sign it out. The approval page could also say where the request came from.
- Make the stored hash of a deleted email harder to reverse than a plain hash.
- Generated avatars instead of photo uploads.
- A display name or callsign option, with the real name optional.
- Nickname guards: reject URLs, multilingual blocklists (Polish included), block registration-shaped names, a report button.
- An unticked marketing opt-in at sign-up.
- Automated CSAM scanning for any uploads (e.g. Cloudflare's tool).

### Product and data

- Cargo realism mix: iconic loads (iPhones out of Zhengzhou) plus everyday ones, so it doesn't feel like a theme park.
- Keep sponsored points off the main leaderboard.
- "For flight simulation use only" in the footer, on briefings and in the terms.
- NOTAM translation as the first post-launch feature, translating each NOTAM only once, with rules for the common patterns before any AI call.
- Closed runways on the map:
  - Say when a closure that hasn't started yet will begin, so a pilot briefing early sees it coming.
  - Draw a closure that doesn't apply to everyone, such as one for part of the runway or for large aircraft only, as a caution rather than in red.
- ATIS notices: start with closed runways, landing aids or lights out of service, and windshear. Leave out birds, which most US ATIS mention. Show a notice only when the words it came from are in the ATIS.
- SIDs: on a runway change show a dashed direct line; after takeoff the real track replaces the planned SID; build a library of runway and SID pairs from imports, expiring per AIRAC.
- Bring in FAA CIFP once per AIRAC cycle, the same way airport data is refreshed.
- The SimBrief navlog may include SID and STAR fixes with coordinates; check before building a procedure database.
- Seed registrations from the OpenSky Network database; take type and operator from open data, not SimBrief; reject mismatches.
- For curfews and noise abatement, start from AIP sections AD 2.20 and AD 2.21; do the top 50 airports semi-manually.
- Ask ChartFox about charts; never rehost AIP charts.
- Confirm AeroLOPA's licence before launch.
- Let Operations remove the hold layout assigned to an aircraft, so it goes back to its type's default. Today they can only switch it to another variant.
- Tell a pilot on Discord when Operations accept or reject their data proposal, with the reviewer's reason.
- A yearly recap for each pilot (a "Wrapped"), built from the flight statistics already recorded each day.
- Keep every revision of a cabin drawing readable, so a flight's passenger list can still show the cabin it was seated in after the cabin is redrawn.
- Distance and fuel on the activity page for any span, not only the current week, month and year.
- Read each ETOPS diversion airport's planning minima from the plan's printed ETOPS table, so the briefing could say whether the forecast meets them. SimBrief publishes the minima only as text.
- Show SIGMETs on the briefing map once a source publishes their areas as shapes. SimBrief describes them only in words, as bearings and distances from navaids.
- Something for returning to a city, such as a milestone postcard on a 10th landing. Each pilot's visit count per city is already recorded.
- Setup screens: three or four at most, and ticked beforehand where the Transponder can already tell, such as GSX being installed.
- MyPreflight Map:
  - Say when an airport's taxiway wingspan limits aren't known, so a taxiway without orange is never taken as wide enough.
  - Collect taxiway wingspan limits from the text of national AIPs with the AIP analyzer, starting with airports the A380 and 777 fly to, each reviewed by a person.
  - Draw the pilot's taxi route on it, such as P to GG, ending at the holding point in red.
  - Paint a displaced threshold with white arrows instead of yellow chevrons. On real runways chevrons mark pavement nobody may use, while an aircraft may taxi and take off on a displaced part.
  - Take de-icing pads that OpenStreetMap lacks, as at Warsaw, from the official airport charts.

### Business

- Licence: AGPL plus a registered trademark on the name.
- Check Stripe Tax or a merchant of record for EU VAT; offer Przelewy24 and BLIK for Polish users.
- A founding-member badge for early subscribers.

### Beta and marketing

- Hide tiny live-pilot counts during the beta.
- Beta metric: pilots flying a second flight within a week.
- Plausibility checks against cheating: no teleports, no impossible speeds, fuel must go down.
- OFP explainer posts as a marketing series.
- One release note per release, from which agents generate the in-app note, the changelog, the Discord post and social posts. Keep replies to people personal.
- If the Discord bot ever needs interaction, use buttons and slash commands, no AI (e.g. "I'm back, all good" on a monitoring alert).

# Screenshots

Which screens to capture for which feature, in what state.

Last reviewed: 2026-12-25

## Rules

- Use real-looking flights, never empty states: a long-haul flight with salmon in the hold, a full manifest with special-assistance passengers, a map with a long flown track.
- Capture on phone or tablet size where the feature lives there; the app is a second screen.
- Show both themes across a set; don't mix themes within one post.
- No real users' names or data in screenshots unless they agreed. The demo data (fake pilots, fake passengers) is safe.
- Never fake the UI or invent numbers. If the demo data makes a panel look broken, fix the data and let the app render it.
- Only **Live** features from `../../features/catalogue.md`.
- For the website's feature slots: component crops, not full views, rendered at 1920×1080 (a 960×540 stage at 2× scale), one file per theme.

## How to get there

Run the app with its demo data. Sign in as the demo pilot or the demo operations user.

Set-up for most shots: an imported SimBrief flight on a wide-body, long-haul sector (e.g. London Heathrow to New York JFK on an A350 or 777), with a cabin layout and hold variant assigned to the aircraft, and a preliminary loadsheet written so manifests exist.

The demo flights are dated January and June 2026. Captured on today's date, every time carries a date and the countdowns run to thousands of hours. Set the browser's clock to the flight's own day instead, and say so in the caption ("Seeded demo flights, shown on the day they fly").

The demo Pacific and North Atlantic tracks follow the real clock instead: whatever today is, every track of both systems, in both directions, is in force from a few hours ago until about half a day ahead. With the browser's clock moved to a demo flight's day, none of them is in force and the map shows no tracks, so capture them on today's clock.

## Release slides

The picture in a Discord release post shows the new part of the product, close up, beside the feature's name:

- The product, its version and its date run across the top, so it reads as a release. Then the feature's name, one sentence, and a real capture large enough to read in the channel without opening it.
- One slide per post is the norm. Add another only for a part of the feature the first can't show.
- Text is mid-sized: about 22 px for the name and 11 px for the sentence at the width Discord shows it.
- No drawn background and no before and after pair. Slides are pictures, not video.
- **A slide on a flat colour is only for the biggest releases, and Oskar is asked every time before one is made.** The colour comes from the feature, such as the red of a closed runway.
- Every slide says it's for flight simulation only. One that shows a demo flight says so, and one that shows a map credits OpenStreetMap.
- When a capture shows a value typed for the shot, the slide says so, and that nothing was submitted. Open dialogs and cancel; never move a demo flight on.

Why: on 25 December 2026 Oskar called the backgrounds pointless and the text too small, and picked the close-up out of three directions.

## Changelog entries

The website's changelog is where before and after are compared. It uses raw captures, not release slides:

- The same before and after pair, cropped to the part of the screen that changed, so a reader can switch between them in place. Both crops are the same region, at 2× scale.
- Both themes, one file each.
- A new screen with nothing before it shows only the after. A change with nothing to see gets no screenshot.
- Both are real captures: the previous release and the new one, against the same demo data, with the same clock, theme and viewport.
- Unlike the slides, an entry says nothing about demo data or the shifted clock. It notes only a value typed for the shot or a cancelled dialog.

## Shot list

| Feature | View | State to set up | Device | Theme |
| --- | --- | --- | --- | --- |
| Passengers card | Flight page, Briefing, Preflight | Wide-body after finish-boarding, with a few no-shows and a late joiner, so the final shows both kinds of change | Desktop | Light |
| Passenger manifest | Flight page, PIL | Seated wide-body, a few SSR passengers (infant, wheelchair, unaccompanied minor), a couple of no-shows after finish-boarding | Tablet | Light |
| Seat maps | Flight page, PIL (cabin drawing beside the list) | Layout whose geometry matches; premium cabins visible | Tablet | Dark |
| Cargo manifest | Flight page, Cargo | Belly cargo with a perishable shipment (salmon out of Keflavik, or tulips out of Amsterdam in season), containers in positions | Tablet | Light |
| Cold chain | Flight page, Briefing, Preflight loadsheet | A temperature-controlled shipment with a connection, so the risk reason reads in full | Phone | Dark |
| Cargo in the hold | Flight page, Cargo (hold drawing) | Containerised wide-body, some positions empty | Desktop | Light |
| NOTOC | Briefing, NOTOC side panel, and its downloaded PDF | At least one dangerous goods consignment, dry ice, a notifiable load and a special category passenger | Desktop | Light |
| Fuel ladder | Flight page, Briefing, Preflight | SimBrief fuel breakdown with an ETOPS or extra-fuel addition | Phone | Light |
| Loadsheet | Flight page, Briefing, Preflight | Preliminary and final both present | Tablet | Dark |
| OFP viewer | Flight page, Briefing, OFP | SimBrief OFP, first page visible | Tablet | Light |
| Runway analysis | Flight page, Briefing, Runway analysis | SimBrief flight | Tablet | Dark |
| Briefing by phase | Flight page, Briefing, Preflight | A long-haul flight over a North Atlantic track, checked in, with the departure airport's weather loaded | Desktop | Light |
| Flight progress | Flight page, Briefing (phase card: lifecycle track and next-step panel) | Boarding finished or taxiing out, automatic detection available | Phone | Dark |
| GSX switches | Account page, GSX section | Integration on, both drawings mid-loop | Phone | Dark |
| Automatic detection | Flight page, Activity log | After takeoff, with automatic off-block and takeoff shown in the timeline | Tablet | Light |
| Live map tracking | Flight page, Tracking | In cruise with the whole route fitted between the cards and the vertical profile, the plan's descent still ahead of the flown line | Tablet | Dark |
| Fix card | Flight page, Tracking | A planned oceanic route with the card open on an oceanic fix, so the FIR reads in full | Desktop | Dark |
| Actual fuel at fixes | Flight page, Tracking (fix card), and Briefing, Oceanic (position and fuel reports) | In cruise, fuel reported at a few fixes: one below the plan, one above it and one below the minimum | Desktop | Dark |
| Globe maps | Flight history, one flight, Documents (route) | A closed long-haul ETOPS flight with its filed route and ETP rings on the globe | Desktop | Dark |
| Live flight map | Live map | Public flights in every phase, listed by phase in the panel, with one flight pinned | Desktop | Dark |
| Public flight page | Public map, one flight | A public flight in cruise, scheduled vs actual off-block visible | Phone | Light |
| Flight history | Flight history, one flight | Closed long-haul flight with its full track | Tablet | Dark |
| Vertical profile | Flight history, one flight | A closed long-haul flight zoomed into its descent, a moment marked so the aircraft sits on the map and the reading shows a descent rate | Desktop | Light |
| Flight history list | Flight history | Ten or more closed flights across several continents, one pointed at so its line is indigo | Desktop | Dark |
| Gate, stand and runway | Flight page, Briefing, Preflight (Departure airport card) | Stand and runway assigned at a well-mapped airport (e.g. Frankfurt), weather loaded | Phone | Light |
| Picking a stand | Flight page, Briefing, Preflight, Change on the parking stand | A well-mapped airport (e.g. Frankfurt), a stand picked on the map | Desktop | Dark |
| Weather | Airport library, one airport (weather) | Airport monitored by an active flight; ATIS from SayIntentions | Phone | Dark |
| NOTAMs | Airport library, one airport (NOTAMs) | Airport from a recent import | Tablet | Light |
| Airport library | Airport library, one airport (parking positions) | A flagship-grade airport with terminals, stands and gates | Tablet | Dark |
| Pinned airport drawer | Any pilot page, a pinned airport's card opened from the bottom bar | A checked-in flight at a flagship-grade airport (e.g. Boston), its ATIS putting runways in use and the flight's runway assigned, so the chart shows green and orange runways | Desktop | Light |
| Emergencies and diversions | Flight page, Emergencies and diversions | A declared medical emergency with a diversion | Tablet | Light |
| Delays | Flight page, Delay report | Late off-block, minutes allocated to codes | Phone | Light |
| Statistics | Statistics | A pilot with months of flying: heatmap filled, type breakdown | Tablet | Dark |
| Postcards | Postcards page, and one postcard open and turned over | The demo pilot's collection with each city's real art, a city landed in more than once | Desktop | Light |
| Aircraft history | Aircraft history | Several airframes flown, real registrations | Phone | Light |
| Travel log | Travel log | Mix of flights and dead-head trips | Phone | Dark |
| Rotations | Rotations, one rotation | A ready rotation of three or four legs, the first one flown | Tablet | Light |
| Suggest a correction | Airport library, request-change form | A gate correction filled in | Phone | Light |
| Review queue | Data changes, one proposal (operations) | A stand proposal with current vs proposed geometry | Desktop | Dark |
| OpenStreetMap upgrade | Operations airport list, enrich review | An airport with added, updated and removed records | Desktop | Light |
| Discord briefing | A Discord DM (or the in-app sample) | Briefing with weather and the OFP attached | Desktop | Dark (Discord) |
| Discord rich presence | Discord profile | Flight in cruise, presence on | Desktop | Dark (Discord) |
| Transponder | Windows console | Signed in, `MODE C`, sim connected, Discord connected | Desktop | Console |
| Installable app | Home screen and splash on a phone | Installed PWA | Phone | Both |

## Not to capture yet

Partial and planned features (passport stamps, ETOPS briefing, oceanic tracks, planned route, technical logbook) wait until they're Live in the catalogue.

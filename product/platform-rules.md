# Platform rules

The rules the built platform follows outside the briefing: roles, the flight's states, automatic detection, delays, data review, Discord, accounts and collectibles.

Last reviewed: 2026-12-27

This file describes what is built. The decisions behind it live in `decisions.md`; where the two disagree, the decision wins and the gap is a bug or open work.

## Roles

Each account has exactly one role.

| Role | Does |
| --- | --- |
| Pilot | Imports their own SimBrief plans, checks in, boards, reports off-block, takeoff, arrival and on-block, accepts Operations' latest loadsheet as the final one or edits it, accepts or rejects a newer SimBrief plan for their flight until off-block, closes the flight, declares emergencies and diversions, files delay reports, proposes data corrections. |
| Operations | Dispatch. Creates and imports flights (including from SimBrief), releases each to the pilot who captains it and can give it to another until check-in, writes preliminary loadsheets and regenerates the passenger manifest until boarding finishes, accepts or rejects a newer SimBrief plan on the captain's behalf until off-block, manages operators, fleet, rotations, airports and cabin layouts, confirms aircraft that imports added, decides delays, reviews data proposals. |
| Admin | Creates and edits users, reviews data proposals. |

## Flight states

Created → Ready → Checked in → Boarding started → Boarding finished → Taxiing out → In cruise → Taxiing in → On block → Offboarding started → Offboarding finished → Closed

| Transition | Who | Notes |
| --- | --- | --- |
| Mark ready | Operations, or automatically when a pilot imports their own plan | Needs a preliminary loadsheet and a captain: the pilot Operations release the flight to, found by license ID or by the email address they sign in with. Only a pilot can captain a flight. Until check-in, Operations can give the flight to another pilot. A pilot's own import is released to them |
| Check in | The captain the flight was released to, or automatically when they import their own plan | Only the captain can check in; any other pilot who opens the flight sees whose it is. A flight released before captains were named has none, and waits until Operations assign one. Records the pilot's estimated off-block, takeoff, arrival and on-block times; acknowledges the preliminary NOTOC; starts weather monitoring; sends the Discord briefing. An import takes the estimated times from the plan. The departure stand can be set or changed until boarding starts; the arrival stand until on-block. With the GSX integration on, an empty stand is filled from the one GSX has the aircraft parked at; see `transponder.md`. |
| Start / finish boarding | Pilot, or GSX for the start | Finish-boarding marks the final loadsheet, the latest revision accepted as it stands or the pilot's edit of it as a new revision, and reconciles manifests |
| Off-block | Pilot or automatic | Automatic: first stored position above 3 kt while boarding is finished |
| Takeoff | Pilot or automatic | Automatic: first stored position outside the departure airport's boundary |
| Arrival | Pilot or automatic | Automatic: inside the destination boundary below 50 kt |
| On-block | Pilot | Not detected |
| Offboarding, close | Pilot, or GSX for starting and finishing offboarding | Close captures the actual fuel burn; blocked until any delay is settled and any emergency is resolved |

- Each automatic report happens at most once, only from its own state, and is flagged as automatic in the timeline. Detection needs an airport boundary; without one, the pilot reports manually.
- Starting boarding or offboarding, and finishing offboarding, records its source. It's **GSX** when GSX is behind the step, **override** when the pilot took the step themselves while their switches had GSX set to do it, and **manual** otherwise. GSX can only do what the pilot's switches allow. Steps from before this was recorded name no source; the pilot took all of them. The activity log shows the GSX and override sources under the step, saying whether it was started or finished. A manual step shows nothing extra, because it's the normal case.
- Every lifecycle event is stored and appears straight away on any open screen following the flight.
- In the app, the pilot confirms each of these steps in a dialog before it's sent: start boarding, the off-block, takeoff, arrival and on-block reports, and start and finish offboarding. The dialog names the phase the flight moves to and warns when automatic detection is already watching for that event. Check-in, finish-boarding and close open their own forms instead, with no second confirmation.
- A reported actual time is the moment the pilot confirms. There's no typed actual time; only predicted times are typed.
- While automatic detection is watching for off-block, takeoff or arrival, the app keeps the manual report behind a cog on the card, together with the conditions detection relies on. When detection is unavailable, both show straight away, because the pilot has to report by hand.
- While GSX is set to start boarding or offboarding, the app doesn't offer the button. It names the step, says GSX will report it, and keeps a manual start behind "Didn't work? Troubleshoot", together with a link to the GSX switches. GSX can fail to start the step and the app can't tell, so the pilot must always have a way forward.
- Cargo flights load and unload instead of boarding and offboarding. Their finished states read "Loading cargo finished" and "Unloading cargo finished".
- A flight is either a passenger flight or a cargo flight. A SimBrief plan with no passengers comes in as a cargo flight, and any other plan as a passenger flight. Operations can switch a flight between the two until it's marked ready. After that it's fixed, so a pilot's own import keeps what its plan said.
- Each airline is marked as carrying passengers, cargo or both, and Operations can change the mark at any time. An airline that carries both counts as each when airlines are filtered.
- The departure runway can be changed until takeoff, on Taxi out too, and the arrival runway until arrival. The stands follow the check-in row above. A diverting flight can't change its arrival stand or runway.

## Pilot imports

- A pilot imports the latest plan in their own SimBrief account from the dashboard, while they have no flight in progress and nothing is scheduled for them. Before importing they see that plan line by line: the callsign, the airports as IATA codes with their cities, the scheduled off-block and on-block with the block time between them, and the aircraft with its picture, so they can tell it's the one they just made.
- The import builds the flight and its briefing the same way an Operations import does, marks it ready and checks the pilot in with the plan's estimated times. The flight is theirs from the start, so it never shows up as another pilot's next flight.
- A pilot with a flight in progress can't import another; they close or cancel it first.
- When the plan carries more passengers than the aircraft's cabin layout seats, the preview says so with both numbers. The pilot rejects the plan, to plan it again in SimBrief, or accepts it with the passenger list stopping at the seats and the weights as planned ([loadsheet rules](briefing-content.md#loadsheets)). A pilot who turned on SimBrief pax validation on their account page cannot import the plan at all: the dialog says so, gives both numbers and links to the setting, and the plan has to be edited in SimBrief first. Operations importing such a plan get the same choice and have no setting to refuse it.
- An Operations import is unchanged: the flight waits as created until Operations release it to its captain, who alone can then check in.

## Cancelling a flight

- The captain or Operations can cancel a flight from check-in until landing. After landing the flight is closed instead. Admins can read why a flight was cancelled but can't cancel one.
- A reason is required: Simulator crashed or froze, Wrong plan imported, Plan needs changes, Change of plans, Weather, Aircraft problem, Problem with MyPreflight or the Transponder, Just trying MyPreflight out, or Other. A note is optional, up to 280 characters, and required for Other.
- The reason and the note are private: only the captain, Operations and admins see them. Neither appears in Discord messages or on public pages; the public flight page shows only Cancelled.
- In the air, the dialog offers Report diversion instead, for a flight that will land somewhere else.
- A flight Operations planned, such as a rotation leg, asks what happens to it:
  - Fly it again: a copy of the flight goes back to Ready with the same plan and preliminary loadsheet, released to the same captain, who can check in to it again; Operations can give it to another pilot first. The cancelled attempt stays in Operations' finished flights with its reason, and a rotation stays at that leg.
  - Drop it: the flight ends as Cancelled, and a rotation moves on to its next leg. Flying that leg from somewhere else means repositioning as usual.
- A pilot's own import has no such choice. They import the plan again instead.
- Cancelling undoes what the flight held: the pilot's current flight, the aircraft's state, the Discord presence, an unsettled delay and any open emergency. A flight that had left the stand keeps its path. Any repositioning to the departure airport stays, since that move happened.
- Cancelled flights show in Operations' finished flights, marked Cancelled, with the reason for those who may see it. The pilot's flight history leaves them out. Recent flights on the dashboard and the activity figures count only closed flights.
- The platform cancels and closes flights left behind, as `flight-lifecycle.md` describes. Its reasons, "Not boarded within 24 hours" and "Left unfinished", show like any other but are never offered to a pilot or to Operations. A planned flight it cancels before boarding is flown again, so it can still be flown.

## Tracking

- The ADS-B receiver holds live positions. The platform follows every flight from check-in to on-block, saves each flight's path and notes the first live position exactly once.
- The app shows live positions only after that first one.
- Visibility modes as built:

  | Mode | Anonymous visitor |
  | --- | --- |
  | Public | Sees the flight, its path, and finds it on the live map |
  | Private | Sees the flight by link, but not its path |
  | Disabled | Sees nothing |

  New flights default to Private. Operations change the mode.

- The live map shows every Public flight from check-in until on-block, once its first live position has arrived. A flight the receiver hasn't heard from for 10 minutes drops off, so a Transponder that has gone quiet doesn't leave an aircraft frozen on the map. Private and Disabled flights never appear, nor do Transponder positions with no MyPreflight flight behind them.
- The live map's panel lists the flights in view in four phases, in lifecycle order: At the gate (check-in until off-block), Taxiing out (until takeoff), In the air (until landing) and Taxiing in (until on-block). Each row and each label on the map carries the airline's tail fin, or its code when we have no fin. With more than 80 flights in view the panel shows instead how many are in each phase, the busiest airports and the airlines in view, and the map drops the labels; it goes back to the list at 60 or fewer.
- While nobody is on a public flight, the live map's panel lists the latest arrivals: the 8 Public flights that came on block last and showed a live position on the way, latest first, each with when it came on block in UTC and a way to its flight page. A diverted flight shows the airport it came on block at. A flight its pilot hides leaves the list.
- A flight picked on the live map stays pinned at the top of the panel, with its aircraft's drawing, altitude, ground speed and track and a way to track it, and stays labelled on the map at any zoom. The map draws the path it has flown so far, up to the aircraft. If it leaves the map, the panel says so, and if its pilot hides it, the panel says it is no longer shared. The search finds a flight by its number, airline, airport or flight ID, and an airport by its code, name or city.
- Every airport we hold is on the live map, gathered into numbered clusters when zoomed out; picking a cluster zooms in on it. Zoomed in, each airport in view shows its outline. Picking an airport shows its codes, name, city, country and local time, and how many live flights are leaving it and heading for it: each of them when there are four or fewer, otherwise a button that lists them. Only when asked for is the airport drawn as [MyPreflight Map](mypreflight-map.md); the map then frames it under its card, and it stays drawn until hidden, even once the card is closed.
- The live map and the public flight page show a flight's live position and track only as its visibility allows.

- The pilot's flight page follows the flight in seven views, in the order a crew lives them, each with its own link (December 2026):

  | View | Now, from | What it is for |
  | --- | --- | --- |
  | Preflight | check-in | The briefing: departure airport, weather, NOTAMs, load, crew and fuel |
  | Taxi out | off-block | The airport map with the pilot's own aircraft on it, the departure runway and the airport's NOTAMs |
  | In cruise | takeoff | The map of the route, the landing and top of descent, the next waypoints, fuel and the nearest airports |
  | Oceanic | 30 minutes before the oceanic entry, until the exit | The track or the random route, the entry time and the ETOPS plan. Only on a flight that crosses an ocean |
  | Approach | the planned top of descent | The arrival briefing: top of descent, arrival, approach, runway, weather and NOTAMs. It has no map: a pilot who wants one opens Taxi in |
  | Taxi in | landing | The airport map with the aircraft on it, the arrival stand and what is closed, then deboarding and closing the flight |
  | Flight debrief | the flight is closed | How the takeoff and the landing went |

- **The page moves on with the flight,** once for each step. A pilot who goes back to an earlier view, or opens a later one, isn't pulled away. When the next step comes while the pilot is using the screen, meaning they touched it in the last 8 seconds, the page doesn't move: a small bar offers the next view instead. A general link to the flight opens the view the flight is in. Older links still work and lead to the view or document that holds their content now.
- **At takeoff the change is one movement:** the map pulls back from the airport, the airport's drawing fades and the cards change.
- **Taxi in stays until the flight is closed,** through on-block and deboarding, because the pilot still has work there.
- **The oceanic entry time is always in sight.** The top bar shows it with its countdown from preflight until the crossing is over, on every view. It starts from the flight plan, and the pilot can set their own, which moves the rest of the crossing with it. The pilot's own time stays on the device they set it on. It goes once the flight diverts or lands.
- The flight's vertical profile is closed until the pilot asks for it, with a button on the map of In cruise and Oceanic, and opens as a window over the map. No other view offers it during the flight. It shows the plan's altitude from the expected takeoff, and the recorded altitude and ground speed over it as they arrive. With nothing pointed at, the latest altitude, ground speed, track and vertical rate sit beside it; pointing at a moment moves the aircraft on the map there.
- The cards stand to the right of the map, never on it, and fold away when the pilot wants the whole map. The page remembers it.
- Long documents open in a side panel over any view, each with its own link, and Back closes it. The nav log, OFP, runway analysis, NOTOC and PIL open from the phase's heading. From tablet width up, the flight's side menu panel lists every document: the plan's, then what is on board (the crew list, the PIL, cargo and fuel), then the timesheet, activity log, delay report and, once there is one, the emergencies and diversions, and, for the captain, ends in Cancel flight. A bar under every view holds the pilot's pinned airports beside Declare emergency, which works from off-block to on-block, and Report diversion, from off-block until landing. On a cargo flight the PIL's place reads Supernumeraries and stays greyed out, since a freighter has no passenger list. On a phone the documents and the three actions end the page.
- When a flight becomes the pilot's current one, its airports are pinned for them once, in the order departure, destination, alternates, ETOPS airports. An airport the pilot unpins stays unpinned for that flight. Once the flight closes or is cancelled, the airports pinned for it are unpinned again, so the bar starts the next flight with only the pilot's own pins and that flight's airports. An airport the pilot pinned themselves, before or during the flight, stays.

## Flight times

- A flight's timesheet holds up to four sets of off-block, takeoff, arrival and on-block times:

  | Set | Source |
  | --- | --- |
  | Scheduled | The plan, from Operations or the SimBrief import |
  | Estimated | The pilot, at check-in |
  | Predicted | The pilot, from the FMC or ATC, from check-in until on-block; each time is frozen once its actual event is reported |
  | Actual | The lifecycle reports, manual or automatic |

- Wherever the app shows an event's time it takes the first that exists: actual, predicted, estimated, scheduled. Countdowns run to that same time, so a page never shows two different arrival times.
- The pilot enters predicted times with the button on the Predicted timesheet card, in the flight's timesheet. The form shows only the events not reported yet, filled with the current times, and saves only the times the pilot changes. Times must stay in order, so an arrival later than on-block needs the on-block moved too.
- Scheduled and estimated times carry distinct icons (a calendar for scheduled, a timer for estimated), each with a tooltip and a screen-reader label.

## Delays

- A departure delay is raised automatically when actual off-block is 3 or more minutes after scheduled.
- The pilot allocates the minutes across delay reports with three-letter reason codes (e.g. `AMZ` for an ATC start-up delay, `ESR` for an engineering system reset). Operations accept or reject each report.
- Reports nobody decides are auto-approved after 20 to 40 minutes, fixed per request, for up to 24 hours.
- The pilot can't close the flight until the delay is settled.

## Emergencies and diversions

- The pilot declares, updates and resolves emergencies. The declaration counts souls on board from the flight's loadsheet and fills dangerous goods from the cargo manifest.
- The pilot or operations report and update a diversion.

## Aircraft and pilot continuity

- Every aircraft and every pilot has a last-known airport.
- When a flight departs from somewhere else, an automatic dead-head reposition is recorded at check-in, with its distance. Operations can also record an aircraft reposition by hand, and pilots their own travel.
- When a flight is planned, closed, cancelled or deleted, its aircraft takes the state all its flights give it: in the air first, then checked in, then Planned, and Idle when none of these applies. So planning a flight doesn't change an aircraft that is flying another, and one whose flight is closed or cancelled stays Planned while another is planned on it.
- No points are attached yet.

## Rotations

- Operations plan a pilot's chain of sectors ahead of the flights: Draft → Ready → In progress → Finished, or Canceled from Ready.
- Legs are ordered by off-block time and must connect when the rotation is marked ready: at least two legs, each leaving from where the last one arrived and not before it reached the stand.
- Until it's ready, Operations can rename the rotation, give it to another pilot, add, change and remove legs, or delete it. Once it's ready, its legs and their airports are fixed; a leg whose flight hasn't checked in can still be retimed, as long as the legs still connect.
- Once the rotation is ready, Operations attach to each leg the flight that flies it: one with the leg's flight number and airports and the rotation's airline, and, once it's released, released to the rotation's pilot. Times aren't compared, and attaching or detaching never changes the flight itself. Releasing a leg's flight starts with the rotation's pilot as its captain. A flight attached before it's released and then released to someone else isn't caught, because a flight doesn't know its rotation. A flight can be taken off its leg until the pilot checks in.
- A rotation starts on the first check-in and finishes when its last leg is closed or cancelled. A leg flown again after a cancellation puts the rotation back to Ready while no leg is done yet. Pilots see their released rotations read-only.
  - The pilot's Rotations page leads with each ready or in-progress rotation, the one in progress first, then the earliest to start. Each is shown on a timeline in UTC: every leg as a bar from off-block to on-block, the ground time at each station between, and a line at the time now while a leg is still to fly. Under it come legs flown, block time, first off-block to last on-block, and the next block event with its route and the time left. Finished and cancelled rotations follow as a record, latest first, with their count and total block time.
  - A leg already flown shows its actual off- and on-block and the path flown, taken from the pilot's flight history; the leg of the pilot's current flight shows its timesheet; every other leg shows the schedule. A time that isn't actual is marked Est. or Sched., and carries a date when it isn't today in UTC. A flown leg the history doesn't hold, or the whole page when the history can't be loaded, falls back to the schedule and says so.
  - One rotation's page adds each leg's times against the schedule and how early or late it came on block ("+9 min late", "3 min early" or "On time"), whether the next leg's flight plan is ready, and the route on a globe: the path flown where it was recorded, the great circle otherwise. Pointing at a leg on the timeline, in the list or on the globe picks it out in all three.
  - Every leg of a cancelled rotation not yet flown reads as cancelled, and the page says why the rotation was cancelled, by whom and when.

## Pilot dashboard

- **Current flight:** while a flight is current, the top of the dashboard is the flight, the Current location card's sibling: the airline's fin and the flight number, the cities and the airports' names, and the registration. Three figures follow: the reference block time with any delay, the distance and the block time against the schedule. The reference is off-block until off-block, then on-block. The distance is the great circle before departure and the distance flown after arrival; in the air it is the distance flown, up to the live position, with how far is left, and without a position it shows the great circle and never guesses where the aircraft is. Below come the flight's phase with the time to the next block event, the lifecycle stages with their times, the pilot's next step and Manage, which opens the flight. A time that isn't actual is marked Est. or Sched., and carries a date when it isn't today in UTC. A missed event says how late it is ("Off-block overdue: 41m", or "overdue since 01JAN 2025" after a day). A globe beside it frames the whole route: planned before off-block; in the air flown up to the aircraft at its latest position and planned on to the destination; flown once on block. On the ground it can dive to the aircraft at its stand, or to the airport when there is no stand, and it replays the flight. Clicking the globe opens the flight at the view it is in. On a phone the globe is a small orb in the card's corner that only opens the flight, which covers what its buttons did, and on a 6.1-inch phone or larger Manage is on the first screen.
- **Current location:** between flights, the top of the dashboard is the airport the pilot is at: its code, name and city, the local time, a running time on the ground, the stand and the aircraft parked on it, and how the pilot got there ("Arrived from FRA on DLH400 · 3,350 nm", or "Moved from" after a dead-head). A globe rises out of the top of the card, replays that last arrival along the path flown, or along its great circle when no path was recorded, as after a travel, and settles on the airport; it can dive to the aircraft at its stand and replay the arrival again. The card also logs a new travel and opens the airport in the Airports library. Without a flight or travel to the airport, the globe simply rests on it. On a phone the globe is a small orb in the card's corner and the local time is a figure beside the time on the ground, which counts hours and minutes; tapping the orb opens the globe larger with its buttons, the airport and the arrival.
- **Current rotation:** while a rotation is ready or in progress, a card shows its legs in order, marking those flown, the current one and those to come. The rotation in progress comes first, otherwise the one starting soonest. Each leg's flight number opens its flight, and the card opens the whole itinerary.
- **Next scheduled flight:** the pilot's earliest ready flight by scheduled off-block that Operations released to them, in a rotation or not, leaving out the current flight. With none, and no flight in progress, the card offers the SimBrief import, or asks for a SimBrief ID first. Ready flights released to other pilots, or to nobody yet, don't show.
- **Recent flights:** the last three flights the pilot closed, latest actual on-block first, each with its airline, flight number, airports and the day it was flown, and each opening its flight history. Until the first one closes, the card is left out and the next flight card widens into its place.
- **Your activity:** lifetime block time to the minute, how many whole days it adds up to and the date of the first flight, then the flights, fuel burned, airports and countries. The distance flown travels from the Earth to the Moon and back, one round trip being 415,119 nm: how many times around the Earth it is, how far into the trip, and how far is left. The last 7 days, in UTC, show each flight the pilot has closed as a bar from off-block to on-block with its block time, flight number and route, the airport the pilot waited at between flights, and now; each flight opens its flight history. The current flight is there at every stage from check-in: at its expected times before off-block, never earlier than now, flown up to now and expected on to on-block while under way, and flown once on block. One leaving after midnight UTC is named at the end of the week. It opens the flight's tracking page. The week's block time and flight count take it in from on-block, as the totals do, and say it is in progress before that. A pilot who hasn't flown yet reads zeros and that the count starts with the first flight.
- **Postcards:** the pilot's latest postcards stand in a stack, newest in front. When postcards are waiting, one waits sealed in an envelope on top of the stack, with how many, the city when it is the pilot's first visit or up to three cities otherwise, and a button that opens them; the envelope opens them too. Otherwise the card reads the most recent city, how many the pilot holds out of every postcard in existence and how many cities are left. A pilot with none reads that the cities they reach send them one.
- On a phone the cards come in the order a pilot needs them between flights: Current location while travelling, Next scheduled flight, the rotation, Postcards, then Recent flights, and Your activity last.
- A card that fails to load says so and asks for a reload. It never falls back to an empty state.
- **Bottom navigation (phones):** a pilot's middle tab is about flying. While a flight is current it is Tracking and opens that flight. Between flights it is Next flight and opens the next scheduled flight, the one the dashboard card shows. With neither it reads No flight and leads nowhere.

## Airport data

- Operations create an airport from its IATA code alone. Its codes, name, city, country, time zone and position come from SkyLink, and its runways, terminals, stands, gates and boundary from OpenStreetMap, taken as they come: unreviewed, at the lowest data-quality grade, and with nothing removed. The airport exists at once and OpenStreetMap is read in the background, because a read can take minutes; its page says the import is running and fills in when it lands. An airport SkyLink doesn't know is entered by hand.
- Airports a SimBrief import mentions but we don't hold are created automatically, at the lowest data-quality grade, and wait for the same background import, one airport at a time, so a slow OpenStreetMap never holds up a flight. Once the departure or destination has its runways, every flight planned through it gets the runway its plan names, unless boarding has finished or someone already picked one.
- When OpenStreetMap can't be reached, the import tries again about five minutes later, three tries in all. An airport OpenStreetMap doesn't hold, or holds more of than one read returns, stops at once. Operations see on the airport list and on the airport's page that an import waits, is retrying or failed, and why. An OpenStreetMap upgrade they review and apply, and that changes at least one record, clears a failure.
- Operations upgrade an airport from OpenStreetMap: they pull a proposal, review one change per record, and apply only what they select. A removed record is deleted only when selected. The read runs in the background and carries on with the dialog closed: it can take a few minutes, and while OpenStreetMap can't be reached it is read up to three times in all. A pull is held for an hour, so reopening the dialog in that time goes straight to its review.
- The same pull brings the ground detail [MyPreflight Map](mypreflight-map.md) draws (taxiways, holding points, aprons and the rest). In the review it is one change for the whole airport, already selected, and it replaces what was stored, except that an element moved by hand stays where it was put. When only the ground detail can't be read, the rest can still be applied. Applying the ground detail alone neither grades the airport Flagship nor clears a failed import.
- A runway's position is the start of its pavement, and a displaced threshold is the distance from there to where landings begin. OpenStreetMap's displaced thresholds are proposed like any other runway change.
- A runway OpenStreetMap has no width for is imported all the same, without one, and Operations can fill it in. A length OpenStreetMap doesn't have is measured along the runway it draws. Neither gap ever replaces a width or length we already hold.
- What enrichment never overwrites:
  - A runway's magnetic heading and lighting.
  - A curated value, when OpenStreetMap reports an unknown surface, a remote stand, no displaced threshold or no gate-to-stand link.
  - A terminal's name, taxi time, operators and notes; these are written only when the terminal is created.
- Operations see the history of an airport's data on its page, before the runways: every edit, accepted proposal and import, latest first, with who made it, what it changed and, for an import, the version of the importer that read OpenStreetMap. An import that failed or found nothing new is listed too. A removed record stays in the history under its name. The history starts in December 2026; earlier changes aren't in it, and neither are weather and NOTAMs.
- An airport carries one date for its data, the last time anything in it changed. An import that changed nothing doesn't move it.
- Grades are Low, High and Flagship. The grade is an editorial call by Operations, never worked out from the data an airport holds. The one exception: an OpenStreetMap upgrade that Operations review and apply, and that changes at least one record, grades the airport Flagship. Operations can change the grade again afterwards. The background import of a new airport and an accepted correction leave the grade as it was.
- An airport has a type that says how significant it is: **international hub**, **commercial**, **local** or **business** (used mostly by business jets). The type says nothing about how complete the airport's data is, and the grade says nothing about how much the airport matters. As a guide, a hub has 20 million passengers a year or more and flights to 30 or more countries, a commercial airport 1 million passengers or more, and a local one fewer. Operations decide, and can set a type that the numbers alone wouldn't give. They set it in the airport's details, where it can also be left unset.
- An airport can hold its passengers a year, always with the year and the source, so both can be shown beside the number. Without a published count there is none; it is never estimated. Operations enter the three together, or none of them, in the airport's details. A count covers passengers arriving and departing, so a source that counts boardings only, as the FAA does, is entered doubled. A new airport starts without a type and without a count, and a change to either is in the airport's history.
- The first types were filled in for every airport in December 2026, with a count wherever we found one we trust for a full year. About 80 airports have none. A count that no longer describes the airport, such as one from before its airline flights ended, is left out. The types and counts filled in this way aren't in the airports' history and didn't move the date of their data.
- Operations' airport list opens on the Low-grade airports, which is the enrichment backlog, and shows how many airports hold each grade. Starting a search looks through every airport whatever grade was picked, so an airport is never hidden because it's already done. A grade picked during the search narrows it again.

## Data change proposals

- Pilots propose corrections to airports, parking stands, gates, terminals and runways. Operations and admins review every kind in **one queue**, seeing current and proposed values side by side.
- A decision covers the whole proposal. The last write wins, and accepting keeps the overwritten values.
- Pilots follow and withdraw their own proposals. Several may be pending for the same record.
- A rejection always carries the reviewer's reason, and the pilot sees it on their own list of proposals.
- Proposals also come from GSX, through the pilot's Transponder, while the aircraft stands parked: at the departure stand until off-block, at the destination from on-block until the flight is closed, never at a diverted flight's destination. Each is marked as coming from GSX. It covers the stand GSX names, even when the flight has another.
- From GSX come the largest wingspan the stand takes, whether it has a jetway, whether it has hydrant fuel, and the aircraft's position when the stand has none or it's more than 100 m away. Only what GSX states is read. A note that a stand lacks something, such as no stairs, says nothing.
- A GSX wingspan comes from the scenery or a GSX profile, not the real stand, and the position is the aircraft's, tens of metres from the stop mark on a heavy. That's why GSX only ever proposes.
- GSX proposes each value of a stand at most once, whatever was decided, so a rejected value doesn't come back. A value equal to the stand's own is left out, and nothing is filed when nothing is left.
- A GSX proposal has no requester. Nobody can withdraw it, and it never counts for or against a pilot.

## Discord

| When | Message | Where |
| --- | --- | --- |
| Check-in | Flight briefing | DM to the captain |
| Boarding starts | Preliminary loadsheet | DM to the captain |
| Boarding starts | Announcement | Community server |
| Boarding finishes | Final loadsheet | DM to the captain |
| Delay raised | Request to allocate it | DM to the captain |
| Operations approve the allocation | Confirmation | DM to the captain |
| On-block | Announcement | Community server |

- Messages go to the captain, the pilot who checked in, never to whoever triggered them. A flight nobody checked in for sends no DMs.
- Each DM type has its own switch, all on by default; the two delay messages share one switch.
- The preliminary loadsheet goes out once, when boarding starts. A revision Operations issue after that isn't sent again.
- Every message links into the app. The briefing and both loadsheets open the flight's Preflight view, both delay messages open its delay report, and the community announcements open the flight on the public map.
- **Rich presence** shows the current flight as the pilot's Discord activity through the Transponder. It's off by default, because it publishes what the pilot is doing.
- The Transponder copies the presence MyPreflight writes onto Discord word for word, every 15 seconds, whether or not the sim is running. It clears it when there's nothing to show: the flight is closed, the pilot turns presence off or signs out, or the Transponder is closed. If MyPreflight can't be reached, the last presence stays.
- DMs only reach pilots who share the server with the bot. Linking can join the server in the same step. The account page shows membership, or "unknown" when it can't be established.
- We keep no ongoing access to a pilot's Discord account.
- Discord is for pilots only. Operations and admin accounts can't link Discord, sign in with it or change its switches.

## Accounts and sign-in

- Admins create accounts. There is no public sign-up today.
- Sign-in: email and password, or Google or Discord **once linked** to an existing account. Only a pilot account can be linked to Discord. Third-party sign-in never creates an account and matches users by their Google or Discord account only, never by email.
- Linking and unlinking Google or Discord never leaves an account without a way in.
- The Transponder signs in only through the browser, approved by the pilot, and only to a pilot account. See `transponder.md`.
- MyPreflight Maps signs in through the app, with any account, and then stays signed in on its own. See `accounts-and-privacy.md`.
- Pilots see where they're signed in, every browser, MyPreflight Maps and every Transponder, on their account page and can sign any of them out. A browser and MyPreflight Maps stay signed in for 7 days from their last use, a Transponder for 90.
- Changing the password, asking for an email change and unlinking Google or Discord all ask for the current password. A new password, whether changed, reset or set for the first time, needs at least 12 characters, with an uppercase letter, a lowercase letter, a number and a symbol, and a changed one must differ from the current one.
- Passwords: changing proves the current one, signs out every other session and cancels an email change that is still waiting. A reset link is single-use, expires in one hour and is never re-sent within five minutes. The reset form never reveals whether an address has an account.
- Email change: the new address must be confirmed within 24 hours through a link that works once; the old address is told; confirming signs out every session. Only the account's owner can change its address; an admin who created the account can't. A second request within five minutes sends no new link and keeps the address already waiting for confirmation; the account page says so.
- Email is sent only for password reset and email change, in plain text. Flight messages go through Discord.
- A SimBrief user ID is checked with SimBrief before it's saved, and an ID SimBrief doesn't know is refused. If SimBrief can't be reached, the ID is saved unchecked, so an outage never blocks the change.

## Statistics and collectibles

- Statistics are recomputed from completed flights, never incremented, and count only the operating pilot. They cover lifetime totals, personal records, per type, airport and country, calendar periods in UTC (weeks run Monday to Sunday) and a flying-days heatmap.
- The statistics page compares a week, month, year or custom span with the span before it. It charts block time across the span, and gives flights and air time with their change. Distance and fuel are given only for the current week, month and year; any other span, a custom one included, says so instead of showing a figure. Against a thin earlier span, a change reads as a plain difference rather than a percentage. Before the pilot's first flight it says there's no earlier data. It also lists the airports and aircraft types flown for the first time in that span.
- **Passport:** one stamp per arrival in a country; a diversion stamps where the aircraft landed.
- **Aircraft history:** every aircraft a pilot captained, recorded at check-in, so an aircraft whose only flight is still under way is already there; cancelling the flight takes it out again.
  - Each airframe appears once, however often it was flown, grouped by airline, the airline flown most recently first and the latest check-in first within it. An airframe sits under the airline of the latest flight on it.
  - Each airframe shows its registration, type and livery, the routes flown with it, how many flights, the block time of the flights that reached on-block, and the days it was first and last flown off-block.
  - Each airframe says where it is now: still where the pilot left it, moved since (with where and when the pilot left it), still with the pilot on a flight under way, or not recorded. Where the pilot left it is where the last flight landed, the diversion airport when it diverted.
  - A search finds registrations, types, liveries, airlines, flight numbers and airports, and a chip filters to one airline; both are kept in the page's address.
  - An airframe's page shows the same facts with every flight on it, each opening the flight, and the routes on a globe, then its specifications (with its ETOPS threshold and home base) and its hold. It shows no technical status, which waits for the technical logbook.
- **Postcards:** one AI-generated image per city, earned by the captain the first time they land there; a diversion earns the city where the aircraft landed. A city's postcard is drawn when the first flight to it is planned, whether a pilot imported it or Operations created it; a city that is only a departure or an alternate gets none. A diversion to a city without a postcard has it drawn then. Every pilot who reaches a city gets the same postcard. A postcard belongs to the pilot once earned: it can't be deleted while anyone holds it, so a collection never loses one silently.
  - A pilot sees only postcards whose art is drawn. One still being drawn, or whose drawing failed, is neither shown nor counted, and it arrives later like a new one.
  - Each new postcard is shown once, one after another: it comes out of its envelope, is postmarked with the city and the day it was earned, and turns over to its art. Adding it to the collection files it in front of the stack and opens the next. It counts as seen once it has been on screen, so closing early leaves the rest waiting.
  - The collection leads with the latest postcard and how many cities the pilot holds out of every one that has a postcard. It shows every postcard newest first or by country, and a search finds any city or country the pilot holds one from. A postcard opens larger and turns over to its back. Cities the pilot hasn't reached are counted but never named.
  - A postcard's back says where the pilot first landed in the city and on which flight, and how many times they have come on block there as captain since it was earned, the first time included. It carries a postmark for each landing there, with the city, the airport's ICAO code and the day: the one that earned it on the stamp, and the later ones over the address side, the latest on top. A city landed in more than eight times shows the first landing and the seven latest, and the count still includes them all. The envelope strikes only the postmark that earned it.
  - Operations see every postcard, with how many pilots hold it. Their review opens on the postcards whose art failed or is still being drawn, and says why a drawing failed. Drawing the missing art retries failed drawings and draws any city with a planned flight that has none; it never draws a city no flight was planned to. A redraw replaces the art every holder already has, without showing it to them again.
- **Cities:** a city is one per name within a country, as the airport data names it. Airports in the same city share its postcard; a city of the same name in another country is a different city. Grouping follows the airport data, not a curated list of metropolitan areas, so an airport the data places in a neighbouring town counts as that town. When Operations correct an airport's city and no other airport is in it, the city itself is renamed: its holders keep the postcard and the art, if the city has any, is redrawn under the new name.

# Product decisions

Current product decisions, grouped by area, with the reason and Oskar's examples. Everything here is decided unless marked **Open:**.

Last reviewed: 2026-12-28

## SimBrief import and briefing

- Import pulls essentially every field the SimBrief API offers; not all are used yet. The OFP can be previewed in the app.
- From SimBrief we take passenger count, payload, cargo weights, scheduled times, departure runway and registration. Everything else is generated on the platform: names, infants, PNR records, cargo contents.
- Fuel is shown in tonnes **and** in minutes, far more clearly than SimBrief shows it.
- SimBrief registrations are user-entered and not checked against the aircraft type, so they can't be trusted on their own.
- An imported plan with more passengers than the aircraft's seat map is never taken in silently. SimBrief plans against a generic cabin, while the seat map is the airline's real configuration, so the two can disagree. Whoever imports the plan chooses: reject it and plan again in SimBrief, or accept it. Accepted, the passenger list stops at the seats while every weight stays as SimBrief planned it, so the pilot flies the plan loaded in the sim, even though no airline would board it. Pilots who never want such a plan can refuse them in their settings; Operations always choose.
- A pilot who plans again in SimBrief gets the newer plan offered as a new F-PLN revision, and the captain or Operations accept or reject it. Nothing changes until someone accepts: a plan the crew briefed must not move under them. Accepting applies exactly the plan that was offered, never a later one fetched at that moment.
- A newer plan is the same flight only with the same departure, destination, aircraft type, registration and airline, leaving within six hours of the scheduled off-block. The flight number, the callsign and the passenger count may change; anything else is another flight and is never offered.
- Accepting a newer plan moves the estimated times and keeps the schedule, so the delay against the schedule stays visible. Every change it makes is credited to SimBrief, with its release, so the activity log shows where it came from.
- Until boarding finishes, a newer plan replaces the load too, Operations' edits included. After boarding finishes, until off-block, only the plan applies: the load is already aboard.
- The passenger list is drawn again only when the passengers change, and the cargo manifest and NOTOC only when the load changes, for a newer plan and for Operations' edits alike. A briefed manifest should not churn when only the fuel moves.

- The ETOPS briefing shows each diversion airport's forecast and the window it must be usable for, but never judges it usable. SimBrief prints the planning minima only in the plan's text, so a forecast shown as approval would give false confidence.
- The ETOPS plan, the North Atlantic tracks and the planned route are frozen at import, and change only when the flight accepts a newer SimBrief plan. Tracks are reissued through the night, and a crew comparing the briefing with today's picture needs it to still say what the flight was planned against.
- A flight that follows a track's waypoints without being cleared on the track is never shown as on the track. The route it follows and the clearance it holds are different things.

## Dispatch

- Operations release every flight they plan to one captain, and only that pilot can check in. Until December 2026 any pilot could take a released flight; Oskar: "right now any pilot can catch it, and I want to change it". Operations find the captain by license ID or by the email address they sign in with, and only a pilot can captain a flight.
- Operations can give a flight to another pilot until it's checked in. After that the captain is fixed.
- A flight released before captains were named has none, and nobody can check in to it until Operations assign one. Nothing picks a captain for it.
- A released flight is attached to a rotation leg only when its captain is the rotation's pilot. A flight attached before it's released and then released to someone else isn't caught, because flights don't know their rotations.
- A pilot's next scheduled flight is the earliest flight released to them, in a rotation or not.

## Passengers and cargo

- Passenger manifests are realistic and generated: fake names, PNRs, infants, passengers with reduced mobility or wheelchair assistance, hearing impairments, unaccompanied minors. Names are fake, so no personal data is involved.
- Cargo is generated deterministically from the origin's context, never at random: tulips from Amsterdam, salmon from Keflavik, iPhones and other electronics from manufacturing hubs. Cargo means freight under the belly, distinct from passenger baggage.
- Loads follow the airline: cargo airlines carry cargo only; passenger airlines carry passengers plus cargo according to their schema.
- No weight and balance. Loads are given as weights per compartment, with no trim, index or %MAC, because the data to do it properly isn't available, and an approximation is worse than none.
- Seat maps come from AeroLOPA, with exact layouts for about 80% of the most popular airlines, seats mapped to business and economy classes.
  - Fallback order: parent or similar airline layout (e.g. Lufthansa City uses the Lufthansa A321), then a generic type layout, with a notice that it's a close match, not exact.
  - Capacity follows the airline's real configuration: a Ryanair 737 MAX 8 carries more passengers than a LOT one.
  - **An imported flight always has passengers** (December 2026, not built yet, needed before launch). Today an aircraft without a cabin layout has an empty passenger list until someone assigns one. The aircraft type from SimBrief will find the layout by itself. An airline can have several for one type, as Finnair does for the A350: when we can't tell which, we take one, such as the first, and it just works.
  - The product doesn't depend on AeroLOPA's drawings. They look good, but without them we would draw a plain cabin ourselves.
- GSX's boarding, deboarding and cargo figures are shown as GSX counts them, even when they disagree with our manifests. GSX takes passengers from SimBrief and simulates its own cargo and ULDs. The disagreement is accepted: the figures are only for display, and pilots are expected to understand it.
- On the pilot's own computer the flight page reads GSX's counts from the Transponder directly; anywhere else it shows what reached MyPreflight.
- GSX fills a flight's stand only while it's empty, and only when exactly one stand matches the name GSX gives. A stand a person entered always wins.
- What GSX says about a stand is only ever a proposal for Operations, marked as coming from GSX, never written straight in. GSX's stand data comes from the scenery and GSX profiles, not the real airport.
- No warnings for now when what GSX reports disagrees with the flight. GSX is too unreliable for a warning to help.
- The airline issues the loadsheet and the pilot confirms or corrects it. At finish-boarding the pilot accepts Operations' latest loadsheet as the final one or edits it. The weights a pilot planned survive: regenerating the passenger manifest never changes the loadsheet's figures, and a plan with more passengers than seats keeps its weights while the passenger list stops at the seats. Such a loadsheet isn't accepted as the final one, though: the pilot edits it, because accepting marks Operations' revision as the final exactly as it was issued.
- Loadsheets are loosely modelled on Lufthansa's. There's no industry standard; Lufthansa itself uses about five formats across its systems. Airline-specific layouts (the way SimBrief offers LIDO-style per-airline flight plans) would need format input and are low value for now.
- **Open:** confirm AeroLOPA's licence terms for our use, and get access to seat positions. We are in touch with AeroLOPA and expect to settle both in January 2027. As of November 2026 AeroLOPA no longer publishes seat positions openly, so a layout we haven't stored yet can't be drawn, though its passengers are still seated and listed.

## Aircraft and airframe continuity

- Pilots select a real airframe by registration (e.g. SP-LRC, a LOT 787-9), not an add-on aircraft type.
- Only real aircraft, current or historic, with real markings. Historic airlines such as Pan Am and US Airways count; so does a KLM 747 for the Maho Beach approach.
- The sim livery and callsign don't have to match the selected registration. The Transponder does nothing on a mismatch.
- Each pilot has a per-airframe history, so continuity matters. If a tail's next departure isn't where it last landed (landed in Zurich, next flight departs Frankfurt), the pilot pays a points fee for the implied repositioning flight, because that ferry flight is a loss for the airline. Realistic continuity is rewarded.
- **Every pilot flies their own copy of an aircraft** (December 2026, not built yet, needed before launch). The real aircraft is a template. Each pilot who flies it gets a copy with its own history and its own place in the world. Today everyone shares one: if one pilot flies D-ABIW from Munich to New York and another flies it to Singapore, its history makes no sense. The copy is what the aircraft pages and the pilot's history show.
- **The real world wins over the pilot's own copy** (December 2026). If the real aircraft is about to leave Frankfurt and the pilot's copy is parked in New York, the pilot can still fly it from Frankfurt: the copy simply moves there. **Open:** whether the repositioning fee above still applies then.
- **Open:** how to get pilots to choose a real registration. It comes from SimBrief, and most pilots don't know they can change the default there or why it matters. Correcting it in SimBrief and accepting the newer plan works, but it is a workaround.
- Missing registrations are requested through the data-request feature. This is a known weak spot.
- An imported plan whose registration isn't in the fleet adds the aircraft to the plan's airline, with the aircraft type from SimBrief, marked unconfirmed. Operations check it and confirm it with a separate "Confirm correctness" action. Pilots import their own plans, so most new aircraft arrive this way.
- A plan that flies a registration already in the fleet as a different type is refused, because the registration in SimBrief is typed in by the pilot.
- Operations record each aircraft's ETOPS approval: not approved, or 60, 75, 90, 120 or 180 minutes. Operations and pilots see it on the aircraft's page. It is for information only: a flight's ETOPS rules come from its flight plan.
- Direction: take new aircraft from open data rather than SimBrief, the way unknown airports are created from OpenStreetMap.
- **Open:** research the OpenSky Network aircraft database as that source.

## Airports

- Airport data comes from OpenStreetMap, attributed, and is kept fresh by a dedicated automated updater.
- Operations create an airport from its IATA code alone and everything else is imported: the record from SkyLink, then OpenStreetMap's data taken as it comes. OpenStreetMap is read in the background, never while anyone waits, because a read can take minutes; airports a SimBrief import creates get the same background import. A failed read is shown to Operations rather than retried forever.
- The detail MyPreflight Map needs (taxiways, holding points, aprons and the rest) is imported from OpenStreetMap too, in the same import as the rest: one read and one review, never two. Operations can always move an element by hand, in a panel of its own. However much detail an airport has, it must show at once for the pilot.
- Gates (passenger side) and parking stands (aircraft and crew side) are stored separately. The terminal is derived from them and isn't editable. Examples: Warsaw gate 17 sits in Terminal A; Frankfurt stand 225 belongs to Terminal 1.
- Pilots can change gate, stand and departure runway, as on a real EFB. The runway comes from SimBrief and can be updated, e.g. when the wind changes. Bonus points when the actual takeoff runway matches the selection.
- Noise abatement procedures and curfews (e.g. Heathrow, Munich) are entered by hand today, which is painful, and no open database or API for them has turned up. After the first release we build an **AIP analyzer**: AI-assisted extraction from national AIPs with human sourcing and review.
  - European AIPs are fairly uniform; others, such as Colombia's or Mexico's, are messy.
  - Top ~50 airports first, ~1,000 as the target.
  - Token cost must stay under control.
- Users suggest data corrections or additions (e.g. a missing airline) through an in-app button. The team reviews them; users can't edit data directly. Oskar reviews them himself for now; role management can grant review rights to other accounts.

## Weather and NOTAMs

- METAR and TAF are translated deterministically into plain language and icons (temperature, pressure and so on), with the raw report always shown with the reading.
- NOTAMs come from the FAA, which holds them for airports worldwide, and are read again through the day. Until an airport's are first read, or when the FAA can't be reached for 6 hours, the ones in the SimBrief plan stand in.
- The map says where its NOTAMs come from, and that they may be incomplete outside the US (December 2026, not built yet). We can only be as complete as the FAA. A few large European airports are compared with their official national source from time to time.
- **Closed if either says so** (December 2026): a runway or taxiway counts as closed when the ATIS or a NOTAM closes it, and the pilot always sees which, in its own words. Fixed rules read both, never AI. What the rules can't read is shown as text, never guessed.
- Plain-language NOTAM translation is wanted: "RWY 14 CLSD" becomes "Runway 14 is closed". NOTAMs are free-form human shorthand, so deterministic rules can't cover them all; it needs AI and would be a paid add-on because of token cost. It's core to what pilots brief, so its priority may rise. Each NOTAM is translated once and shown to everyone, so the cost follows the number of NOTAMs, not of pilots. With few pilots and many airports that is still too much to do everywhere, so it is tried at about twenty of the busiest airports first, to see whether anyone reads it.
- If AI ever summarises NOTAMs, the summary is labelled as AI-generated and may be wrong, and every NOTAM stays readable in its raw form beside it. Times and runway numbers come from our own fixed rules; AI only writes the words around them (December 2026). It isn't being built yet, and Oskar isn't sure it ever will be.
- Each ATIS says which of the airport's runways are in use for arrivals and which for departures. Fixed rules read the ATIS text first. Only an ATIS the rules can't settle goes to a small AI model, which may pick only from the airport's own runways. On the live feeds in November 2026 that was about 1 ATIS in 25. Oskar decided this exception to determinism first in November 2026: ATIS is free-form controller shorthand, so rules alone get the odd one wrong. Asking only about the unclear ones costs cents a day. Each ATIS is read once, so its runways don't change while the ATIS stays the same.
- How often an airport's NOTAMs are read follows its size, so that we don't burden the FAA: international and commercial airports through the day, small ones only while a flight uses them. Opening a small airport on a map doesn't count as a flight.
- Real-world ATIS outside the US stays as it is for now. If its source disappears, we look for another. VATSIM's ATIS, and VATSIM in general, come after the launch.
- **Open:** a free METAR source.

## SIDs, STARs and procedures

- No SIDs or STARs before launch. They add a few map points for a lot of development; it's a post-launch feature request. Free coded procedures exist for Germany as well as the US (found December 2026); see [data sources](data-sources.md). We don't draw our own instrument charts.
- Why it's hard: SimBrief gives a SID and departure runway at import, but on VATSIM or in changing weather the runway, and so the SID, often changes on the go.
- No points for changed SIDs. We only know SIDs from imported data and can't detect a change unless the flight is re-imported.
- A direct line from the airport to the first route fix is better than showing an incorrect SID.
- FAA CIFP (free US procedure data: SIDs, STARs, approaches) has raised priority and is wanted sooner, through an API if one exists.

## Tracking, maps and flight pages

- Flight visibility:

  | Mode | Who sees the flight |
  | --- | --- |
  | Private | Only the signed-in pilot |
  | Link-only | Anyone with the link |
  | Public | Everyone; it appears on the live map |

  Default is private today and will change to public, with a UI component explaining the options.
- Public flight page: flight-tracker layout with the map in the centre and a data panel overlaid on the left. Shows departure and arrival airports, scheduled vs actual off-block (the distinction matters), and current position. While the flight is in the air the path follows the live position; once it has landed the page shows the whole path the flight flew, as flight history does. Great-circle line and the route through flight-plan fixes are in progress. Wanted: richer route and flight content, maybe the cargo.
- Visitors see everything on a public flight except the weather, NOTAMs and closures at its airports, which are for signed-in users only. Some resources still don't show to visitors; that's a known bug. A link-only flight's path is no longer one of them: anyone with the link sees the path it flew.
- **A flight is followed in seven views** (December 2026): Preflight, Taxi out, In cruise, Oceanic, Approach, Taxi in and Flight debrief. The flight is the navigation: the page moves to the next view by itself, once for each step, and never pulls back a pilot who opened something else. They replace the Briefing and Tracking views. See [platform rules](platform-rules.md).
- **What a pilot acts on is on display.** A time, a countdown, a runway, a stand or a status is a large labelled figure, with a time's countdown under it, never a side note or a phrase inside a sentence.
- **MyPreflight Map** is our own airport map for pilot navigation: taxiways with their letters, holding points, stands, gates and aprons, drawn like an airport chart. Not every map becomes one. It is for the ground: Taxi out and Taxi in draw it with the pilot's aircraft on it, and the maps of a route show an airport as a dot with its code unless the pilot asks for more. It also shows what the ATIS and the NOTAMs say: closed runways and taxiways in red within their hours, runways in use in green. Taxiways too narrow for the aircraft follow later. See [MyPreflight Map](mypreflight-map.md).
- **Recent traffic at an airport** comes after the launch: a replay of the paths real aircraft flew in the last 10 to 20 minutes, at any airport, made when a pilot asks for it. Only the paths matter, so it reads as little as possible from the source. See [airport traffic](airport-traffic.md).
- **MyPreflight Maps** is a site of its own at maps.mypreflight.io: any airport on MyPreflight Map, open to anyone. No account is needed for the map, and one adds the weather, the NOTAMs and what is closed. It opens on the globe, like every route map, and has no list of airports, because the list only repeated the map. An airport's icon shows its type and how many passengers it has a year, and search results are grouped the same way, busiest types first, because that is what a pilot looks for. The grade Operations give an airport's data used to decide both, and made well-known airports look minor. Gates start switched off. A button at the top right signs in with a MyPreflight account.
- **MyPreflight Maps has free accounts** (December 2026). Signing in is built; signing up opens in January 2027, and the pilot's own flight on the map comes later:

  | Visitor | Sees |
  | --- | --- |
  | Without an account | The map as it is today: runways, taxiways, stands, gates and the rest |
  | Signed in | Also the weather, the NOTAMs, the closures drawn from the NOTAMs and from the ATIS, and the runways in use. Later their own flight too |

  NOTAMs and closures always go together, because a closure is a NOTAM read and drawn. Weather, the METAR, TAF and ATIS, is for signed-in users only too. They are the reason to sign up, and everyone who does also has a MyPreflight account. The API holds to it too and answers all three only to someone signed in.

  Each airport on MyPreflight Maps has tabs: Info, Weather, ATIS and NOTAMs. For a visitor, all but Info say that they are for signed-in users and offer to sign in. **Signing in goes through the app** and comes back to the same airport and tab, so a pilot types a password in one place only, and someone already signed in to the app just passes through. Still to come: an explanation of what the map shows, and a visitor without an account seeing that closures exist, such as "2 active closures", before signing in to open them. The free account is how Maps brings pilots to MyPreflight, and signing up takes one tap with Google or Discord.
- Every airport is shown, however thin its data. Pilots can report what is wrong, and each airport links to OpenStreetMap to be corrected there (December 2026, link not built yet), so the correction reaches everyone and comes back with the next import.
- The map shows the real airport. Where a pilot's scenery differs, the real world is the reference. The sim's default airports are mostly close, because they draw on OpenStreetMap too.
- **Search on the map** (not built yet): type a stand, gate or taxiway and the map goes there and picks it out. It knows the moment of the flight: after landing, "B24" means the gate or stand before a taxiway of the same name, and a button makes it the flight's arrival stand.
- **The taxi view is redesigned** around MyPreflight Map (not built yet), so it can fill a large screen while the pilot taxis, with their own aircraft moving on it.
- What concerns the map belongs on the map of the flight's summary, visible at first glance. A NOTAM that doesn't apply at the time of the flight is listed but not drawn.
- Map flight history is the flagship feature. The list holds every flight the pilot flew to the end, never a cancelled one, and sits over a globe that draws the path flown of the latest 30 flights and adds each older one as the list scrolls to it, keeping every route it has drawn, so a long history builds up only as far as the pilot reads; a flight with no path recorded draws nothing rather than a straight line it never flew. Opening one flies the globe to it as its page arrives. The list groups the flights by the month they were flown, with each month's block time, finds a flight by its number, an airport or a city, and filters by airline; switching airline fades the list and the globe's routes out and back in. A stamp marks the flight that was the pilot's first landing in a city, the one that sent its postcard. A finished flight opens on the map of its whole flight, and says plainly that it is in the past: the list it came from, the date it was flown and that it is closed. Its History view is the map with the track flown over the filed route, each block time against schedule, block and air time, the fuel burned against the planned trip, and a vertical profile of altitude and ground speed with the planned altitude. Pointing at the profile puts the aircraft where it was at that moment. Its Documents view holds the briefing the flight was flown on: route, fuel and crew, passengers, cargo, OFP, runway analysis, events and the delay report. It must still load faster.
- The live map shows every public flight at once, from check-in to on-block, with every airport we hold. Its panel lists the flights in view by phase, in the order a flight goes through them, each with its airline's tail fin. A picked flight is pinned at the top of the panel with its aircraft's drawing. It opens on the globe, and its switch reads "Globe | Mercator", never "Flat"; every other map lists Mercator first.
- How much the live map shows follows how many flights are in view, not how many fly: at 60 or fewer each flight gets a row, and a label on the map where it fits; above 80 the panel sums them up and the map shows plain aircraft symbols. Between the two it keeps what it showed, so it doesn't flicker as flights move in and out of view.
- The live map is never an empty globe: while nobody is on a public flight it lists the latest arrivals. An airport's outline shows once zoomed in on it, and it is drawn as MyPreflight Map, with its runways, taxiways, terminals, gates and stands, only when a visitor asks for it, so the map stays light however many airports we hold. The airport card stays compact because it sits over the map.

## Social and public profile

- Pilots will be able to follow each other (not designed yet).
- No likes on flights or landings. Show view counts instead: how many people opened the flight or saw it on the map.
- Public pilot info: name and surname, hours flown (already collected), types flown, stats. Profiles are private today; shareable public profiles with aggregated history (aircraft types, registrations) are planned, maybe not for launch.
- **Open:** profile pictures. Leaning towards an avatar to pick or generate instead of an upload, because uploads mean moderating spam and ad images. To be decided in January 2027.
- Real names are encouraged, because they are printed on the documents we simulate, and nicknames are allowed (December 2026). A YouTuber can fly under the name their viewers know.
- **Open:** how nicknames are moderated. They need blocklists for scam and spam domains, forbidden words and swearing, and no offensive or meme names (e.g. Polish Pope jokes). The platform should feel open and welcoming. Nicknames must also not be confusable with registrations (a pilot called "SPLRC" looks like the aircraft SP-LRC).

## Collectibles

- One postcard per city, shared by every pilot who reaches it, with nothing personal drawn into it. The drawing cost then grows with the cities pilots fly to, not with pilots, flights or the airports we hold. A city is drawn when the first flight to it is planned, which leaves time for the art before anyone lands there, and holding many more airports costs nothing in art.
- A pilot's collection shows only what they've earned and how many exist, so it stays a set of gaps to fill rather than a list of destinations.

## Notifications and comms

- Discord first for news and announcements: cheapest and easiest.
- Two email types, both already in the terms:
  - mandatory transactional emails (ban, password recovery and similar);
  - flight-progress updates such as "you haven't finished your flight, something may be off". This kind is likely to come because it's easy to automate.
- No newsletter for now; making it look good is too much effort.
- Email preference switches and opt-ins already exist.

## Flight monitoring alerts

- The Transponder will detect anomalies mid-flight: an abrupt vertical speed change (the cat walked over the joystick), a sim crash to desktop, tracking lost. The pilot gets alerted fast, so they can reconnect or reload the aircraft autosave while the gap is minutes, not hours.
- Why it matters: long-haul flights are often flown in real time, with the pilot away doing chores or groceries during cruise over the Atlantic.
- Alert channels, in order:
  1. **Discord**, written as a message from dispatch ("Hey, what's going on?").
  2. **Web Push** on the PWA. iOS 16.4+ supports it for apps added to the home screen; to be tested on an iPhone, with friends testing Android.
     - A page shows how to add MyPreflight to the home screen, which takes a few steps on an iPhone, and what the pilot gets for it: free alerts when something goes wrong with a flight. It is offered when the first long flight starts, not at sign-up (December 2026, not built yet).
  3. **SMS** last, if ever, because it costs money and work.
- No native apps. PWA only. Native would mean store fees (Google about $25 once, Apple about $99 a year), separate apps to build and app reviews; far future at most.

**A lost connection never ends a flight** (December 2026). When the Transponder goes silent, the pilot gets a push notification that it is down, because the sim may have crashed, the PC restarted or the internet dropped. The flight stays open for them to come back to. Tidying up flights left behind for about a day is unchanged; see [flight lifecycle](flight-lifecycle.md).

## Discord bot

- One-way, like a real flight dispatcher: it delivers manifests and loadsheets as messages.
- No AI two-way chat: token cost, prompt-injection and token-burning abuse, and little value beyond what the UI already does.

## Emergencies

- Pilot-declared through the app (declare emergency or malfunction), never auto-detected, as in real life. Auto-detection would need internal MSFS APIs and would be hard to port to X-Plane.
- MEL items can be labelled; MEL management is partly built and not a priority.
- Diversions are supported, e.g. a medical emergency with a healthy aircraft. A diversion ends the flight at the diversion airport; landing is final. The pilot then creates an onward flight with the passengers or a ferry flight.
- Never penalised. Only handling is judged. A hard emergency landing just earns no bonus. No points effect yet. Emergencies are a nice addition, not a main feature.

## Accessibility and theming

- No dedicated colour-blind mode: the cost to build and maintain it isn't worth it now, and the current UI has been checked.
- Warnings and errors are never colour-only: bold text, icons, modals. Few components rely on red versus green. The one exception is the system readings on a flight page (AOC, ADS-B, XPNDR, SIM and GSX): each shows only its name, coloured by its state, so they fit on two short lines. The state shows on hover and is read out to screen readers.
- Light and dark themes follow the operating system automatically.
- Cards are moving to a new design, the tinted card: a faint indigo tint for depth, people as faces, a small flat illustration where there's room, and a side panel for the full list. It rolls out card by card, starting with the Crew card in December 2026, and every card moves as it is reworked. Its rules are in the design rules, under Tinted cards.

## Licence

- Currently The Unlicense (public domain). Switch to a protective licence before users and contributors arrive, after a quick legal check.
- The aim is to stop someone copying MyPreflight and rebranding it as a competing platform. The risk is very low but not zero.
- **Open:** which licence. Oskar is weighing two ways (December 2026):
  - The code stays public and anyone may run it privately, but nobody may host it for others, commercially or not, without his written permission. That is called source-available, not open source, so MyPreflight would stop calling itself open source.
  - Full open source, for the community's sake.

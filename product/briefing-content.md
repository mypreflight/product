# Briefing content

What the briefing contains today and the rules it follows.

Last reviewed: 2026-12-28

This file describes what is built. The decisions behind it live in `decisions.md`; where the two disagree, the decision wins and the gap is a bug or open work.

## Loadsheets

- A flight carries an ordered **history of loadsheets**, revisions 1, 2, 3… in one sequence, issued while the load is planned. When boarding finishes, one revision is marked as the **final loadsheet**, and a flight has at most one. The final keeps its revision number and records who issued it and when boarding finished.
- A loadsheet is never overwritten or deleted. Each records who issued it and when.
- When boarding finishes, the pilot first sees the latest preliminary loadsheet, presented as the final loadsheet from the airline's operations, and chooses:
  - **Accept** confirms its figures as they stand. That revision is marked as the final loadsheet, with no copy: it keeps its revision, its figures and who issued it, Operations, or the pilot when it came from their own imported plan and nobody changed it since. Accept isn't offered while the loadsheet plans more passengers than the cabin has seats, in all or in one cabin class; the pilot edits it instead.
  - **Edit** opens the loadsheet form pre-filled with that revision. The pilot's version is a new revision, issued by the pilot and marked as the final loadsheet.
- With no preliminary loadsheet to accept, the pilot has to fill in the final one.
- Either way, finishing boarding takes three steps, and the pilot crosschecks each before moving on: the payload, the final fuel and the notification to captain. After Accept the figures in them are shown as issued and can't be changed; after Edit they can.
- The fuel card in the briefing, in the flight's history and on Operations' loadsheet page names who issued the final: Operations or the pilot.
- A flight can't be marked ready (released to its captain) without a preliminary loadsheet, because a flight is released against the load it's planned to carry.
- Operations can change every figure of the loadsheet until the pilot finishes boarding, before and after the flight is released and the pilot checks in: crew, passengers and their cabin split, cargo, payload, zero fuel weight and the fuel breakdown. Each change is a new revision. Once the final exists, it carries the load and Operations can no longer change it.
- Limits enforced on every loadsheet:

  | Check | Rule |
  | --- | --- |
  | Passengers | No more than the seats in the aircraft's cabin layout (skipped when no layout is assigned) |
  | Cargo | No more than the resolved hold variant can carry by weight or volume, baggage included (skipped for uncurated types) |
  | Payload | At least cargo plus passengers at the planned passenger mass |
  | Block fuel | Must equal the block figure of the fuel breakdown |

- The planned passenger mass comes from the flight plan itself: SimBrief configures it per airframe. A new revision inherits it.
- Weights imported from a flight plan keep kilogram precision; rounding to tenths of a tonne manufactured shortfalls of up to 100 kg.
- An imported plan with more passengers than the cabin layout has seats is stopped before anything is imported. The import names the planned passengers and the seats, and whoever imports it rejects it, to plan again in SimBrief, or accepts it. Accepted, the passenger count is capped at the seats, so the manifest names no more passengers than that, while payload, zero fuel weight, cargo and fuel stay exactly as SimBrief planned them. A pilot can refuse such plans outright in their settings: it's off unless they turn it on, and then the import tells them to plan again with no more passengers than seats. Operations have no such setting. A loadsheet typed by operations is refused instead.
- Operations can also regenerate the passenger manifest in one step, until boarding finishes. It draws the passenger information list again, names, seats and special requests, against the cabin layout the aircraft has now, from the current preliminary loadsheet. The loadsheet keeps its figures and its revision, and nothing is offloaded: passengers beyond the seats stay on the loadsheet with their weight, and the list stops at the seats, as with an accepted import. A cabin split the cabin no longer fits is left out of the seating. A flight with no preliminary loadsheet has nothing to regenerate. This is how a flight imported on an aircraft with no cabin layout gets its manifest once Operations assign one.
- A loadsheet with more passengers than seats, in all or in one cabin class, can't be accepted at finish-boarding. The dialog names the passengers and the seats, and the pilot edits it to finish boarding. A final the pilot confirms with more passengers than seats is refused too.
- An optional passenger split per cabin class must add up to the total. A loadsheet issued without one records the split its passengers were seated to: a preliminary once its manifest is seated, the final at finish-boarding. A split the loadsheet states is kept as stated, and a flight with no cabin layout records none.
- The form is an operational weight build-up: dry operating → zero fuel → take-off → landing, with structural limits. A passenger count above capacity gets a warning in the app before it's refused.

## Fuel

- The structured fuel breakdown (trip, contingency, alternate, reserve, taxi, extra, MEL/ATC/weather/ETOPS additions, tankering, planned take-off and landing fuel, average fuel flow, tank capacity) comes from the SimBrief OFP, or is typed by operations (preliminary) and the pilot (final).
- It's shown as an OFP-style ladder headed "Fuel breakdown", in the flight plan's order: trip, contingency, alternate and final reserve (and ETOPS or MEL fuel) → minimum takeoff fuel → additional fuel → takeoff fuel → taxi → block fuel, then the planned fuel at destination and at the alternate. Each step shows how long that fuel lasts at the plan's average flow. Preliminary and final are switched independently. There is no tank gauge: pilots don't read fuel as a share of the tanks.
- Above the ladder, the fuel plan leads with block fuel, takeoff fuel, planned landing fuel, the fuel endurance (block fuel over the average flow) and how far takeoff fuel sits above the minimum.
- From the flight plan it adds: fuel on board along the route as a chart (the planned and minimum fuel, the top of climb and descent, the equal-time points, and in flight the reports, the current moment and the landing fuel they project); fuel per flight phase (climb, cruise, descent); on an ETOPS crossing, the ETP sector fuel plan, from the ETOPS entry point to the exit point, with the fuel at each end, the burn, time and distance across, and at each equal-time point its diversion airports, the assumed condition and the planned fuel against the critical fuel for that diversion; the alternate airport fuel plan; and what if, the fuel and time a lower level, another cost index or a different zero fuel weight would cost. A section the plan has no data for is left out.
- The route figures keep the flight plan's own fuel. When the shown loadsheet loads more or less than the plan's takeoff fuel, a line under the chart says by how much.
- The panel has one order before and during the flight. In flight, a fuel check joins it: the latest fuel report against the plan, the trend across the reports, the landing fuel that trend projects and its margin over alternate and final reserve, and on an oceanic crossing the next 10° check. It raises no warning; the figures speak for themselves.
- A footnote gives the trip's CO₂: about 3.16 kg for every kilogram of fuel burned.
- On close, the pilot types the actual fuel burned, with the planned trip fuel beside it for reference.

## ETOPS and oceanic crossing

- On an ETOPS flight the Oceanic view shows the ETOPS plan: the rule time, with the threshold and the rule's limit on the map when the plan publishes them; the entry, exit and equal-time points, the airports each would divert to and the condition assumed; and which point is critical for fuel. Each diversion airport shows the window it must be usable for, its planned runway, and the ceiling and visibility forecast for that window.
- The briefing never says whether a diversion airport meets its minima. The forecast is shown as a forecast, not a verdict.
- The diversion airports' current weather is their own, monitored from check-in like every other airport on the flight. None is copied from the plan.
- The crossing says how the flight relates to the North Atlantic tracks published with its plan: filed on a track; following a track's waypoints but filed as individual waypoints, so not cleared on the track (as when the track isn't in force at the crossing); or randomly routed.
- The ETOPS plan, the tracks and the planned route are kept as the plan had them at import, with both track directions, and are replaced only when the flight accepts a newer SimBrief plan (see Newer SimBrief plans). A briefing read later shows what the flight was planned against.

## Passenger manifest

- Generated when the preliminary loadsheet is written, and drawn again on a later write only when the passengers or their cabin split change, so it never describes a loadsheet the flight no longer has and a write that changes only the fuel or the cargo leaves it as it is. Operations can also regenerate it on its own, which leaves the loadsheet as it is.
- Each draw has a revision: 1 for the first, one more each time it is drawn again. The Passengers card always shows it in its footer. A flight put back on the schedule after a cancellation starts again at 1.
- A later write can come after the pilot has checked in. When the manifest is drawn again then, the Passengers card on the Preflight briefing and the PIL tell the pilot a new version of the passenger manifest is available: when it was issued, and that its names, seats and special requests may differ from the ones briefed. A briefing already open shows it as soon as it happens. The pilot can dismiss it like any other message; that hides it on both, on that device, until a later version comes. A manifest drawn before check-in, including the one the pilot's own import draws, carries no notice.
- Seated against the cabin layout revision **pinned** at that moment, so a later redraw of the cabin doesn't move anyone.
- Passenger names follow the language of the country of the airline's first hub. If the airline has no hub, they follow its continent.
- If the cabin has been redrawn since the flight was seated, the PIL leaves out the cabin drawing and says why: the seats the manifest names may not exist in the new drawing. The passenger list stays complete.
- Passengers are spread across cabins in proportion to each cabin's share of the seats.
- About 85% of passengers carry no special service request. The rest carry real IATA SSR codes: infant, the three wheelchair categories (ramp, steps, cabin), unaccompanied minor, blind, deaf and others. An infant occupies a seat.
- The passenger information list (PIL) shows every passenger by seat, with their class and PNR, and the cabin drawing beside the list when the panel is wide enough (a switch picks one when it isn't). Side by side, pointing at a passenger highlights their seat and pointing at a seat highlights its passenger. A special service request shows as its code and is spelled out on hover, no-shows are marked, and a Request select narrows both views to one code.
- At finish-boarding the manifest is reconciled against the final loadsheet, per cabin class:
  - surplus passengers become **no-shows** who keep their seat and stay on the list;
  - a shortfall is seated in free seats;
  - everyone else is left exactly as they were.
- The Passengers card on the Preflight briefing leads with the total on the loadsheet and gives each cabin class a tile with its count, its share and a seat drawn for the class: economy upright, premium economy reclined with a calf rest, business lying flat in a shell, first a suite with a bed. The tiles stay two to a row at any width. Beside the total sit up to three seated travellers, as decoration. Special requests are not on the card; the PIL carries them.
- A switch reads the preliminary or the final loadsheet, and the card opens on the final once boarding has finished. On the final each figure says how far it moved since the preliminary: a small green +4 or red −3 beside it, or a light gray equals sign where it held. A final issued without a split takes the one its boarded passengers sit in. A preliminary from before splits were recorded shows the flight's seats faded and says it has no cabin split.
- The whole card opens the PIL, which takes the card's tint.
- On a cargo flight the card is called Supernumeraries. It counts them from the loadsheet alone, with the same switch and marks, and draws a fold-down jump seat for each, up to three. It has no classes to split and no list to open, and it waits for a loadsheet.
- An aircraft with no cabin layout gets no manifest and no capacity check. The app says which kind of absence it is: not released yet, or no layout. Once Operations assign a layout, regenerating the passenger manifest seats the passengers.
- AeroLOPA no longer publishes where each seat sits (see Data sources), so a layout first stored since November 2026 holds every seat with its number and class but no cabin drawing. Passengers are seated against it and checked against its seats as on any other layout. The PIL lists every passenger and says the cabin can't be drawn.
- An aircraft whose layout's seats can't be fetched from AeroLOPA at all (AeroLOPA unreachable, or a page it serves in a form we can't read) gets no manifest and no capacity check either, and nothing else stops: the import, the loadsheet, the cargo manifest and the NOTOC go ahead as they do without a layout. The next loadsheet write tries the seats again. Regenerating the passenger manifest says it can't be drawn, rather than seating nobody.
- Readable by operations and by the flight's captain.

## Seat maps

- Cabin layouts come from AeroLOPA. The catalogue is mirrored locally; layouts withdrawn upstream are retired, never deleted. A sync that finds no layouts at AeroLOPA fails and changes nothing, rather than retiring the whole catalogue.
- A two-deck aircraft, such as a 747 or an A380, is one layout with both decks, however AeroLOPA lists its decks.
- Seat data is fetched on first use and kept as revisions that never change; a refresh writes a new revision only when the content changed. A refresh never replaces a revision that knows where its seats are with one that doesn't: it's refused, so a layout stored before AeroLOPA stopped publishing seat positions keeps its drawing.
- Operations assign a layout to each aircraft by hand, helped by ranked suggestions. Any airline's layout may be assigned to any aircraft; a mismatch is flagged, never refused.
- The seat drawing is schematic and says so. It's readable without a pointer, has a list equivalent, and stays legible in both themes. A layout stored without seat positions has no drawing; its seats and passengers are still listed.

## Baggage

- Derived from the loadsheet: payload minus passengers at standard adult mass minus cargo. Where that residual is negative or implausible, it falls back to the passenger count, and says which source it used.
- Converted to bags at the standard checked-baggage mass for the sector length.
- Loaded in the same hold as cargo, as containers or loose lots. Premium cabin baggage gets its own units so it comes off first.
- Loaded before cargo, so freight never displaces a passenger's bags. Cargo takes the room that's left, loose if no container position remains.
- Kept out of the cargo tonnage.

## Cargo

The rule behind it all: cargo comes from the departure's context, never at random. Tulips from Amsterdam, salmon from Keflavik.

- **Catalogue:** 100 curated commodities. Each declares IATA handling codes, density, piece weight and count ranges, offload priority, seasons and where it comes from.
- **Selection:**
  1. Prefer commodities naming the departure airport.
  2. Then its country.
  3. Then its continent.
  4. Then the general pool.

  Seasonal commodities appear only in their months, by scheduled departure date. A commodity the destination's continent doesn't want is drawn a quarter as often, so flowers fly into Europe more than into Oceania.
- **Dangerous goods** stay under a tenth of the selection weight, and a flight carrying passengers holds at most two DG consignments.
- **Shipments** carry an 11-digit air waybill (3-digit carrier prefix, 7-digit serial, check digit = serial mod 7), a shipper and a consignee. Shipper names follow the language of the departure country, and consignee names that of the destination country. A shipment may be one leg of a longer journey, with its onward carrier and connection time: it is local, raised here for onward carriage, arriving as a transfer, or passing through. Cargo the operator raised carries its own air waybill prefix; cargo it took over carries the other carrier's. A connection shorter than 90 minutes is flagged as tight. A container whose shipments all continue to the same airport transfers intact; any other is broken down on arrival.
- **Load units** are real ULDs (IATA type code, serial, owner code, tare) placed in positions the aircraft's hold variant actually has. Bulk-loaded aircraft carry loose lots. Density decides whether a container fills by volume or by weight first.
- **Handling rules:**
  - Cargo-aircraft-only shipments are refused on a flight carrying passengers.
  - Incompatible loads are kept apart, e.g. radioactive material away from live animals, dry ice away from live animals, infectious substances away from foodstuffs.
  - Loads needing a heated or ventilated compartment go only into one.
  - A heavy or outsized piece goes only into a device it fits, floor and height, without being tipped on its side: a coffin on a pallet or loose in the bulk hold, never in an LD3; horse stalls only in a main-deck container. Loose pieces must pass the bulk door.
  - A compartment holds one temperature regime unless the container controls its own.
  - The manifest reports each segregation conflict per compartment. The cargo page's load checks list each one with both loads in words and the waybills carrying them.
- **Weights:** shipments plus unit tares equal the loadsheet's cargo tonnage exactly.
- **Reconciliation at finish-boarding:** surplus shipments are offloaded in ascending offload priority (ordinary freight first; some freight is never offloaded) and kept on the manifest with a reason. Shortfalls are filled under every generation rule. Shipments that stay aboard keep their waybill, weight and position. A final cargo figure lower than the freight that may never be offloaded is refused.
- **Hold layouts** are curated per airframe type as named variants with one default. Operations may assign a variant per aircraft; otherwise the default applies. An aircraft type with no curated hold still gets its cargo and baggage, but nothing is placed in a hold position.
- **Cargo page:** the load is drawn in the aircraft's hold and can be read by content, by weight against each position's limit, by volume against each compartment's, by hazard or by cold chain. Changing the reading never moves a unit. An aircraft type without a curated hold lists its units instead of drawing an empty hold.
  - Six load checks follow: dry ice only in a ventilated compartment, live animals only in a heated and ventilated one, incompatible loads kept apart, cargo-aircraft-only freight kept off passenger flights, each unit within its position's limit, and each compartment within its weight and volume. Each reads Raised, Clear or Not applicable and shows the figures behind it. They are for information only and never stop release or loading. They never call a load compliant: they say which checks ran and what each found, and a check that needs the hold layout says it doesn't apply when the type has none, rather than passing.
  - The cold chain section sets each temperature-controlled shipment's endurance against its exposure.
  - The page gives the order the hold comes off and says it is derived, and from what: premium cabin baggage first, then units whose shipments connect onward, tightest connection first. A sealed unit built up for a later stop stays aboard.
  - Anything offloaded at finish-boarding is listed as left behind, with the position it came from and the reason.

## Cold chain

- Every temperature-controlled shipment declares its temperature range, its solution (active container, passive shipper or dry ice) and its endurance in hours. Frozen loads packed in dry ice carry that dry ice, and it counts towards the compartment's dry ice.
- Exposure is computed across the whole journey: build-up, flight, connection and onward flight. The ambient temperature at an exposed airport counts where it's known.
- The result is a risk level with a plain-language explanation of why.
- **Advisory only.** It never blocks loading, a loadsheet, release or boarding.
- Shown on the loadsheet, under the load in each compartment, for the stage the loadsheet switch shows. The loadsheet lists only the shipments at elevated or high risk and counts the rest, and the pilot can open the full list. Not on the NOTOC, which carries only what the paper form carries.

## Notification to captain (NOTOC)

- Issued at each loadsheet stage: when the preliminary loadsheet is written, again with each later preliminary revision that changes the passengers, the cargo or the payload, and when boarding finishes. A flight with none yet gets one with its next revision, whatever changed. Issued even when no dangerous goods are aboard, saying so.
- Carries what the IATA-style paper form carries, and nothing else:
  - **Header:** operator, flight number and date, port of loading, aircraft registration and type, who prepared it and who supervised loading (names from the departure station, the same on every issue of a flight), and an emergency telephone number from a range reserved for fiction.
  - **Dangerous goods**, one row each: air waybill, proper shipping name, class or division (with the compatibility group for explosives), UN number, subsidiary risk, packages, net quantity, packing group, handling code, cargo-aircraft-only, ULD and position, unloading airport and the emergency response code, which opens the drill derived from the hazard class. Radioactive material shows its package category and transport index instead of a net quantity. Dry ice is one row per compartment with its total. Category B biological samples and lithium batteries in small equipment are left off, as the regulations allow.
  - **Special load:** live animals, human remains, perishables and temperature-controlled loads, pharma, valuables, heavy and outsized pieces, and the rest that must be notified, each with packages, weight, ULD and position and supplementary information: handling remarks, the temperature to keep, the container or packing, the hold conditions and the heaviest piece (never heavier than the shipment's own pieces).
  - **Special category passengers:** seat, code and remarks, including where a battery-powered wheelchair and its battery travel.
  - **Certification:** the loading supervisor's and the captain's acceptance.
- The final notification reports what changed since the preliminary one, including each load that moved, from the position it left to the one it holds now.
- Positions are written the way the hold layout writes them: compartment, row and side on the lower deck (12R), a letter and side on the main deck (CL), and P for a position spanning the width. The same position reads the same on the hold diagram, the cargo manifest and the NOTOC. This is MyPreflight's own convention: no public source names the hold positions of a given type.
- Notifications issued on the earlier form, before November 2026, are no longer shown: the flight reads as having none until a new one is issued.
- Acknowledged through actions the pilot already takes: check-in acknowledges the preliminary one, finish-boarding the final one. A preliminary one issued again after check-in stays unacknowledged: the pilot accepted the earlier issue, and nothing asks them to accept the new one before the final. Nothing waits on the acknowledgement.
- An emergency declaration fills its DG classes from the cargo manifest when the pilot gives none.
- The app shows it digitally. The dangerous goods, special load and special category passengers sections each show how many entries they hold and fold to a one-line summary: dangerous goods by name, special loads by handling code, passengers by service request with their seat count. A NOTOC with no dangerous goods says plainly that none are loaded.
- It downloads as a PDF laid out column for column like the paper form: landscape A4, black on white, with a 10 mm margin on every side so it prints whole. A long NOTOC continues onto further sheets, each naming the notification, flight, date, registration and port of loading, and a table repeats its heading there. Its instructions and certifications name the flight's operator where a paper form names its owner, and the top left of its first page carries the MyPreflight logo in dark grey where a paper form carries its owner's mark.

## Weather

- Raw ATIS, METAR and TAF per airport and per source: aviationweather.gov (METAR, TAF) and SayIntentions (ATIS, METAR, TAF). Each pilot picks one of these two as their default source.
- Three more sources give ATIS only: the FAA's real digital ATIS for US airports, real digital ATIS that aircraft requested over datalink worldwide (atis.guru), and VATSIM controllers' ATIS. An airport with a separate arrival and departure ATIS keeps both, and each ATIS carries the time its source published it. An ATIS a source stops publishing disappears, such as when a VATSIM controller logs off.
- Each ATIS, from any source, carries the runways in use for arrivals and for departures, always runways the airport has. A runway the ATIS names only as closed, out of service, for holding short, for the wind or in its NOTAMs doesn't count. A runway put in use without saying for what counts for both on a combined ATIS, and for its own side on a separate arrival or departure ATIS. METAR and TAF carry no runways.
- Pilots pick the ATIS from SayIntentions or Real. Where the ATIS stands beside a map, the switch changes the map too. Real is the newer of the FAA's and atis.guru's ATIS for that airport and end, so it isn't a third choice of its own. Each pilot sets a default in Settings, next to the weather source, and can switch in the briefing and the runway picker. VATSIM ATIS is collected but not offered.
- Each ATIS also says what it closes: runways and taxiways, whole or in part. A closure in words the rules can't read is never guessed; the pilot is pointed to the ATIS instead.
- The ATIS information letter is read from the ATIS text, such as "information Kilo" or "INFO K".
- METAR and TAF are kept without the METAR or TAF word in front, which only repeats what the report is. A SPECI, and an amendment or correction marker, stay.
- An airport is monitored from check-in until on-block of any flight using it, and refreshed on a schedule. A failure at one source doesn't affect the others. Reports stay when monitoring ends: an airport no flight is using keeps its last reports until a flight uses it again or someone opens it in the Airports library, the pinned airport drawer or on MyPreflight Maps, which refreshes it then and every 5 minutes while it stays open. A pinned airport that isn't open isn't refreshed by itself.
- A new airport gets its weather and ATIS as soon as it is created, and its ATIS is read again once OpenStreetMap has given it runways, because an ATIS names runways.
- **An ATIS more than 6 hours old no longer says what is in use or closed.** Its text, time and age still show, but no map, runway list or chip goes by it. MyPreflight Maps leaves out an ATIS more than 4 hours old altogether.
- Weather is for signed-in users only, in the app, on MyPreflight Maps and in the API. An airport with nothing stored shows an empty list, not an error.

## Airport, stand and runway

- Preflight opens with the departure airport and Arrival with the arrival airport: its weather on one side, the stand and runway on the other. The weather is the METAR and TAF from the source the pilot picks and the ATIS from the ATIS source they pick, for that end: the departure ATIS at departure, the arrival ATIS at arrival, or the airport's single ATIS.
- The stand shows its terminal and the airlines that use it, whether it's at a gate or remote, the largest wingspan it takes when we know it, how passengers board, the parking guidance, the services, de-icing, noise sensitivity with its hours, and its position in degrees and decimal minutes, for aligning the IRS.
- The runway shows its surface and lighting, magnetic heading, length with any displaced threshold, width where it is known, and elevation in feet.
- Each is drawn from its own data: the stand from above with the flight's aircraft parked on it, the runway as its threshold is painted. The drawings repeat what the text says and add nothing it doesn't.
- Chips sit next to the runway. The ATIS chip carries the information letter: green with ARR, DEP or both when the ATIS has the runway in use for this end, amber naming the runways it uses instead when it doesn't (such as DEP 09). It's left out when the ATIS names no runway for this end.
- The wind chip gives the METAR wind from the pilot's weather source, worked out against the runway's true heading, in knots: along the runway, an arrow down for a headwind and up for a tailwind, which turns the chip amber; and across it, an arrow showing the side it blows from. A calm or variable wind says so.
- The runway picker lists every runway as its designator, its chips, then its length, width, surface and course, under the ATIS source, the provider and time of the ATIS, and the METAR wind. Operations get the same picker on the flight page.

## NOTAMs

- Read from the FAA, worldwide, and kept up to date through the day: always for international hubs, commercial airports and airports without a type yet, and for [local and business airports](platform-rules.md#airport-data) only while a flight that isn't closed or cancelled uses them. There are many of those and few are flown to on a given day. Once no flight uses one, its NOTAMs are dropped rather than left to go out of date. An airport not followed says that it has no NOTAMs on record and that this means unknown, never that nothing is in force. The list says when it was last checked. A cancelled or replaced NOTAM disappears. The FAA's own test messages, such as "RWY 04R CLSD AUTOMATED TEST", are never shown.
- An airport new to us gets its NOTAMs from the FAA at once when a flight plan brings it, and first in line when any flight goes there. A followed one that no flight uses gets them with the daily read, so within a day: reading each by itself would hold up everyone else's. Importing a flight, or accepting a newer plan for one, reads what the FAA changed at once, for every airport followed. The FAA allows one read every 3 minutes, so either may wait its turn: the flight's new airport goes next, and other followed airports are never more than about 10 minutes behind.
- Until an airport's NOTAMs are first read from the FAA, and when the FAA can't be read for 6 hours, they come from the imported SimBrief OFP, for every airport in it: departure, destination, the alternates and the ETOPS airports. Then an import replaces the NOTAMs of the airports in that plan only, and the list says they came with a flight plan.
- NOTAMs for flight information regions aren't kept.
- What a NOTAM closes, and in which hours, is read by fixed rules and shown on the airport map; see [MyPreflight Map](mypreflight-map.md#open-closed-and-too-narrow). The NOTAM's own text is always there to read.
- For signed-in users only, and so is what they close: in the app, on MyPreflight Maps and in the API. Per airport, newest first: every NOTAM that hasn't expired, including one that starts later, so a pilot can brief it in advance.

## Crew

- The pilot is the captain in command. The first officer, purser and cabin crew come from the SimBrief roster as operator-owned background characters. They never sign in. Importing a roster again creates no duplicates.
- Operations can also assign crew from the operator's pool, and remove them, until boarding finishes. A pool can hold captains as well as first officers, so a long-haul flight can carry a second captain.
- The Crew card shows the crew at a glance: the captain in command as a portrait, then the flight deck and the cabin as stacks of faces with their headcounts, and the purser by name. A stack shows up to four faces; past that, three and a count of the rest. It is the first briefing card with a soft tinted background, on purpose, and its side panel shares the tint.
- Beside the captain sits a small flat illustration of the crew on board: the captain in front, a first officer behind if the flight has one, and a flight attendant if the cabin has crew. It is decoration only, it drops out where the column is too narrow for it, and it waits until the captain checks in. A long name wraps beside it rather than being cut short.
- The whole card opens the crew list in a side panel, the same drawer as the nav log, on every flight, short haul or long haul. The panel counts the crew as flight deck plus cabin, and souls on board as that crew plus the passengers on the latest loadsheet, the final once issued; before any loadsheet it says there is none yet. Then it lists everyone by name and position. Two pilots operate, the pilot in command and one first officer, and they come first; any other captain or first officer is marked a relief pilot and listed after them, the same split the loadsheet makes between pilots and relief pilots. On the briefing the panel has its own address, so Back closes it and a shared link opens it. On the Operations loadsheet and in flight history the card opens it in place.
- The captain on the card is always the flight's pilot. Until someone checks in, Operations see an empty portrait marked not checked in, with any rostered crew already in the stacks. A cargo flight has no cabin, so the card leaves the cabin and the purser out, and the crew list counts supernumeraries where a passenger flight counts passengers.

## Newer SimBrief plans

A pilot often plans again in SimBrief after importing: a corrected departure time, a new route, other alternates, more cargo. MyPreflight notices and offers the newer plan as a **new F-PLN revision**; nothing changes until the captain or Operations accept it.

- **Watching:** while the flight is checked in or boarding, MyPreflight asks SimBrief every two minutes for the latest plan of the account that imported the flight. A view where the captain or Operations ask for a newer plan themselves, at any time until off-block, is planned. SimBrief only ever answers with an account's latest plan, so a plan made for another flight in the meantime hides the newer one until the pilot plans this flight again.
- **Same flight only:** a plan is offered only when it has the same departure, destination, aircraft type, registration and airline, and leaves within six hours of the scheduled off-block. Anything else is another flight and is never offered. The flight number and the ATC callsign may change.
- **One offer at a time:** a newer plan replaces the one waiting. The summary always compares the offered plan with the plan the flight uses now. Rejecting silences only that plan: the next one SimBrief releases is offered again.
- **What accepting applies,** exactly as the offered plan has it:
  - the estimated off-block, takeoff, landing and on-block times; the scheduled times stay as they are;
  - the route, cruise level, distance, time en route and the fuel plan, the OFP text and PDF, the runway analysis and the nav log;
  - the destination and en-route alternates, with their weather watched from check-in for the airports added and no longer for the ones removed, unless another flight still uses them;
  - the ETOPS flag, the ETOPS plan and its airports, the North Atlantic tracks, and the NOTAMs of every airport in the plan;
  - the flight number and ATC callsign;
  - the departure and arrival runways, but only where SimBrief itself changed them between the two plans, so a runway the pilot picked in MyPreflight stays;
  - a new loadsheet revision, only when one of its figures changes. It replaces an Operations revision too, and the summary says so. The passenger list is drawn again only when the passengers change, and the cargo manifest and NOTOC only when the load changes.
- **What it keeps:** the crew, the schedule, the parking stands and everything recorded so far.
- **After boarding finishes,** MyPreflight stops asking SimBrief, but a plan still waiting can be accepted until off-block. Accepting it then applies the plan without its load: the loadsheet, the passenger list and the cargo stay as boarded.
- **More passengers than seats:** the plan is treated as at import. The summary shows the planned passengers, the seats and the capped count; a pilot who refuses such plans in their settings can't accept it, and the summary says why. Operations can.
- **Who decides:** the captain or Operations. When Operations accept, the fuel plan reads "Plan issued … by SimBrief, confirmed with Operations"; when the pilot does, "confirmed by the pilot". The fuel card itself only names the loadsheet revision and when it was issued, as in "Rev 2, issued on 08:20z". The activity log shows each newer plan as Flight plan revision issued, at the time MyPreflight imported it, then Flight plan revision accepted or rejected, at the time and by whom it was decided. Every change the plan made names SimBrief and its release.
- A waiting plan expires at off-block, or when the flight is cancelled or closed. A flight imported before MyPreflight began following plans isn't followed.

## OFP and runway analysis

- Both are SimBrief's own text, kept as SimBrief laid it out, column for column, and sized to fit the width they are shown in: the briefing panel, a finished flight's Documents view and Operations' page for the flight, whether the side menu's panel is open or hidden. On a wide page the text stops growing at about the size it has in the briefing panel. Only a line wider than SimBrief's usual width scrolls sideways.
- Each opens with its name, Operational flight plan or Takeoff and landing report, and the release or report number and the time SimBrief issued it, where the text states them.
- Download PDF saves SimBrief's own PDF of the plan, under SimBrief's file name, not a copy the app makes. SimBrief keeps it only for a while, and the app says so when it's gone. The runway analysis has no PDF of its own: SimBrief's OFP PDF carries it, so it offers the same one.

## Discord briefing

At check-in the captain gets a Discord DM with:

- the flight, route and aircraft;
- the estimated out/off/on/in schedule and block time;
- departure ATIS, METAR and TAF exactly as published;
- a special load summary pointing to the NOTOC;
- a link back to the flight;
- the OFP attached when the flight came from SimBrief.

See `platform-rules.md` for the other messages.

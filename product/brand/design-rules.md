# Design rules

Rules that make dozens of views, modals and components look like one app.

Last reviewed: 2026-12-05

Colours, fonts and the logo live in `identity.md`.

## Goal for launch

One consistent, capable-looking app. The biggest pre-launch gap is inconsistency, not missing features.

## North star: "The Flight Plan"

The interface reads like the paperwork of a real operation: a flight plan, a loadsheet, a fuel log. Exact figures, labelled units, visible subtotals, nothing decorative between the reader and the number. The document *is* the interface.

- **Trust the numbers.** Weights, fuel and times are the product. Show them exactly, with units and with the derivation visible (build-ups, subtotals, running totals).
- **Earned familiarity over novelty.** Tabs, side nav, tables; modals only when nothing inline works.
- **Density with legibility.** Hierarchy and rhythm carry density, not whitespace alone.
- **Role-appropriate surfaces.** Each role sees only what it acts on.
- **Procedural realism, not theatre.** Realism comes from correct workflow and terminology.
- **Minimal but rich.** Every screen should feel thought-through, never empty.

Rejected: the flashy gamer or sci-fi HUD (neon, glows, aggressive dark mode, fake-cockpit skeuomorphism), and playful consumer-SaaS softness.

**Rolling out: tinted cards.** The cards are moving to a new design, one at a time, starting with the Crew card. A tinted card keeps everything above and adds depth and a human touch: a faint indigo tint across the card, people shown as faces, a small flat illustration where there is room, and a side panel that holds the full list behind the glance. See Tinted cards below.

## Components

Use the app's defined button and badge styles. No one-offs.

| Button | Use |
| --- | --- |
| Indigo | The one primary action on a view or tile |
| Alternative | Secondary |
| Subtle | Low-emphasis links ("History", "View all") |
| Light | Neutral chip-like action |
| Warning | A step the pilot must do by hand because automation can't, e.g. reporting takeoff while automatic detection is unavailable |
| Red | Destructive only |

| Badge | Meaning |
| --- | --- |
| Success | Finished |
| Warning | Pending, in transit |
| Info | Dead-head |
| Gray | Automatic, neutral |
| Indigo | Performing flight |

Badges are pills: uppercase, bold, 12 px, a tint background with saturated text, always with a word.

## Colour

- **The Rare Accent Rule.** Indigo appears on at most 10% of a screen: actions and the one current selection. If two things on a panel are indigo, one is wrong.
- **Signal, not decoration.** Colour always means state, status or action. Gray does the structural work.
- **Never colour-only.** Every status colour is paired with a word or icon; warnings and errors use bold text, icons or modals. A red border with no label is not a message. The one exception is the system readings at the foot of the sidebar and in a flight page's header: each is only its name in the colour of its state, green when it's fine, so a group of them fits on one short line. Pointing at a reading names its state, and screen readers read the state out.
- **Integration brand exception.** A third-party integration may use its own hue on its own marks only (glyph, avatar ring), never on actions, text or surfaces. Discord is the only one today.
- **Depth tint exception.** The faint indigo tint on a tinted card and its side panel is atmosphere, not signal: it marks no state, action or selection, so it doesn't count toward the 10%. It stays faint enough that the card's real indigo, its opener and the flight deck's faces, still reads as the accent. A card is never tinted to say something or to stand out from its neighbours.

## Typography

- **Tabular Figures Rule.** Any number a user compares or sums is set in the mono font with tabular figures, right-aligned in columns, unit suffix smaller and muted.
- **Micro-Caps Rule.** Uppercase tracked text (at least 0.06em) for section, card and group headings, column keys and badges; never for a figure's label, and never for reading-length text.
- **One label style for figures.** Every label that names a figure or value, whether above it, beside it in a row or after a count, is small, muted sentence case ("Leg burn", "Report time", "Block fuel"), across the whole app, so no panel mixes it with uppercase. The unit sits beside the figure ("0.49 t"), never in the label. The same figure has the same name on every surface (MFOB, ISA dev, AFOB, ΔEFOB). Abbreviations keep their capitals (GS, V/S, ZFW). Three places keep uppercase on purpose: the lifecycle track's phase names, which name a phase rather than the time under it; the Runway and Parking stand panel headers, which carry their value on the same band; and the NOTOC form, as on paper.
- **Wordmark Rule.** In prose the name is **MyPreflight**. As a logotype it is **mypreflight**, lowercase, `my` regular and `preflight` bold.
- A fixed type scale, never fluid:

  | Role | Weight, size |
  | --- | --- |
  | Display (flight titles, and page titles on phones) | 700, 30 px |
  | Headline (panel sections) | 700, 20 px |
  | Title (cards, groups) | 600, 16 px |
  | Body | 400, 14 px; prose capped at 65–75 characters a line |
  | Label | 700, 12 px, uppercase, 0.08em tracking |
  | Data | Mono 500, 14 px, tabular |

- Every size is a step on one standard scale: 12, 14, 16, 18, 20, 24 and 30 px, and larger steps for display figures. Nothing sits between two steps.

## Surfaces and spacing

- **Flat Surface Rule.** Panels are separated by a 1 px border and a one-step tonal change, never a drop shadow. The only sanctioned shadow is a modal lifting off its backdrop. The faint card shadow still in the app is legacy. A tinted card's gradient is a fill, not a lift: it stays flat and takes no shadow.
- **Page in a panel.** From tablet width up, the sidebar and a thin frame around the window are one surface, white in light mode and the cards' dark gray in dark mode, and the page sits in a rounded panel inside it, on the gray the cards always sat on. The frame is 8 px wide, and the panel has a 1 px edge. A map that fills the page, on the Tracking view or expanded, fills the panel and follows its corners. Phones have no frame: the page fills the screen.
- **Bars around the page.** From tablet width up, a top bar above the page panel holds the page's own context on the left and the account button, with the pilot's initials, on the right. On a flight page the context is the flight on one line: fin, flight number, airports, cities with block time, registration and aircraft, and the Briefing and Tracking switch. On a finished flight it is the way back to Flight history, the same line without the block time, the date it was flown, the Closed badge and the History and Documents switch; the cities give way first when the line runs short. On the dashboard it is the greeting. On every other page it is the page's title, or its path when the page sits inside another (see Path), with the page's own buttons at the right end beside the account button. Everything in the top bar is set at 14 px, the title and the last step of a path semibold, and its buttons are the small size. The account menu holds Settings, the Discord community, a Light, Dark and Auto switch and Sign out. A bottom bar under the panel holds the page's actions and takes no room when the page has none. The sidebar ends in the page's readings, the app version and What's new. On a flight page the readings are two lines: MyPreflight's own systems, AOC and ADS-B, and below them, for a pilot with the GSX integration on, the pilot's own: XPNDR, SIM and GSX (see `../transponder.md`). Phones keep their bottom navigation; a page keeps its own header at its top, its title at display size or its path, and its bottom bar contents sit at its end.
- Radii: cards and the page panel 16 px; modals and inner data panels 12 px; buttons and inputs 8 px; pills full.
- Padding: cards 20 px, inner panels 16 px; containers 16, 20 or 24 px by density; 16 px gap between blocks.
- Empty state: a quiet dashed placeholder on Gray 50, with a hint that says what will appear and when (e.g. "Close your first flight and your statistics will appear here.").
- Between flights: a dashboard card that still has something true to show keeps its working shape instead of a placeholder. The current flight card shows the airport the pilot is at, the stand, the aircraft and a running time on the ground. A card with nothing to show yet is a calm, centred empty state: an outline icon on a quiet tile, a short title, one line saying what will appear or what to do, and at most one small action. With no flight in progress and nothing scheduled, the next flight card asks for the pilot's first step this way, with an indigo tile and a small primary button. Without a SimBrief ID it reads "Add your SimBrief ID in order to import your first flight plan." and the button opens the SimBrief connection right there, then the import. With an ID the button imports. While a flight is in progress it reads "Awaiting dispatch", with the departure filled in when it is known and dashed slots for the rest. The placeholder stays for when the pilot's location is unknown.

## Interaction and accessibility

- WCAG 2.1 AA in both themes. Body text at 4.5:1; never Gray 400 or lighter for body text on near-white tints.
- Every control ships default, hover, focus, active and disabled states. Focus is a visible indigo ring.
- Motion only conveys state: 150–250 ms transitions, a little longer for a panel entering the screen, and the system's reduced-motion setting is honoured. The one exception is the GSX drawing, which loops while its switch takes effect.
- Floating panels (the fix card, Map options) grow from the point nearest what opened them and retreat to it when they close, as modals do. With reduced motion on, they only fade.
- Side panels slide in from the right edge and back out when they close, the exit quicker than the entrance. Back closes one at once. With reduced motion on, they only fade.
- Inputs use floating labels. Errors appear as a message below the field, never as a red border alone.
- **Confirm before a step that can't be undone.** The dialog names what happens next ("AA4912 moves to Taxiing in"), its confirm button repeats the action by name rather than "OK", focus doesn't start on the confirm button, and a failed request keeps the dialog open with the error. A step that already opens its own form gets no second confirmation.
- **Icon-only buttons say what they do.** A visible tooltip on hover and focus, not the browser's delayed hint; a copy action confirms in the same tooltip ("Tracking link copied"). On touch screens every icon button is 44 px, including a link styled as a button.
- **Views switch in place.** Moving between Briefing and Tracking cross-fades what lies beneath the flight cards while the cards hold still and the switch slides across; the map stays loaded between visits so it never redraws from blank.
- **A blocked action says why, next to it.** Keep the button visible but disabled, and put the reason and a link to the fix beside it. Never hide the only explanation in a tooltip on a disabled button.
- Tabs use the underline style; an overflowing row of tabs scrolls horizontally rather than wrapping.
- Light and dark themes both ship and follow the operating system automatically.

## Layout

- Phone and tablet layouts are checked for every view; the app is a second screen beside the sim.
- Lists work from a 390 px viewport without horizontal scrolling. Secondary lines hide on small screens; nothing else does. A table with too little room for all its columns drops its least needed ones (a fleet's livery and cabin layout) rather than scroll sideways, and brings them back when the room returns, such as when the sidebar folds away.
- A whole row is a real link (new tab, copy address and modified clicks all work), with in-row controls as the exception.
- Lists are exposed as lists, and each row has one accessible name (e.g. callsign, route, status), not four unlabelled fragments.

## Signature patterns

- **Fuel build-up.** A vertical ladder of mono figures in the flight plan's order: trip, contingency, alternate, final reserve → minimum takeoff fuel → additions marked "+" → takeoff fuel → "+ Taxi" → block fuel. Each step is one ruled line with the same spacing, and every figure has its time beside it. No tank gauge. It's the good example of high-value information shown well: fuel in tonnes and minutes.
- **Fuel on board chart.** One axis in tonnes against time since takeoff. Planned fuel is a solid indigo line, minimum fuel a dashed orange line, reports teal dots, and the projection a dotted teal line ending in a hollow dot, so measured and projected never look alike. The top of climb, equal-time points and top of descent are dashed marks; in flight the past is greyed behind a "Now" line. Labels sit on a halo of the background so lines never cut them. Pointing at the chart shows a crosshair with the fix, its time and its fuel.
- **ETP sector.** The ETP sector fuel plan is the one section with a tinted wash, a pale sky-to-indigo gradient, and the chart shades the same stretch. It marks a stretch of the flight, not a state, so it carries nothing a pilot must read, and nothing else takes it.
- **Flight list row.** Four columns, at most two lines each:

  | Column | Primary line | Secondary line |
  | --- | --- | --- |
  | Date | ICAO-style off-block date (`19AUG`; the year only when it isn't this year) | Off-block time in UTC (`06:20z`) |
  | Flight | Callsign, the visual anchor | Registration |
  | Route | `FRA → MUC` | Airport names |
  | Trailing | Block time (finished) or status (upcoming, live) | Air time (`air 1:32`) |

- **Path.** A page inside another names every step from the list down to it: Operators › American Airlines › Fleet › N767CX, Airports › EPWA › Runways, Airports library › EPWA › Gates, Rotations › BOS-PHL-BOS 2026-01-01. A flight's path starts with the list that holds it at that moment: Flight plans before check-in, Current flights until it closes, Flight history after. Every step but the last links back up, so pages carry no back buttons of their own; on a phone the header's back arrow does that too.
- **Dense table.** Operations tables (fleet, rotations, cabin layouts, cargo holds, delay reviews) keep their rows tight: 12 by 10 px cells, at most two lines a row, the column keys in micro-caps on a gray band, identifiers at 14 px, and a chevron at the end of the row instead of a "View details" column. A fleet row reads the registration over the aircraft type, the state, the SELCAL, the wake and approach category over cruise speed and ceiling ("Heavy · D" over "Mach 0.84 · 43,000 ft"), the base as its code over its name, the livery and the cabin layout. A 14-aircraft fleet shows 13 rows at once on a 1440 by 900 screen.
- **Loadsheet form.** An operational weight build-up (dry operating → zero fuel → take-off → landing) with limit-aware validation, shared by the preliminary and final flows. The final flow opens with what changed since the preliminary loadsheet, as before → after with the difference ("Passengers 296 → 294 −2"), updating as the pilot types.
- **Lifecycle track.** The flight page shows the flight's six phases on one track, each with the time it began: check-in, boarding, taxi out, cruise, taxi in and offboarding. Cruise is always the widest, because it is the longest part of every flight; the others share the rest equally, so the track keeps its shape. The current phase is highlighted and fills as it progresses. A closed flight shows every phase done.
- **Next-step panel.** The next action on the flight page is a question with one button ("Is boarding complete?", "Airborne?"). While automation is watching, the panel says what for, and the manual button steps down to an outline. When GSX is set to start the step, the panel names it with no question and no button ("Board passengers"), and the manual start waits behind "Didn't work? Troubleshoot".
- **Deviation in words.** A time compared with its schedule reads "+20 min late", "5 min early" or "On time", never a signed number alone.
- **Fuel against the plan.** An actual fuel figure sits next to its difference from the plan's EFOB, labelled "ΔEFOB" ("−0.42 t"), with "AFOB" for the figure and "Report time" for when it was read. Below the plan both are a pale amber, and above it a pale green, quiet enough to read as a hint rather than an alarm. Below the minimum fuel for that fix they turn bold red, with a warning sign reading "Below minimum fuel". The same colours apply wherever the figure shows: the fix card, the nav log and the fuel card's list of reports.
- **Nav log.** The plan's fixes in flown order, in one dense table under a gray band of column keys, each unit in lowercase beside its key ("AFOB t", "Dist nm"). Every column is as narrow as its figures, and the fix name takes the spare width, so a three-letter airway never gets a wide column. Times, distance, fuel and burn hold two lines, the larger figure on top and the smaller muted below: ETO over ETE, the distance flown over the leg from the previous fix, AFOB over EFOB, ABRN over PBRN. ETO counts from the planned takeoff until the aircraft is airborne, then from the real one, and always equals the takeoff time shown plus the ETE shown. AFOB and ABRN show a muted dash until a figure is saved. ABRN counts down from the final loadsheet's takeoff fuel once boarding is finished, and from the plan's before then. In flight, each row's AFOB is a field: pointing at it outlines it like an input, and clicking it opens the fuel report for that fix. No fix is picked when the nav log opens. Clicking anywhere else on a row unfolds that fix's details within the table's width, laid out like the fix card: the fuel report across the whole line, with its button at the right end while reporting is open, then the fix's figures in columns under it, including MFOB and the FIR with its name, leaving out what the row already shows. The wind and temperature by level read as the fix card's table, highest first and with the planned level shaded, in two halves side by side when there is room. The fixes run as one list with no stage headings; the top of climb and top of descent rows, "(TOC)" and "(TOD)", are shaded gray to mark where cruise starts and ends. Altitudes read "FL330" from 18,000 ft up and "11,000ft" below, the "FL" and "ft" smaller and muted. The first and last rows are the airports, named with their assigned runway as one designator ("KBOS22L", "EDDF07C"), or the ICAO code alone until a runway is assigned. In cruise, the fix where the plan starts a step climb carries "(S/C)", the same fix the filed route puts the new level on, and the next row shows the new level. Fix, altitude, ETO and AFOB always show; ABRN, airway, distance and wind join as the table gets wider, so it never scrolls sideways, even in the side panel on a phone. In the briefing's side panel the panel is as wide as the table's figures, so a short route leaves no empty band.
- **Route ends.** At the top of the nav log's side panel, two cards, Departure and Arrival, each with the airport's ICAO code, the runway assigned to it (a dash until one is) and the SID or STAR the filed route names, the same procedure the route card shows.
- **Entry in a dense panel.** Where figures are packed tight, a form doesn't sit inline. A small outline button below the figures opens a modal. The button names the action ("Report", then "Update" once a figure exists), and the modal's title names the feature, then the object ("Fuel Report / CMK fix"). When a section's figures come from somewhere the pilot might not assume, its heading names the source ("Fuel · Flight plan").
- **GSX drawing.** Each automatic GSX switch carries a schematic plan view of the aircraft at the gate: nose left, jet bridge on the left front door. Boarding fills the cabin from the rear as passengers reach their rows, and deboarding empties it from the front. It moves in indigo only while the switch takes effect, and otherwise holds still in gray.
- **Vertical profile.** A flight's altitude over time in UTC, filled in indigo, with its ground speed as a grey line and the planned altitude from the nav log as a dashed indigo line, so the climb, any step and the descent read against the plan. Taxi out and taxi in are shaded. Altitude is in flight levels on the left, ground speed in knots on the right. It sits under the map on flight history and, for a flight in progress, on the Tracking view, where the plan is drawn from the expected takeoff and the flown part grows as positions arrive. Pointing at it, or stepping with the arrow keys, marks that moment and moves the aircraft on the map there, with its telemetry beside the chart; leaving it shows the highest altitude and ground speed on a finished flight and the latest reading on a live one. The reading keeps its width, so marking a moment never moves the layout.
- **Zooming the profile.** The time axis zooms, so a nine-hour flight's climb or descent can fill the chart. The wheel or a trackpad pinch over the chart zooms around the pointer, two fingers pinch on a touch screen, and dragging or a sideways scroll pans a zoomed chart. Three joined buttons beside the reading zoom out, zoom in and show the whole flight again, each disabled when it would do nothing. With the chart focused, + and − zoom around the marked moment, 0 shows the whole flight, and the arrow keys pan the chart along with the marked moment. The narrowest view is five minutes. A chart showing the whole flight never holds the page's scroll.
- **Briefing by phase.** The briefing reads in the order the flight happens: one tab per phase, opened on the current one, marked Now, with the finished ones marked Done. A phase page sets its cards in up to three columns that follow the width, so a large monitor shows three, a laptop two and a phone one. Long documents open in a panel that slides in from the right over the view the pilot is on; Back or Escape closes it and returns focus to what opened it.
- **Airport card.** Each end of the flight is one card, two columns wide: Departure airport on Preflight, Arrival airport on Arrival. The weather sits on the left: the source switch, the METAR, the TAF with each change group on its own line, and the ATIS. The stand and runway sit on the right in the order the aircraft meets them: stand, then runway, at departure; runway, then stand, at arrival. Designators are large mono figures, and each figure reads value first with a small lowercase caption under it. An empty value reads "Not assigned" beside a dashed outline, and once it can no longer change, the card says since when ("Cannot assign after check-in"). The columns stack when the card is narrow.
- **Picking on the airport map.** Stands and runways are picked from a list beside the airport map, and a pick on either side selects. A picked runway shows the departure path from its far end, or the approach to it. Picking a stand from the list glides the map to it, and a stand with no position says "Not on map". On a phone the stand search sits above the map, and the map hides while a search is typed, so the matches sit right under the field.
- **Documents.** The NOTOC is read digitally and downloads as a PDF laid out like the IATA-style paper form: numbered columns, ruled boxes, black on white, no hazard marks or colour. A NOTOC longer than one sheet continues on numbered sheets: each names the flight at its top, a table carried over repeats its headings, no row or short table is cut between sheets, and the signatures come last. The digital NOTOC keeps its rows dense: the class, the name and code, the quantity line in mono, the position and ULD on the right, and the emergency response code as a small button that opens the drill.
- **Load on the loadsheet.** The loadsheet's figures sit in one compact row; below them the load in each compartment adds up to the deadload with a ruled total, and the cold chain follows, marked advisory.

## Tinted cards (rolling out)

The new card design, rolled out across the app card by card. A card takes it when it sums something up and has a fuller view behind it, above all a group of people. Each card moves when it is reworked and stays flat until then; one card never mixes the two.

Moved so far: the Crew card, on the Preflight briefing, the Operations loadsheet and flight history; the Passengers card, on the Preflight briefing.

- **Surface.** A faint indigo tint runs across the card from its top-left corner, in both themes, on the usual rounded corners and thin border. Inner tiles are white at 80%, so the tint carries through them. Pointing at the card darkens its border a step.
- **Anatomy, top to bottom.** A header with the card's name in small caps and its headline figure at the right ("22 on board"). The lead row: the one in charge as a portrait, with their name and a role line ("Captain · In command"), and the illustration at the row's end. The detail, as tiles side by side, stacked when the card is narrow. A footer under a thin rule, with one named secondary fact on the left ("Purser Sabine Wolf") and the opener on the right.
- **When a figure leads.** A card about a count rather than a person, such as Passengers, leads with the figure instead of a portrait: the total, large, over a line saying where it comes from ("on the final loadsheet"), with the illustration at the row's end. Its tiles hold one figure each with its share beside it ("Economy 212 72%") and a small drawing of what they count at the end; they stay two to a row at any width, and a long name wraps. When there is nothing to split, a dashed box of the same height holds the faded drawings and says so.
- **Change markers.** A figure on a final document that has a preliminary beside it says how far it moved, right after the figure and smaller than it: +4 in green or −3 in red. The sign carries the meaning, and the colours never tint a surface. A figure that held takes a light gray equals sign.
- **The whole card opens.** The opener names what it opens ("Crew list") in small indigo caps with a chevron, and the whole card is its target. Nothing else on the card is a control, except the Preliminary and Final switch on a card that reads a loadsheet, which sits at the header's right. Its focus ring follows the card's own corners.
- **Faces.** People are shown by their initials in round tiles, never as photos or generic person icons. The flight deck is in pale indigo and the cabin in gray. The one in charge is a large portrait with a thin ring. The rest stack in groups of at most four overlapping faces; past four, three faces and "+N". An empty seat is a dashed circle with what's missing in words ("Not checked in", "Captain only", "None assigned"). The names are always written out beside the faces.
- **Illustration.** At most one small, flat illustration of what the card holds, drawn from the app's own grays with no photos, 3D renders, fades or shadows. The figures stand in a rounded, pale indigo plate and rise out of its top edge, so they end cleanly instead of fading into the card. It shows only what is true: the Crew card draws the captain, a first officer only when one is rostered and a flight attendant only when the cabin has crew, and nothing before the captain checks in; the Passengers card draws up to three seated travellers, none on an empty flight, and a fold-down jump seat for each supernumerary on a freighter. It is decoration, never the only place a fact appears. It keeps at least 16 px clear of the rows around it, leaves when the card is too narrow, and never cuts the text beside it short: a long name wraps instead.
- **Side panel.** The card opens its full list in the same side panel as the briefing's long documents, tinted like the card. It slides in from the right edge and slides back out when Escape, the backdrop or its close button closes it; Back closes it at once, and with reduced motion it only fades. The crew list leads with summary tiles ("Crew 4 + 16", "Souls on board 355"), then sections in small caps, then each person as a face with their name and role line. The PIL keeps its own layout under the tint.
- **Loading and failure.** While loading, the card shows its own shape in gray, pulsing unless motion is reduced. A failed load is one line with a warning sign that says how to recover.

## Drawings: seat maps and cargo holds

- Draw from the data's own geometry, one deck at a time, with clear deck switching. Never use a provider's images.
- Seat maps are schematic and say so; spacing between cabins may be compressed. Holds are drawn nose to tail, with the deck width the aircraft really has.
- Seats and positions never shrink below a usable hit size; the drawing scrolls horizontally instead.
- Meaning is never colour alone: heating, ventilation and door side carry text or a marker.
- Every drawing has a table equivalent, available to every reader, not only to assistive technology.
- Absence is stated plainly and by kind ("not catalogued" vs "provider unreachable", "type not curated" vs "request failed"), never shown as an error or an empty drawing.

## Maps

- **Colour roles:** indigo for the tracked flight's own elements (planned route, endpoint labels, airport boundary, assigned runway, aircraft); orange for terminals and gates; green for parking stands; red for diversion endpoints. No other hues, apart from the ETOPS and oceanic track colours below.
- **Airport labels:** indigo text on a crisp contrast halo (dark halo on dark tiles, light on light), no card, no anchor dot. IATA only until terminals and runways appear.
- **Progressive detail by zoom:** boundary first, then terminals and runways, then gates and stands.
- **Markers:** gates as orange chips with a mono designator; stands as green dots, filled for the assigned stand and hollow for the rest. Never teardrop pins.
- **Runways:** a real-scale asphalt ribbon built from the runway's real width.
- **Routes:** every route line follows the great circle, never a straight line between two points. That covers the planned route between its waypoints, oceanic tracks, rotation legs and diversions. A route stays one line across the date line, and a map fits the whole curve, not only the airports. The planned line is thin, dashed and beneath the altitude-coloured flown track.
- **Many flights on one map:** each flight is a grey line, its recorded track or, when nothing was recorded, its great circle dashed. The flight pointed at, in the list or on the map, turns indigo with its two airport labels, so only one thing on the map is ever indigo. Opening a flight keeps the globe: it flies to the flight while the list slides away and the flight's cards slide in.
- **Order:** the aircraft marker always sits above every label and marker.
- **Telemetry:** altitude, ground speed, track and vertical rate as compact small caps; beside the vertical profile on the Tracking view and flight history, for the moment you point at or, on a live flight, the latest; in the map's bottom bar on the Tracking view while the flight has neither a planned route nor a position; centred in the map top bar elsewhere, hidden when there's no room.
- **Maps under cards:** a map that runs behind floating cards centres within the part left visible below them. In cruise the Tracking view fits the whole filed route and the aircraft into that space.
- **Recentring:** corrections from data arriving or layout settling are instant; the map glides only when what it follows changes (a new phase, a different follow choice). Panning stops following and switches Map options to Manual; the map stays where the pilot left it and never returns on a timer. Zooming keeps following, at the zoom the pilot chose. Stepping to a fix or centring on it in the fix card glides there and stops following, as panning does.
- **Projection:** every route map draws on a globe or flat (Mercator), and opens on the globe. Each map remembers the pilot's choice, and switching keeps the same place and zoom. The dashboard's current flight card, and the on-the-ground card that takes its place between flights, are always a globe. The globe always fills most of the map and never shrinks to a small ball; it stops zooming in at apron level.
- **Map options:** projection and mode first. Auto follows the flight phase; Manual adds what to follow, flight data (great circle, filed route, ETP rings: shown, dimmed or hidden, greyed out when the flight has none) and static data (runways, terminals, gates, stands: all, assigned or off). Airspace (FIR boundaries, North Atlantic tracks and Pacific tracks, each shown, dimmed or hidden) is hidden by default and, like flight data, doesn't follow the flight phase.
- **Route labels:** fix names sit beside their fix at 70% strength with a crisp halo, so they read above the basemap's place names, and turn solid when the pilot points at the fix or the name. Each ETP ring carries its value and airport, for example "60 min (EKCH)".
- **Pseudo-fixes:** top of climb, top of descent and equal-time points are not fixes, so their names are in brackets: "(TOC)", "(TOD)", "(ETP)". The ETOPS plan's entry, equal-time, critical and exit points are drawn exactly like fixes, as "(ETP IN)", "(ETP)", "(CP)" and "(ETP OUT)".
- **Fix card:** on the Tracking map, clicking a fix's dot or name opens its plan at the top right, below the floating cards, on both projections. It stays open until the pilot closes it, and hides while the flight route is hidden. Its figures sit in four sections that fold from their headings. Meta (position, FIR, MORA, tracks), Flight fix (tropopause, ISA deviation, altitude, wind, ETE, distance from the last fix and from the start) and Fuel (EFOB, MFOB, burn to this point, leg burn) share four columns, each label above its figure, so the columns line up down the card and the whole card fits on a laptop screen. On a narrow phone they drop to two columns. Fuel's heading reads "Fuel · Flight plan", because those figures come from the plan. In cruise, a row below them holds the actual fuel, its difference from EFOB, the time it was read, and the Report button (see Entry in a dense panel). Wind and environment (each level's wind and temperature, highest level first, with the fix's planned level shaded and marked "plan") starts open when the planned level falls between the forecast's levels, where the fix's own wind and temperature fill that shaded row, and folded when the planned level is one of the forecast's. A section folded or opened by hand stays that way while the pilot steps through fixes. While folded, its heading stays pinned to the card's bottom when the window is too short to show the whole card. Fuel flow stays in the nav log. The FIR reads as its code and the name the map labels it with, such as "EGGX SHANWICK OCEANIC". Arrows step through the nav log's fixes, so ETOPS points are skipped, and each step centres the map on the new fix at the current zoom. A centre button does the same and zooms in. Both aim at the part of the map the cards leave visible, which on a phone is below the card.
- **ETOPS colour:** the ETOPS layer (rings, their titles and the ETP names) has its own blue, apart from the grey fixes and the indigo route: sky in light mode, a muted steel blue in dark mode, where a bright sky glares.
- **FIR boundaries:** grey dash-dot lines, so they don't read as the basemap's evenly dashed state borders. Zoomed out, each FIR shows its ICAO code in its middle, large and quiet. Zoomed in, the code (bold) and name run along the boundary on the FIR's own side, as on an enroute chart, so a shared border carries both names, for example "EGGX SHANWICK OCEANIC" facing "LPPO SANTA MARIA OCEANIC". While FIRs show, the basemap's own labels are hidden. On the globe the boundaries run through the poles.
- **Oceanic tracks:** North Atlantic and Pacific tracks look the same: westbound tracks are amber and eastbound tracks teal, softer in dark mode. The two systems never share an ocean, so they need no colours of their own, and each has its own Map options row, so a pilot crossing one ocean leaves the other off. A warm and a cool colour read as opposite directions at a glance, and no other map element uses either, so a track is never mistaken for the flight's own route or the ETOPS rings. A small key under the Map options rows says which colour is which. Each track's name ("E", "11") sits on its line, large, bold and upright, with arrows along the line pointing the way it is flown. Zoomed out, only the lines, names and arrows show; zooming in adds the fixes, then their names, in grey, because tracks of both directions share fixes. Only tracks in force now are drawn, and the next set appears on its own when it starts.
- **Oceanic crossing panel:** the levels the plan flies on its track are marked, in the track's own figures and on its row of the track message, so the pilot sees which of the published levels they hold. A mark never pushes the row's other levels out of line with the rows around it.
- **ETOPS diversion airports:** an airport that can't be loaded reads "Airport unavailable", muted, in a point's Diverts to list as in the suitability list, never a bare dash.
- **Tiles:** VersaTiles Positrino, Positrino Dark in dark mode, on every map, flat and globe, with English labels. One basemap for both projections beats apron detail: the vector data stops at zoom 14 and is drawn larger above it, and our own runways, terminals, gates and stands carry the apron. CARTO raster tiles are the fallback when VersaTiles can't be reached. In light mode the basemap's place names are drawn quieter than our own labels.

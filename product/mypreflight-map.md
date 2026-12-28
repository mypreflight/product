# MyPreflight Map

The airport map a pilot uses to find their way on the ground in the simulator: what it shows, how it looks, when each thing appears, and what the data can't give us.

Last reviewed: 2026-12-28

**Live** in the pinned airport drawer, on an airport's page in the Airports library, in the parking stand and runway pickers, beside an airport's records for Operations, on Taxi out and Taxi in with the pilot's own aircraft, on In cruise and Oceanic when the pilot chooses it, on the live map when a visitor asks for an airport, and for anyone at maps.mypreflight.io. Every other map follows Maps in [the design rules](brand/design-rules.md). The look was worked out on Warsaw (EPWA), Frankfurt (EDDF) and Hong Kong (VHHH). What isn't built yet says so.

## What it is for

- MyPreflight Map is for pilot navigation: which taxiway leads where, where to hold short, where the stand and the gate are, which way the runway lies.
- Not every map becomes one. It is for the ground. The maps of a route show the airport as a dot with its code, the route and the aircraft, and nothing else of the airport: no outline, runways, terminals, stands or gates.
- There are two exceptions, and both only on request: either the full map or no airport, with nothing in between.
  - **In cruise and Oceanic:** the Filters have a Type switch. Basic, the default, is the map above; Professional draws MyPreflight Map at the flight's airport in view, under the route and the aircraft.
  - **The live map:** it shows airports as well as flights, each by its outline. "Show runways, gates and stands" on an airport's card draws that airport as MyPreflight Map, under the aircraft.
- It looks like a printed airport chart: flat, quiet colours, black runways, yellow paint. No glows, no shine, nothing decorative.
- A symbol beats a label. Text appears only where it helps and only where it fits.
- It has a light and a dark version, with the same shapes and the same meaning.
- What OpenStreetMap doesn't hold is left out, never guessed. A missing de-icing pad never means "no de-icing here".
- Like everything in MyPreflight, it is for flight simulation only.

**Open:** whether In cruise and Oceanic also have to show it on the globe. There, choosing Professional leaves the globe, and choosing the globe goes back to Basic. The live map shows it on the globe too, because an airport is small enough to look flat there.

On Taxi out and Taxi in it shows the pilot's own aircraft moving, live from the Transponder, and the way it has taxied. The trail is wider than the painted centre line and lies over the runways too, so it is always seen. The map follows the aircraft until the pilot moves it, and Follow brings it back.

## Where it shows

- **An airport's page in the Airports library:** the map is the page. It fills the whole view, and one panel lies over it with a tab each for Info, Weather, ATIS, NOTAMs, Runways, Terminals, Stands and Gates. It opens on Weather. Info says what [type](platform-rules.md#airport-data) of airport it is, its passengers a year with the year and the source, and today's sunrise and sunset, as on MyPreflight Maps; the local time is in the panel's header. The airport is fitted beside the panel, never under it, and the map stays where the pilot left it while the tabs change. On a narrow screen the map stands above the panel.
- **The pinned airport drawer:** beside the airport's weather, ATIS and NOTAMs.
- **The parking stand picker:** the stands are their names on the map. The one picked is tagged, with its stand line, jet bridge and the taxiways around it.
- **The runway picker:** the oval at a runway's end picks it. The runway picked is tinted as the flight's own and its oval turns indigo.
- **Operations' airport pages:** beside the runways, terminals, stands, gates and NOTAMs.
- **Taxi out and Taxi in,** with the aircraft on it.
- **In cruise and Oceanic,** as Professional.
- **The live map,** for an airport the visitor asks for, on the globe and on Mercator. The airport is framed under its card and stays drawn until hidden, even once the card is closed. Aircraft and the picked flight's path lie above it, and pressing the airport brings its card back. One airport is drawn at a time, the one nearest the middle of the view. It shows the airport only: no runway in use and no closures.
- **MyPreflight Maps,** at maps.mypreflight.io: the map on its own, open to anyone. See below.
- **It turns** on an airport's page, in the pinned airport drawer and on Taxi out and Taxi in, as on MyPreflight Maps: with two fingers, or by dragging sideways with Ctrl held. Names stay level, the wind's arrow turns with the runways, and a compass shows while the map is turned and brings north back up. At takeoff a turned map brings north up before the route's map takes over, which always has north up. Everywhere else north is always up.
- There is no second, plainer airport chart. Until the airport is ready to draw, the map shows none of it. An airport without imported ground detail is drawn the same way from its runways, terminals, stands and gates; In cruise and Oceanic show only its dot and code.

## MyPreflight Maps

A public site at maps.mypreflight.io that shows an airport on MyPreflight Map. It has no flights and nothing to edit. Someone who signs in also sees the weather, the NOTAMs, what is closed and which runways are in use; their own flight comes later. See [decisions](decisions.md).

- **One full-screen map** with a search bar at the top left. It opens on every airport we hold. Zooming in on an airport opens and draws it, and so does picking one, and a card under the search then names the airport and tells about it in four tabs. A round button on the card closes it. Each airport has its own link, such as maps.mypreflight.io/EPWA, and the IATA code works too.
- **Four tabs on an airport's card:** Info, Weather, ATIS and NOTAMs. Another airport opens on Info again.
  - **Info** says what [type](platform-rules.md#airport-data) of airport it is, under the icon the map gives it, and how many passengers it has a year, rounded, with the year and the source. An airport without a published count says nothing about passengers. Under that are the local time with its offset from UTC, and today's sunrise and sunset there. The sun's times are worked out rather than looked up, and are at most a few minutes off. Where the sun stays up or down all day, it says so instead.
  - **Weather**, **ATIS** and **NOTAMs** are for signed-in users, who find there what the Airports library shows: the METAR and TAF, the ATIS with the runways in use, each starting with the source they prefer, and the NOTAMs. An ATIS more than 4 hours old isn't shown on Maps at all. A button in each of the two names the source in use and opens a choice between the sources: AviationWeather, and atis.guru with the FAA, marked as real life, and SayIntentions AI, marked as realistic but not the same as real life. The choice is the account's own, so the app follows it. For a visitor each says so over a small drawing, with one line on what MyPreflight is, when sign-up opens (January 2027) and a Sign in button. At the launch the date gives way to signing up.
  - **Closures the map can't draw** are listed right under the tabs for signed-in users, whichever tab is open.
- **Signing in** goes through the app and comes back to the same airport and tab. A round button with the person's initials then takes the place of the sign-in button; on a phone it is always at the right end of the search bar. Its menu shows their name and email, then a link to the app and signing out.
- **It opens on the globe.** A button switches to a flat map and back, and the browser remembers the choice. The globe flattens as the pilot zooms in, so it is flat by the time an airport opens, and nothing jumps. The button is hidden while an airport is open. The globe always fills most of the screen, as on route maps, so on a phone its edge shows only when zoomed all the way out. A browser that can't draw the globe gets the flat map without the button, and the map on the homepage is always flat.
- **On a phone it works like an app.** The same search bar is at the top, and an open search takes the whole screen. With no airport open the map has the rest of the screen to itself. With one open, its card is a sheet at the bottom. A half circle on its edge, in line with the buttons over the map, hides the whole sheet and brings it back, pressed or pulled. The sheet comes up when someone picks an airport and stays hidden when the map opened the airport by itself, so the map keeps its room. It has no close button: an airport closes when the map zooms out or moves on, or when another is picked. At the top the map fades into the bar with the clock, in a browser and from the home screen alike, because iOS doesn't let a site draw there.
- **The map turns:** with two fingers on a phone, or by dragging sideways with Ctrl held on a computer. Names stay level and runway numbers turn with the ground. A compass shows while the map is turned and brings north back up, and picking an airport does too. Pinching to zoom doesn't turn the map by accident.
- **An airport's icon says how significant it is.** The shape is its [type](platform-rules.md#airport-data): a ring with a filled centre for an international hub, a filled circle for a commercial airport, a small ring for a local one and a diamond for one mostly used by business jets. The size follows its passengers a year: hubs are larger from 40 million, commercial airports from 10 million. Icons shrink far out, so the world stays readable. An airport without a type yet looks like a local one.
- **The most significant airports come first.** They keep their code where two have no room and lie on top where two overlap. Search results are grouped by type, each group under its icon, which is how a visitor learns what the icons mean: International hubs, Commercial airports, Local airports, Business jet airports, then More airports for those without a type. The grade Operations give an airport's data plays no part, and the site never shows it.
- **Every airport has its own icon**, never grouped into a number, however close two of them are. On the bigger map there are only the icons. From level 6 the ICAO code joins the icon, on the first side where it covers no other icon or code: below, above, right, then left. From level 9 the name joins the code, as in the stages below, and from level 10 the airport's runways take the icon's place.
- **The map opens airports by itself.** From level 10 the airport nearest the middle opens, within 12 NM, one at a time. Zooming out or moving on closes it. The map never moves on its own when it does this; it moves only when someone picks an airport or opens an airport's link.
- **A link comes down on its airport.** The map starts high above it and zooms in while the airport loads, so nobody watches an empty map. An airport still loading is waited for on the way, above the height where it is drawn. Touching the map stops it there, and the airport stays open. Only the link a visit starts with does this: an airport picked later is shown at once, and so is every airport for someone who asked their device for less motion.
- **An airport without taxiways** is still drawn, from its runways, terminals, stands and gates, with a line saying the taxiways aren't in yet.
- **There is no list of airports.** It only repeated what the map shows. Airports are listed as search results, once something is typed. The search covers every airport by name, city, country or code, wherever the map is.
- **A search that finds nothing suggests what was meant.** A small drawing of a map with a gap in it stands over up to five airports. For a code they are the ones with a single letter different, that letter in bold, and a key beside the typed one on the keyboard comes first. For a name they are the closest spellings. With nothing close, it says how many airports Maps has so far and offers to clear the search. Maps can't tell a mistyped code from an airport it doesn't have, so it only ever says the code isn't on the map.
- **Filters** for runways, terminals, stands and gates: four large boxes, each with how many the airport has, behind a button over the zoom buttons. On a computer they open beside the button and stay open while the map is used. On a phone they take the airport's place in the sheet, so they cover no more of the map. Gates start switched off, which leaves stand numbers more room. Someone signed in also has **NOTAM closures**, on at first. Turning them off leaves what the ATIS closes, a runway a hidden NOTAM closes never turns green as one in use, and they are on again at the next airport, so closed ground never stays hidden unnoticed. The app's airport map has the same switch.
- It draws the airport only: no runway in use, no weather, no NOTAMs and no flight.
- **It is on the homepage.** A section of mypreflight.io shows the live map close up on a stand area, with five airports to switch between and a field that opens any other on MyPreflight Maps. The map there shows one airport with its zoom buttons and credits, always with north up, and follows the homepage's theme. It is a picture until the visitor asks to explore it, and on a phone the picture opens MyPreflight Maps. Visits are counted on MyPreflight Maps only, never on the homepage.
- It looks like the app, in light and dark and at phone width, with a button that signs in with the same account. It says it is for flight simulation only, and names its author beside the map credits.
- **It is meant to be found.** Every airport has a page of its own that search engines can list, with its name, codes, runways and how many terminals, stands and gates it has. The ICAO address is the official one, and the IATA address counts as the same page. An airport added today gets its page overnight; its address opens the map straight away.
- **It can be installed** like the main app, with its own icon, splash and tab icon. The splash shows on phones and tablets only. A computer goes straight to the search bar, and the map comes up behind it. On a home screen it is called Maps.
- **A shared link previews the airport:** its ICAO code and its name, set large enough to read in a chat, beside a simplified drawing of the airport in the colours of the splash, always the light ones. The picture is an illustration, so it carries no credit; the page it opens does. The start page has a picture of its own, with runway 33 at Warsaw Chopin.
- **A change to an airport shows after about an hour.** The first visitor after that may still see the older map, for up to a day.

## Zoom

Zooming is smooth: the wheel and the trackpad glide to a stop anywhere, never in steps (see Zooming under Maps in the [design rules](brand/design-rules.md)). As the pilot zooms in, the airport builds up in five stages.

1. **Far out:** only the runways, in one contrasting grey, and the airport's label.
2. **Closer:** the airport's shape fades in and the label fades out.
3. **Closer still:** the infrastructure fades in (taxiways, aprons, buildings, terminals) and the runways turn to asphalt.
4. **Then:** taxiway letters, the long taxiways first.
5. **Close up:** every detail.

Each whole level doubles the scale. At level 16 one pixel covers about 1.5 m at Warsaw, which fixes all the others: maps that count their levels differently must match the scale, not the number. The map goes out to level 8.

| From level | What appears |
| --- | --- |
| 8 | Runways in the far-out grey, and the ICAO code |
| 9 to 9.4 | The airport's name fades in under the code |
| 11.3 to 11.8 | The airport's shape fades in while its label fades out |
| 12.2 to 13 | Everything on the ground fades in: taxiways, aprons, buildings, terminals, the control tower, runway designators. The runways turn from grey to asphalt |
| 14 | Letters of taxiways 400 m and longer, runway and taxiway centrelines (always together), VORs, stop bars as two lines, approach lights, de-icing pads |
| 15 | Every taxiway letter, stand lines, jet bridges, one-way arrows, crosses on disused taxiways, stopway chevrons, PAPI, windsocks, ILS antennas, de-icing pad names |
| 16 | Stand numbers, gate plates, terminal, apron and fire station names, holding point names, wingspan limits |
| 17 | Stop bars in full, all four painted lines |

An airport too large to fit the view at level 13 shows its shape and its ground that much earlier, so the map never opens on a half-faded airport.

## The label far out

- Furthest out it is the ICAO code alone, for example "EPWA". A little closer the airport's name joins it on a second line, "Warsaw Chopin". The IATA code is never shown.
- The code is bold and monospaced, 13 px. The name is 12 px, medium weight.
- Plain text: no glow, no card, no icon. MyPreflight Maps is the exception: there the label is smaller, 10.5 px, because many airports stand close together. It has a soft glow in the map's own background colour, light or dark, and stands beside the airport's icon until the runways are drawn.
- It is centred 6 px below the airport's outline. When the ILS barb points south, it moves above the airport, so the two never overlap.
- No airport code sits in the middle of the airport once its shape is showing.

## Drawing order

From the bottom up:

1. The airport's ground, then the grey shoulder around runways
2. Aprons
3. Areas under construction, disused taxiways, stopways
4. Taxiways, then de-icing pads
5. Hangars and other buildings
6. Stand lines, jet bridges, terminals
7. Stand numbers and gate plates, then terminal names, then building names
8. The ILS barb
9. Runways
10. Taxiway centrelines, one-way arrows, ILS and VOR symbols, approach lights, PAPI, windsocks
11. Taxiway letters and de-icing pad names
12. The far-out label
13. Stop bars, above everything

Three rules follow from this order:

- **Nothing ever hides a stop bar**, least of all a taxiway letter.
- The grey around a runway lies below the grey of the taxiways, so a taxiway joins the runway without a seam.
- Where runways cross each other, or a taxiway crosses a runway, it is one flat surface. No edge line runs across the crossing, and where two runways cross only the longer one's markings run through.

## Runways

- Real length, width and direction, as asphalt with white paint: threshold bars, touchdown zone, aiming point, centreline. A runway whose width nobody knows is drawn 45 m wide. A runway's painted start is its threshold, so a displaced threshold shows the pavement before it with yellow chevrons. Grass and gravel runways carry no paint.
- **Painted numbers** sit where they really are and read from the approach. They are bold: 27 m tall, 12 m wide, painted 4.2 m thick, starting 48 m from the threshold, and smaller on a runway narrower than 45 m. L, C or R sits between the threshold bars and the number. The centreline starts beyond the number.
- **Threshold bars** start 6 m in and are 30 m long. **Touchdown bars** are 22.5 m long, in groups of three, two, two, one and one, at 152, 457, 610, 762 and 914 m. The **aiming point** is 45 m long, 311 m from the threshold, on runways of 1,200 m and more.
- The designator oval with the course at each runway end and the length in metres and feet follow Airport chart in [the design rules](brand/design-rules.md). The length never covers a painted number.

- **A runway in use or yours** has the tint of Airport chart, green for the ATIS and orange for the flight's own, with a hairline outline in the same colour. The outline stays thin at every zoom. A closed runway is red and has no outline, not even when it is the flight's own.

- **Stopways** are grey with yellow chevrons every 30 m, and never look like runway.
- **PAPI** is four small lights, two red and two white, at its real place beside the runway, with no label. The colours are the standard "on glide path" picture, not a live reading.
- **Approach lights** are drawn light by light, white and red, each at its real place, 1.6 m across and at least 2 px, with a thin dark edge.

## The ILS barb

For the runway the pilot is approaching, the map draws the feather used on instrument charts.

- It starts at the threshold and reaches 9 NM out along the approach, opening 3° to each side, with a notch in its far end.
- The half on the pilot's right, flying inbound, is shaded orange. The other half is only an outline.
- Its label runs along it, always the right way up: "ILS | 325°" with the runway's course, then the identifier in Morse code, then the frequency and the identifier. What the data lacks is left out.
- Long on the screen (420 px) it carries the label twice, shorter (170 px) once, and shorter than that not at all.
- Choosing a runway fits the whole barb in view. **Not built yet.**
- In the app, the runway is the flight's arrival runway.
- Its colour will follow the runway's status, see [Open, closed and too narrow](#open-closed-and-too-narrow). Orange is the barb without a status.

## ILS antennas and VORs

- **Localizer:** a row of antennas across the runway's extended centreline, at its real place and direction, 36 m wide.
- **Glideslope:** a small mast at its real place beside the runway.
- **VOR, VOR/DME and VORTAC:** the standard chart symbols, a hexagon with a dot, in a box for the DME, with three blocks for the VORTAC. They are often outside the airport.
- Pointing at one opens a small card in the app's own tooltip style: its name and runway in bold, such as "Localizer 33", then its identifier and frequency in grey, such as "WA · 110.30 MHz". No label stands on the map.

## Taxiways

- Real taxiways with their real letters, from OpenStreetMap.
- **Taxilanes,** the routes between the stands, are taxiways like any other: the same line, width and letters. Pilots need them to find their stand.
- **Width:** 23 m for a taxiway with a letter, 15 m for a connector without one, and never thinner than 1.5 px.
- **Smooth:** bends are curves, and the inside corners of junctions are rounded, T-junctions and runway entries included. Straights don't wobble. Smoothing moves a line by 6 m at most.
- **Centreline:** yellow, 0.9 m wide, curving out onto the runway as real paint does.
- **Coloured taxiways** keep their colour. Where an airport paints a taxiway blue or orange, such as N BLUE and N ORANGE in Frankfurt, its line and its letters are that colour. Yellow, blue, orange, green and red are supported.
- **Letters:** bold 12 px on a dark, square-cornered plate, like a taxiway sign. They repeat about every 320 px along a long taxiway, so any part of it can be read without panning.
- **Finding a place:** a letter goes as near the middle of its taxiway as it can, clear of, in this order of importance: stop bars, holding point names, runway designators, other letters, runways, and intermediate holding lines. Places are worked out again at each zoom.
- **Picking one out:** clicking a letter turns the whole taxiway indigo and its plate indigo with white text.
- **Wingspan limit:** where one is mapped, it follows the letter on the plate, smaller, such as "L ↔ 36 m".
- **One-way taxiways:** solid notched arrowheads on the centreline, in the line's own colour. Each is 13 m long and at least 13 px, about every 110 m and at least 130 px apart. They keep 22 m clear of stop bars and 12 m clear of runways.
- **Disused taxiways:** a pale strip with small grey crosses about every 60 m, never in the colour of a usable taxiway and never with a letter.

## Holding points

- **Runway holding point:** the painted marking, four yellow lines across the taxiway. The two solid lines are on the taxiway side, the two dashed ones on the runway side.
- **Zoomed out** it is two plain yellow lines, so it still reads as a pair. The full four-line marking shows from level 17.
- **ILS holding point:** drawn like a runway one.
- **Intermediate holding point:** a single dashed yellow line.
- **Name:** yellow, beside the bar and never on it, with a thin dark edge so it reads on any ground.
- A bar reaches 14 m to each side of the centreline. Two bars that nearly meet are shortened, so they never cross.
- OpenStreetMap doesn't say which side faces the runway, so the nearest runway decides.

## Stands, gates and jet bridges

- **Stand line:** the thin line painted on the apron for the aircraft to follow, 0.6 m wide, along its real path to where the nose stops. There is no lighter patch behind it.
- **Stand number:** bold 12 px dark blue text on the line, 28 m behind the stop. When it doesn't fit, it slides along its own line, 8 m at a time, before it is left out.
- **A stand an aircraft drives through** has a taxiway at both ends, so its number sits in the middle.
- **Where a stand is** comes from its painted line, not from a separate point.
- **A line two stands share** is not a stand. Vienna's "F04;H41" is the stretch both lines run over: the line is drawn, without a number.
- **Main stands before their halves:** when there isn't room for all, 14 stays and 14L and 14R wait for a closer zoom.
- **Gate:** a yellow plate with near-black bold 13 px text and no icon, like the signs in a terminal. The lettering is the kind used on airport signs, or the app's own font where that isn't available.
- **Who gives way:** a stand number gives way to gates, apron names and terminal names.
- **Jet bridges:** the fixed walkway in grey-blue, the movable arm paler and 4 m wide, with a wider cab at the aircraft's end, 6 by 4.5 m. All with a thin dark edge.

- **The pilot's own stand** is the indigo pin of Airport chart, with DEP or ARR beside its number. It goes when the taxiways go, so a map zoomed far out shows only the runways.

## Aprons, terminals and buildings

- **Apron:** a pale blue-grey area with a grey band and a thin dark edge around it, as on a printed chart. The band is 8 m and at most 6 px, the edge at most 1.6 px.
- **Apron name:** capitals, bold 15 px, only a few tints lighter than the apron and with no glow, so it is there when looked for and invisible otherwise. It shows only where it fits clear of taxiways and buildings.
- **Terminals:** solid steel blue. Names show only close up, slide to stay clear of gates, and never overlap each other.
- **A terminal building no aircraft parks at** is still drawn, like any other terminal, so the map has no hole between the piers. With a name it is one of the airport's terminals, such as Vienna's Terminals 1 and 2, whose aircraft all park at the piers. Without one it is only a building: no name on the map, no place in the list of terminals, and the Terminals switch hides it with the rest.
- **Hangars, cargo buildings and fire stations** are drawn in a stronger blue, every other airport building in a paler one. Only fire stations are named. Hangars and cargo buildings carry no label.
- **Control tower:** a small tower symbol.
- **Windsock:** a small striped windsock at its real place, growing slightly as the map zooms in.
- **De-icing pads:** light blue, with their name, or "De-icing" when they have none.
- **Under construction:** muted grey-beige with a dashed edge, for taxiways, aprons and buildings alike, so nobody plans to use them.

Solar farms and other things beside the runways aren't drawn.

## Open, closed and too narrow

The map shows what the ATIS and the NOTAMs say. What the pilot's own aircraft can use is planned.

| What | How it shows | Status |
| --- | --- | --- |
| Runway closed by the ATIS or a NOTAM | Red, with no outline and its usual maroon ovals | Live |
| Taxiway closed by the ATIS or a NOTAM, whole or between two points | Red, only the closed stretch | Live |
| Runway in use | Its usual asphalt with 25% green, a green outline and green ovals | Live |
| Direction of the traffic on a runway in use | Green chevrons in a straight line, 5 NM long: pointing in to the start of a runway used for arrivals, and out from the far end of one used for departures. A closed runway has none. In the app they show where the map reads an ATIS: an airport's page, the pinned airport drawer, Taxi out and Taxi in. The flight's own runway keeps them when the ATIS uses it the other way, pointing the ATIS's way | Live |
| Taxiway too narrow for the flight's aircraft, where its wingspan limit is known | Orange | Planned |
| ILS barb to a closed runway | Red, like the runway | Planned |
| ILS barb to an open runway the ATIS lists for arrivals | Green | Planned |

- **Closed if either says so.** One of the two is enough, and the map never decides between them. A runway the ATIS has in use while a NOTAM closes it is red.
- **Red means certain:** closed now, for every aircraft, and a place the map can draw. Everything else is listed in words over the map, or under the tabs on MyPreflight Maps, as "closures not on the map": a closure for some aircraft only, one whose place the map can't find, and an ATIS or NOTAM that closes something in words we can't read. Nothing closed goes unsaid.
- **Only a current ATIS counts.** One more than 6 hours old, or 4 hours on MyPreflight Maps, colours nothing, neither red nor green. NOTAMs still do.
- **Closures have hours.** Many NOTAMs close a runway only for part of each day. Two of Frankfurt's in December 2026 read "DAILY 2200-0330 RWY 07L/25R CLSD" and "DAILY 2200-0400 RWY 18 CLSD". The runway is red in those hours, not for the whole period the NOTAM runs. A closure counts at this moment, not at the time the pilot will be there.
- **Red always says why.** Pressing a closed runway or taxiway, its letter or its oval outlines it and opens a popup with every ATIS and NOTAM that closes it, their own words and, for a NOTAM, when it ends. In the Airports library, the pinned airport drawer and MyPreflight Maps each name leads to that ATIS or NOTAM. Operations' maps show the popup without the links.
- **Picking is never blocked.** The stand and runway pickers paint closures too, but a press there picks. The runway picker names who closes a runway, and it can still be picked.
- The live map shows no closures. MyPreflight Maps shows them, and the runways in use, only to someone signed in.
- More of the same kind will follow. These are the first.

- **Closed and too narrow never look alike** (December 2026). Closed is red, and gets a cross-hatch once too-narrow taxiways are shown. Too narrow is orange, because the taxiway is open, only not to this aircraft.

**Open:** the new colour of the flight's own runway, which is orange today and will change to make room. The ILS barb and some painted taxiways are orange too.

**Open:** where more taxiway wingspan limits come from. OpenStreetMap has few: 33 pieces at Frankfurt, none at Warsaw or Hong Kong. Some national AIPs print them as text.

**Open:** where each aircraft's wingspan comes from. We don't hold it yet.

## Behaviour

- Dragging the map brings in new ground and new labels as it moves, not when the pilot lets go.
- Nothing is redrawn, moved or flashed when the pilot lets go.
- Dragging and zooming stay smooth at the largest airports. Frankfurt, with about 600 taxiway pieces, 440 stand lines and 1,360 approach lights, is the measure.
- During a zoom the drawing comes first. Taxiway names, stand names and airport codes may follow a moment later, so that the zoom never waits for them.
- An airport shows at once when its map is opened. Waiting for the airport is never acceptable.
- Labels never overlap. One that doesn't fit is left out until there is room.
- It works at phone width.

Because some letters are hidden far out, the pilot needs another way to find them.

**Search** on Taxi out and Taxi in finds a taxiway, stand or gate at any zoom and shows the one picked even when its label would be hidden. Each result has a Show button. On Taxi in a stand also has Select, which makes it the arrival stand; a gate can be shown but not selected. **Not built yet:** the same search on the other maps.

**Open:** whether the search also finds VORs.

The pilot can switch off four layers: runways, terminals, stands and gates. Taxiways and the rest always show.

**Open:** whether the other layers get a switch.

## Colour palette

| What | Light | Dark |
| --- | --- | --- |
| Airport ground | `#eaeef1` | `#1b242b` |
| Shoulder around runways and taxiways, 14 m | `#c1cfd8` | `#2a363f` |
| Taxiway | `#7e9aa8` | `#536b78` |
| Apron | `#d0dce7` | `#3a4b57` |
| Apron band | `#b0b6bf` | `#465560` |
| Apron edge | `#131e35` | `#0a1015` |
| Apron name | `#f1f6fa` | `#60747f` |
| Terminal | `#5f7b90` | `#3b4b5d` |
| Terminal edge | `#3f5466` | `#26323f` |
| Hangar, cargo building, fire station | `#93bad0` | `#587e94` |
| Their edge | `#55798f` | `#8fb4c8` |
| Other building | `#b9ccd8` | `#4b616e` |
| Building and stopway edge | `#6f8796` | `#8ba1b0` |
| Under construction | `#dcdcd6` | `#2f3331` |
| Building under construction | `#cbcac2` | `#3f4340` |
| Construction edge, dashed | `#a7a69c` | `#6d7069` |
| Disused taxiway | `#cfd5d9` | `#2b343b` |
| Crosses on it | `#929da5` | `#66727b` |
| De-icing pad | `#a9dcf7` | `#6fbfe8` |
| De-icing pad edge | `#4d9cc8` | `#a9dcf7` |
| Stand line | `#8f7f66` | `#b3a88f` |
| Stand numbers, other names and symbols | `#2e4150` | `#d2dfe8` |
| Jet bridge arm | `#f7fafc` | `#a9bccb` |
| Jet bridge walkway | `#8ea6b5` | `#6b8293` |
| Jet bridge edge | `#4a6274` | `#1b2832` |
| Runway far out | `#5a646e` | `#a3adb8` |
| Runway asphalt | `#33373b` | `#4b5057` |
| Stopway | `#77818a` | `#3b444b` |
| Far-out label, code | `#2f3840` | `#e2e8ed` |
| Far-out label, name | `#4b5560` | `#b4bec7` |
| Closed runway or taxiway | `#f71365` | `#e9155f` |
| ILS barb, line | `#c96a17` | `#ef8f3c` |
| ILS barb, shaded half | `#ef8f3c` at 45% | `#ef8f3c` at 35% |
| ILS barb, label | `#3f4a54` | `#cbd5dd` |

The same in light and dark:

| What | Colour |
| --- | --- |
| Taxiway centreline and one-way arrows | `#f0cf3c`, or `#1f6bff` blue, `#ff7a1a` orange, `#1fae5a` green, `#ff2b3a` red |
| Taxiway letter | `#ffd83d` on `#2f414c`, or `#8fc1ff`, `#ffa45c`, `#7fe0a6`, `#ff9ba3` on a coloured taxiway |
| Taxiway picked out | `#6366f1`, its plate `#4f46e5` with white text |
| Stop bar and holding point name | `#fff200`, the bar on `#4f6672` |
| Gate plate | `#14110b` on `#ffb100` |
| De-icing pad name | `#143a50` |
| Runway paint | `#f8fafc` |
| Stopway chevrons | `#facc15` |
| Runway in use | 25% `#37f632` over the asphalt |
| Red lights, white lights | `#ff2b3a`, `#ffffff`, both edged `#1f2b33` |

## Where the data comes from

Everything on the map comes from OpenStreetMap, attributed. How well an airport is mapped decides how much its map shows. This is what the three airports held on 22 and 23 December 2026:

| What | Warsaw | Frankfurt | Hong Kong |
| --- | --- | --- | --- |
| Taxiway pieces in use | 132 | 606 | 645 |
| Different taxiway names | 57 | 126 | 118 |
| Coloured taxiway pieces | None | 19 blue, 17 orange | None |
| One-way pieces | None | 71 | None |
| Pieces with a wingspan limit | None | 33 | None |
| Disused pieces | 4 | 14 | 18 |
| Runway and ILS holding points | 24 | 173 | 61 |
| Intermediate holding points | 43 | 184 | 9 |
| Stand lines | 148 | 444 | 231 |
| Jet bridges | None | None | 239 |
| Aprons | 17 | 35 | 39 |
| De-icing pads | None | 2 | None |
| Buildings, without terminals | 97 | 136 | 191 |
| Under construction | 1 | None | 13 |
| Stopways | 1 | 8 | 6 |
| PAPI | 4 | 6 | 10 |
| Approach lights | 3 | 1,360 | None |
| Windsocks | 1 | 10 | 2 |
| Localizers, glideslopes | 2, 2 | 8, 8 | 6, 6 |
| VORs | 1 VOR/DME | 1 VORTAC | 1 VOR/DME |

What to know when reading it:

- **Use fresh data.** An outdated copy of OpenStreetMap missed about 100 Frankfurt taxiway pieces around Terminal 3.
- **Read past the airport's edge.** Runway ends, approach lights and VORs can lie outside it. The south end of Frankfurt's runway 18 was missed until the search reached further.
- **De-icing pads** are rarely marked as such. They are recognised by their own marking, or by the word for de-icing in an apron's name or note, in English, German, Polish, French, Spanish, Italian, Danish, Norwegian, Swedish and Finnish. An apron's shape alone proves nothing.
- **Stand areas** are hardly ever mapped (one stand at Frankfurt, A25), so they aren't drawn.
- **Wingspan limits** can be mistyped. "650" on two Frankfurt taxiways is read as 65.0 m.
- **ILS identifiers and frequencies** are missing at Frankfurt, so its barb shows the course only.
- **Construction** can be out of date. Hong Kong's taxiways under construction carry opening dates in 2023 and 2024, so some may be open.
- **Renamed taxiways:** real letters can differ from an older simulator scenery. Warsaw's S is now S1, for example.
- **Terminals** can be missing from our own records although OpenStreetMap has them: at Frankfurt Terminal 3, piers D and E of Terminal 2 and the Lufthansa First Class Terminal, one at Hong Kong, and Terminals 1 and 2 at Vienna. One cause was that a terminal with no stand or gate of its own was left out. That is no longer so, and importing the airport again brings those in.
- **Named halls count as terminals.** Philadelphia marks its baggage claim and ticketing halls as terminals, so they are listed as such unless Operations leave them out of the import.

### Importing and correcting it

- All of it is imported from OpenStreetMap, like the airports themselves. A new airport gets it in the background, after its runways, terminals, stands and gates; for an airport we already hold, Operations start the import.
- It is one import, in one place. Reading an airport from OpenStreetMap brings its boundary, runways, terminals, stands, gates and ground detail together, for one review. The ground detail is a single change there, taken as a whole: it shows how many elements of each kind there were and will be, and replaces everything stored before it. For a new airport all of it is taken without a review.
- If only the ground detail can't be read, the review says so and the rest can still be applied. A read that fails leaves the airport as it was.
- What Operations correct by hand is kept apart from what was imported, so reading OpenStreetMap again never overwrites it.
- Operations have a panel for the new elements, the Ground detail tab on the airport's page. Any element can be picked on the map or from a list, moved as a whole, and saved. A corner of a line or an outline can't be moved on its own yet.
- A moved element says how far it is from OpenStreetMap's position, who moved it and when, and can be put back at any time.
- The panel marks an element OpenStreetMap has redrawn since it was moved, and one it no longer holds. Until decided otherwise, the first stays where it was put, and the correction of the second is kept but moves nothing.
- The panel reads nothing from OpenStreetMap itself. It opens the same import as the rest of the airport's page.
- The pilot gets the whole airport in one go, each element where Operations put it, otherwise where OpenStreetMap has it. Nothing says which were moved by hand. It needs no sign-in, like the rest of an airport.
- An airport opened before shows at once from the pilot's own copy, and a newer one is fetched in the background. A copy is used for up to a week, so a correction reaches a pilot who already has the airport within minutes or, at the latest, the time after next that they open it. For the same reason closures and runways in use never travel with it.
- An airport without ground detail is asked for again each time, so what Operations import shows the next time it is opened.
- It has to be stored compactly, because it is several times what an airport holds today.

**Open:** whether a correction whose element OpenStreetMap has since redrawn or removed should go on its own. Nothing removes one today but Operations.

### Our own records to correct first

These show wrongly on today's maps too:

- **Displaced thresholds** are missing or measured from the wrong point. Runway 33 at Warsaw has one of 657 m and we hold none; runway 29 has 493 m and we hold 350 m. At Hong Kong 07L, 07C, 07R and 25R start at the displaced threshold, without the pavement before it.
- **Stand positions** are wrong for some stands: at Warsaw 13, 13L, 13R, 14, 14L, 14R, 19 and 47, and at Frankfurt 64 of 276, most of which sit on the taxiway instead of at the stop. At New York JFK 27 of 240 did, because the taxilanes beside them were missing. Importing it again moves them; check H2, H3, H7, D3 and 29B, which end up further from the terminal.
- **Stands that aren't stands:** ten at Vienna and one at Paris Charles de Gaulle are lines two stands share. They stay until Operations accept their removal in the review.
- **Runway 18 at Frankfurt** is drawn at 180° instead of 179.62°, which puts its far end 27 m off.

## What is assumed

OpenStreetMap doesn't hold these, so they are our choice, made by eye, and can change:

- Taxiway widths of 23 m and 15 m, and the 14 m shoulder. Almost no taxiway has its width mapped.
- The 18 m radius of a junction's inside corner.
- The size and place of painted runway numbers. No official source has been checked.
- The size of jet bridge arms and cabs.
- The barb's 9 NM and 3°.
- The dark palette. The light one follows printed charts; the dark one is our own adaptation.

## Known flaws in the design

- A few labels still touch where there is little room: W and stand 84, and the plate of taxiway S1, at Warsaw; B8 and stand R20, B9 and stands R13 and R14 at Hong Kong.
- Where only a few approach lights are mapped, the row looks unfinished: Warsaw has three.

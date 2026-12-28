# Data sources

Every dataset MyPreflight uses or plans to use, with licence and refresh method.

Last reviewed: 2026-12-28

## Rules

- Open or properly licensed data only, always attributed where required.
- Free sources first. A self-funded project spends money, even low hundreds, only with very good reasoning.
- Never judge pilots on data we can't trust.
- Generated content follows deterministic rules from real context (origin city, airline, aircraft).

## External datasets

| Data | Used for | Source | Licence / attribution | Refresh | Status |
| --- | --- | --- | --- | --- | --- |
| Flight plans | Import, OFP, weights, times, runway, crew roster, waypoints, ETOPS points, the registration and type of an aircraft new to the fleet | SimBrief API (the pilot's own account) | SimBrief terms | Per import | Live |
| Airports, runways, terminals, stands, gates, boundaries | Briefing, maps, automatic takeoff and landing detection | OpenStreetMap | ODbL, attribution required | On demand: operations pull a proposal per airport and apply the changes they accept. A new airport, created from its IATA code by operations or by a SimBrief import, gets OpenStreetMap's data in the background, unreviewed; nothing is removed that way. | Live |
| Taxiways, holding points, aprons, de-icing pads, stand lines, jet bridges, airport buildings, approach lights, PAPI, windsocks, stopways, ILS antennas, VORs, areas under construction | [MyPreflight Map](mypreflight-map.md) | OpenStreetMap | ODbL, attribution required | With the airport's other data: in the background for a new airport, and in the same pull and review when operations update one. It is reviewed as one change that replaces the airport's whole detail; a failed read leaves it | Live |
| Basic airport records | Creating an airport: from its IATA code by operations, or when a SimBrief import mentions one we don't hold yet | SkyLink API | **Open:** confirm terms | Once, when the airport is created; OpenStreetMap data follows automatically in the background | Live |
| Seat maps | Manifests, seating, cabin capacity | AeroLOPA | **Open:** confirm licence. **Open:** get access to seat positions, which AeroLOPA no longer publishes openly (noticed in November 2026). Both expected in January 2027 | Catalogue mirrored when operations sync it, and left as it is when AeroLOPA lists no layouts; seat data fetched on first use and stored as revisions, refreshed on request. AeroLOPA still publishes every seat with its number and class, so a layout stored since November 2026 seats passengers but has no cabin drawing; layouts stored before keep theirs, and a refresh that would drop it is refused. A flight on a layout whose seats can't be fetched at all is imported and loaded without a passenger manifest | Partial |
| Passengers a year | How significant an airport is | The FAA for US airports, Eurostat for Europe, the Airports Authority of India through Wikipedia, otherwise Wikidata or Wikipedia. Where those had nothing, the airport's operator, its country's aviation authority or statistics office, or a news report quoting one of them. The FAA counts people boarding only, so its figures are doubled | FAA: public domain. Eurostat: reuse with the source named. Wikidata: CC0. **Open:** confirm terms for the figures read from Wikipedia | Loaded in December 2026, mostly 2025 figures. Operations correct a figure in the airport's details. **Open:** how often to refresh | Live |
| METAR, TAF | Weather briefing | aviationweather.gov | **Open:** confirm terms | While any flight using the airport is active (checked in through taxiing in) | Live (raw text) |
| ATIS, METAR, TAF | Weather briefing, second source | SayIntentions | **Open:** confirm terms | Same as above | Live (raw text) |
| Real-world ATIS, US | Weather briefing: the digital ATIS of about 76 US airports, arrival and departure apart where an airport publishes both | The FAA's digital ATIS, relayed by the community site atis.info | **Open:** confirm terms; the relay publishes none, and the FAA marks its data not for operational use | Same as above. An ATIS the airport stops publishing is removed | Live |
| Real-world ATIS, worldwide where requested | Weather briefing: real digital ATIS for airports outside the US, arrival and departure apart | atis.guru, which collects the digital ATIS that aircraft request over datalink | **Open:** confirm terms; the site publishes none and runs on ads and donations, so ask its owner before pilots rely on it | Same as above. Only as fresh as the last aircraft that asked for it, so an ATIS no aircraft requested in the last 6 hours is dropped | Live |
| VATSIM ATIS | Weather briefing: the ATIS of VATSIM controllers online at the airport | VATSIM's public data feed | **Open:** confirm terms | Same as above. Removed when the controller logs off | Partial (collected, not shown) |
| Runways in use | Runway card and runway picker: the runways each ATIS puts in use for arrivals and for departures | Read from the ATIS text by fixed rules. An ATIS the rules can't settle goes to OpenAI's small model, which may pick only from the airport's runways; see [decisions](decisions.md) | OpenAI terms. Only the ATIS text and the airport's runway designators are sent | Once per ATIS, when its text changes. If OpenAI can't be reached, the rules' own reading stands and the ATIS is asked about again later | Live |
| NOTAMs | Briefing, and closed runways and taxiways on the airport map | FAA NOTAM Management Service, for airports worldwide, local and business ones only while a flight uses them, with the same key as the Pacific tracks. Fixed rules read what each NOTAM closes and in which hours | Same as the Pacific tracks | Changes every 10 minutes, everything again once a day | Live |
| NOTAMs, stand-in | Briefing, until the FAA's are first read for an airport or when they can't be read for 6 hours | SimBrief OFP | SimBrief terms | Import time only | Live (raw) |
| Closures in the ATIS | Closed runways and taxiways on the airport map | Read from the ATIS text by the same fixed rules as the NOTAMs, never by AI | As the ATIS they come from | With each ATIS | Live |
| Pacific oceanic tracks (PACOTS) | The Pacific tracks published now, westbound from Oakland and eastbound from Fukuoka | FAA NOTAM Management Service, with a key the FAA issued to MyPreflight | **Open:** confirm terms. **Open:** the key reaches the FAA's pre-production service only. Production access was asked for in December 2026 and is expected after the New Year | Read again at most every 15 minutes; the FAA allows one read every 3 minutes | Partial |
| North Atlantic oceanic tracks (NAT) | The North Atlantic tracks published now, eastbound from Gander and westbound from Shanwick, with the flight levels of each and the message's remarks, the TMI among them | The FAA's public North Atlantic track page, which needs no key | **Open:** confirm terms; the page publishes none | Read with the Pacific tracks, at most every 15 minutes. When it can't be read, the Pacific tracks still show | Partial |
| Positions of oceanic track fixes | Placing each fix of a Pacific or North Atlantic track on the map | FAA aeronautical data: designated points and navaids, current for US airspace, and an archive last edited in 2016 for the rest, Japan and most North Atlantic entry and exit points included. A fix none of them holds is shown as unplaced, never guessed; some North Atlantic entry and exit points are newer than the archive, so those tracks end at their last coordinate | US public data | Each look-up kept for a day | Partial |
| FIR boundaries and names | Airspace layer on the flight maps, and FIR names in the fix card | VATSpy Data Project, VATSIM's controller map, corrected by hand where VATSIM splits or names a FIR differently from the real one, or leaves out an upper area a flight plan can name | CC BY-SA 4.0: attribution, and our adapted copy carries the same licence | Checked weekly; a refresh is proposed when VATSpy changes, usually each AIRAC cycle | Live |
| Map tiles | Every map, flat and globe | VersaTiles Positrino and Positrino Dark, built from OpenStreetMap; CARTO raster basemaps as the fallback | Attribution required (OpenStreetMap, VersaTiles, ESA WorldCover; CARTO when the fallback shows) | Live tiles from VersaTiles' free public service | Live |
| Passenger counts | Boarding, deboarding | GSX Pro API through the Transponder | GSX terms | Live | Partial |
| Turnaround services and the parked stand | Activity log, filling an empty stand, and proposals for a stand's wingspan, jetway, hydrant fuel and position | GSX Pro API through the Transponder; stand data only as proposals Operations review | GSX terms | Live, whenever a pilot with the GSX integration is on the ground | Live |
| German procedures (SIDs, STARs) | Route drawing | DFS digital data sets | CC BY 4.0 since November 2026 as others who use it report, with DFS credited. **Open:** confirm on DFS's own page. About half the procedures are published by name only, and Munich has none with a route | Per AIRAC cycle | Research |
| UK procedures | Route drawing | NATS evaluation data set | **Open:** ask NATS. It is marked for evaluation only and isn't updated every cycle | {to decide} | Research |
| US procedures (SIDs, STARs, approaches) | Route drawing | FAA CIFP | Free, US public data | Per AIRAC cycle | Planned, raised priority |
| Aircraft registrations | Auto-creating unknown airframes | OpenSky Network aircraft database | **Open:** check licence | {to decide} | Research |
| Noise abatement, curfews | Briefing | National AIPs through the AIP analyzer | Per state | {to decide} | Planned after launch |
| Recent traffic at an airport | [Airport traffic](airport-traffic.md): the paths flown in the last 10 to 20 minutes | Flightradar24 preferred, open sources otherwise | **Open:** terms and cost. Not to be built on before both are settled | On demand, as few reads as possible | Research, planned after launch |

`{to decide}` marks a refresh method nobody has chosen yet, because the source is still in research or planning.

## Curated and generated data

| Data | Used for | How it's made | Refresh | Status |
| --- | --- | --- | --- | --- |
| Passenger manifests | Briefing | Generated, deterministic, fake names, IATA special service request codes | Per loadsheet | Live |
| Cargo | Briefing | Generated, deterministic, origin-aware (tulips from Amsterdam, salmon from Keflavik), from a curated catalogue of 100 commodities with origins and seasons | Per loadsheet | Live |
| Cargo hold layouts | Loading cargo into holds and ULD positions | Curated per airframe type. Hold volumes and the number of containers and pallets follow the manufacturers' published figures. Compartment weight limits are our own, derived from the positions each compartment holds, because manufacturers don't publish them | With product releases | Live |
| Airframe types | Aircraft records, freighter vs passenger | Curated | With product releases | Live |
| Countries | Country of every airport, passport stamps | ISO 3166-1 alpha-2 list, curated | With product releases | Live |
| Crew | A plausible roster around the pilot (first officer, purser, cabin crew) | Imported from the SimBrief roster; they never sign in | Per import | Live |
| Postcards | Collectibles | AI-generated artwork, one per city, with the OpenAI image API | Once per city, when the first flight to it is planned; operations can redraw | Live |

## Searched, nothing usable yet

- Open noise abatement and curfew database.
- One free procedure database for the whole world (Navigraph is unlikely to share data for free). Some countries publish their own; see the table.
- Official ICAO FIR boundaries: ICAO sells them (from about USD 3,000), not under an open licence.

# Feature catalogue

Every MyPreflight feature and its build status, taken from what's actually built, not from the brief.

Last reviewed: 2026-12-28

## How to read this

| Status | Meaning |
| --- | --- |
| Live | Built end to end and reachable in the app, the Transponder or the website |
| Partial | Some of it exists, but pilots can't use all of it yet |
| Planned | Queued for development, not built yet |

"Decision" points to the matching section of `../product/decisions.md`.

Before advertising anything, check its status here. Only **Live** features go in marketing: advertising something unbuilt breaks the "Trust first" hard line in `../product/overview.md`.

## Briefing

| Feature | In user language | Status | Decision |
| --- | --- | --- | --- |
| SimBrief import | Import your latest SimBrief plan yourself and fly it straight away, checked in with its estimated times | Live | SimBrief import |
| New F-PLN revisions | Plan again in SimBrief and MyPreflight offers the newer plan: see what it changes, accept or reject it, and the route, alternates, ETOPS, times and loadsheet follow | Live | SimBrief import |
| Briefing by phase | A briefing for each part of the flight, Preflight, Oceanic and Approach, opening on the one you're in. The nav log, OFP, runway analysis, NOTOC and PIL open in a side panel | Live | — |
| OFP viewer | Read the full SimBrief OFP in the app across the briefing panel, with its release and issue time, and download SimBrief's own PDF | Live | SimBrief import |
| Runway analysis | SimBrief's takeoff and landing report, one click from the briefing, with its issue time and SimBrief's PDF | Live | SimBrief import |
| Traffic at the airport | Replay the paths real aircraft just flew into and out of any airport, to see what to expect. After the launch; see [airport traffic](../product/airport-traffic.md) | Planned | Tracking, maps and flight pages |
| Loadsheets | Revisions in one sequence, one of them marked final at finish-boarding, never overwritten | Live | Passengers and cargo |
| Fuel plan | Block, takeoff and landing fuel, endurance and how far takeoff fuel sits above the minimum; the fuel breakdown in the flight plan's order; fuel on board along the route as a chart; fuel per flight phase; on an ETOPS crossing the ETP sector fuel plan with the critical fuel at each equal-time point; the alternate airport fuel plan; and what if at other levels, cost indexes and weights | Live | SimBrief import |
| Passenger manifest | Named passengers seated in the real cabin, with no-shows | Live | Passengers and cargo |
| Passengers by class | Your passengers class by class on the briefing, preliminary or final, with what moved at the gate; supernumeraries on a freighter | Live | Passengers and cargo |
| Special assistance | Infants, wheelchairs (battery-powered ones too), unaccompanied minors, stretchers, medical cases, deportees and inadmissible passengers, by real IATA codes; the PIL marks them among every passenger, in the list and on the seat map beside it, and filters to one code, and the NOTOC notifies the captain | Live | Passengers and cargo |
| Seat maps | The airline's real seat map, seat by seat | Partial | Passengers and cargo |
| Cabin layout assignment | Operations pick the layout each aircraft flies | Live | Passengers and cargo |
| Cargo manifest | Shipments with waybills, origins and onward connections | Live | Passengers and cargo |
| Origin-aware cargo | Tulips from Amsterdam, salmon from Keflavik, in season, weighted towards what the destination wants; big pieces only go where they fit | Live | Passengers and cargo |
| Cargo in the hold | Containers and pallets drawn in the aircraft's real hold | Live | Passengers and cargo |
| Cold chain | Will the salmon stay cold? Risk with a plain-language reason, on the loadsheet under the load in each compartment | Live | Passengers and cargo |
| NOTOC | Notification to captain as the real form carries it: header, dangerous goods with drills, special load, special category passengers and certification; download it as the paper form in PDF | Live | Passengers and cargo |
| Baggage | Bags derived from the payload, loaded with the cargo | Live | Passengers and cargo |
| Crew roster | First officer, purser and cabin crew from SimBrief | Live | SimBrief import |
| Weather | Raw ATIS, METAR and TAF from two sources, your choice | Live | Weather and NOTAMs |
| Real-world ATIS | Real digital ATIS for US airports and many others, arrival and departure apart, next to SayIntentions' ATIS. Pick either as your default, and switch in the briefing | Live | Weather and NOTAMs |
| Runways in use and runway wind | The runway card and the runway picker mark the runways the ATIS has in use for your departure or arrival, with its information letter, and give the wind along and across each runway | Live | Weather and NOTAMs |
| VATSIM ATIS | The ATIS of VATSIM controllers online at the airport | Partial (collected, not shown) | Weather and NOTAMs |
| NOTAMs | The NOTAMs in force at your airports, read from the FAA through the day, or from your OFP until an airport's are first read | Live | Weather and NOTAMs |
| Gate, stand and runway | One card per airport in the briefing, its weather beside the stand and the runway, with the stand's position for aligning the IRS. Change gate, stand and departure or arrival runway, like an EFB, picking stands and runways on the airport map | Live | Airports |
| Planned route | The route drawn fix by fix | Partial | Tracking, maps and flight pages |
| ETOPS briefing | Entry, exit and equal-time points with diversion airports | Partial | — |
| Oceanic tracks | The North Atlantic tracks your flight was planned against | Partial | — |
| Discord briefing | Your briefing and loadsheets as Discord DMs | Live | Discord bot |

## Flying and tracking

| Feature | In user language | Status | Decision |
| --- | --- | --- | --- |
| Release to a captain | Operations release each flight to the pilot who flies it, found by license ID or email, and can give it to another pilot until check-in. Only that captain can check in, and it's their next scheduled flight | Live | Dispatch |
| Flight progress | Check in, board, off-block, takeoff, landing, on-block, close | Live | Flight lifecycle |
| Automatic off-block | Detected from ground speed above 3 kt | Live | Flight lifecycle |
| Automatic takeoff | Detected when you leave the departure airport's boundary | Live | Flight lifecycle |
| Automatic landing | Detected inside the destination boundary below 50 kt | Live | Flight lifecycle |
| Actual fuel burn | Type the fuel you burned when you close the flight | Live | Flight lifecycle |
| Cancel a flight | From check-in until landing, cancel your flight with a reason only you and Operations see. A flight Operations planned can be flown again or dropped, and a rotation follows | Live | Flight lifecycle |
| Tidying up | A flight not boarded within a day, or left unfinished, is cancelled for you; one never closed is closed for you | Live | Flight lifecycle |
| Fuel check | In cruise, the latest fuel report against the plan, the trend across reports, the landing fuel it projects and its margin over alternate and final reserve, and the next 10° check on an oceanic crossing | Live | Flight lifecycle |
| Actual fuel at fixes | While in cruise, report the fuel on board at any fix from the fix card, the nav log's AFOB field or the In cruise and Oceanic views, with the time it was read, and read it against the plan, with a warning below the minimum. The fuel card lists every report | Live | Flight lifecycle |
| Transponder | One portable .exe that feeds your position from MSFS 2020 or MSFS 2024 | Live | Transponder |
| Auto standby | The Transponder switches on at boarding and off at on-block | Live | Transponder |
| Connection alerts | A push notification when your Transponder goes silent. Your flight stays open | Planned | Flight monitoring alerts |
| Transponder status on the flight page | With the GSX integration on, see under AOC and ADS-B whether your Transponder is running and whether it's connected to the simulator and to GSX | Live | Transponder |
| Turnaround progress from GSX | With the GSX integration on, watch boarding and deboarding in the briefing as GSX counts them: passengers, bags and cargo per hold, with an estimate of when each finishes, read live from the Transponder when the browser runs on the same computer | Live | Passengers and cargo |
| GSX services in the activity log | With the GSX integration on, refuelling, catering, the jetway, stairs, ground power, de-icing, water, toilet service, cleaning and pushback show in the activity log as GSX requests, starts, finishes or skips them | Live | Transponder |
| Stand from GSX | With the GSX integration on, an empty stand fills itself from the one GSX has you parked at | Live | Transponder |
| Transponder updates | One key saves the new version to Downloads, checksum verified | Live | Transponder |
| Transponder simple view | One key cuts the Transponder's window down to callsign, squawk, mode and tail, and it opens that way next time | Live | Transponder |
| Takeoff and landing recording | The Transponder records each takeoff and landing about eight times a second near the ground, on the runway and below 5,000 ft, and MyPreflight keeps it for the flight's debrief | Live | Transponder |
| Debrief | See how you flew the takeoff and the landing, together on one page: the runway with your path, lift-off or touchdown point and exit, the speed at lift-off or the sink rate at touchdown, and the rotation, climb, approach and flare as charts you can zoom. Only you, the captain, can see it | Live | Transponder |
| Live map tracking | Your aircraft moving on the map with live telemetry | Live | Tracking, maps and flight pages |
| Vertical profile | Your altitude and ground speed over time against the planned altitude, one press away on the In cruise and Oceanic maps, and on every finished flight. Point at a moment to put the aircraft there on the map, and zoom in on any part of the flight, down to five minutes | Live | Tracking, maps and flight pages |
| Globe maps | Every route map on a round earth or flat, your choice per map | Live | Tracking, maps and flight pages |
| FIR boundaries | The flight information regions you fly through, named along each border as on an enroute chart | Live | Tracking, maps and flight pages |
| North Atlantic tracks | The North Atlantic tracks in force now, eastbound from Gander and westbound from Shanwick, on the same maps as the Pacific tracks, flat or globe. Each shows its name, its direction and its fixes. Turn them on in the map's filters, separately from the Pacific tracks | Partial | Tracking, maps and flight pages |
| Pacific tracks | The Pacific tracks in force now, westbound from Oakland and eastbound from Fukuoka, on the In cruise and Oceanic, flight history, public flight and Operations maps, flat or globe. Each shows its name, its direction and its fixes. Turn them on in the map's filters | Partial | Tracking, maps and flight pages |
| Oceanic entry time | On a flight that crosses an ocean, the time you enter oceanic airspace and its countdown stay in the top bar on every view. It starts from the flight plan and you can set your own | Live | Tracking, maps and flight pages |
| Fix card | Click a fix on the In cruise, Oceanic or flight history map to read its plan: position, FIR, fuel and the wind at each level. Arrows step along the route and centre the map on each fix | Live | Tracking, maps and flight pages |
| Seven flight views | Preflight, Taxi out, In cruise, Oceanic, Approach, Taxi in and Flight debrief, each with what that part of the flight needs. The page moves on with your flight, and you can open any view when you like. The side menu lists the flight's documents and Cancel flight, and the bar at the bottom of every page holds your pinned airports, the flight's own first, with the emergency and diversion buttons here | Live | Tracking, maps and flight pages |
| Predicted times | Type in the times your FMC shows or ATC gave you; they replace your estimates across the flight and on the public map | Live | — |
| Live flight map | Every public flight from check-in to on-block on one map, with every airport we hold. The flights in view are listed by phase with each airline's tail fin; pick one to pin it with its aircraft's drawing, or an airport to see where it is, its local time, and on request its runways, terminals, gates and stands. With many flights in view the panel sums them up instead; with nobody in the air it lists the latest arrivals | Live | Tracking, maps and flight pages |
| Public flight page | Share a flight by link; map with a data panel, the live position while it flies and the whole path once it has landed | Live | Tracking, maps and flight pages |
| Flight visibility | Public, link-only or hidden | Live | Tracking, maps and flight pages |
| Flight history | Every flight you flew to the end, on its map: the track flown over the filed route, a vertical profile against the planned altitude, each block time against schedule and the fuel burned against the planned trip, with the briefing it was flown on one click away. The list groups your flights by month with their block time, finds one by its number, an airport or a city, filters by airline and stamps your first landing in each city. It sits beside a globe drawing the path you flew on your latest 30 flights and on each older one you scroll to, never a straight line for a flight with no path recorded, and lights the one you point at in indigo; opening one flies the globe to it | Live | Tracking, maps and flight pages |
| Live updates | Lifecycle events pushed to open screens | Live | Tracking, maps and flight pages |
| Emergencies | Declare, update and resolve an emergency | Live | Emergencies |
| Diversions | Divert, ending the flight at the diversion airport | Live | Emergencies |
| Delays | Allocate a late off-block to delay codes | Live | — |
| Discord rich presence | Show your flight as your Discord activity | Live | — |
| Pilot dashboard | Your current flight on a globe, or between flights the airport and stand you are at, your time on the ground and a globe replaying how you got there; your next flight, your last three, each one click from its flight history; your lifetime block time, your distance flown on its way to the Moon and back, and your last 7 days flight by flight | Live | — |
| Current flight summary | Richer current-flight card on the dashboard | Planned | — |

## Pilot profile and collectibles

| Feature | In user language | Status | Decision |
| --- | --- | --- | --- |
| Statistics | Hours, records, types, airports and a flying-days heatmap | Live | Social and public profile |
| Aircraft history | Every airframe you've captained, once each by airline, with the routes, block time, when you first and last flew it and where it is now | Live | Aircraft and airframe continuity |
| Travel log | Where you've been, including dead-head trips | Live | Aircraft and airframe continuity |
| Your own copy of an aircraft | Fly any real airframe with a history of its own, whoever else flies the same registration | Planned | Aircraft and airframe continuity |
| Airframe continuity | Repositioning recorded when a tail departs from elsewhere | Partial (no points) | Aircraft and airframe continuity |
| Passport stamps | One stamp per country you land in | Partial (no screens yet) | — |
| Postcards | A postcard for every city you reach | Live | Core spirit (overview) |
| Rotations | Multi-leg trips planned ahead and followed leg by leg on a timeline, each leg's actual block times against the schedule and the path flown | Live | — |

## Airports and data

| Feature | In user language | Status | Decision |
| --- | --- | --- | --- |
| Airport library | Look up any airport: its type and passengers a year, sunrise and sunset, runways, terminals, stands, gates, NOTAMs and its weather, brought up to date when you open it. An airport's page is its map, with all of that in one panel over it. Search every airport by name, city or code; a code or name slightly off lists the closest ones. Your current flight's airports, or between flights your next flight's, alternates included, come first, each drawn with its runways. Then the airports you pin, which also sit in the bar at the bottom of every page and stay pinned in the browser you pinned them in, not across devices. A flight's airports are pinned for you when it becomes your current flight. Then the ten airports nearest you: from the airport you're at, or in the air from your aircraft | Live | Airports |
| Pinned airport drawer | Your pinned airports sit in a bar at the bottom of every page. Open one for its weather in plain words with the METAR and TAF, its ATIS with the runways in use and their wind, its NOTAMs and an airport chart: runway ends, lengths and paint as on a Jeppesen chart, the ATIS's runways in green and yours in orange, your stand pinned. Set your stand or runway from the chart at your departure or destination | Live | Airports |
| MyPreflight Map | An airport map for finding your way on the ground, drawn like an airport chart: taxiways with their letters, where to hold short, stands, gates, aprons and the ILS of the runway you're approaching. It is in the pinned airport drawer, fills the airport's page in the Airports library, is where you pick your parking stand, follows your aircraft on Taxi out and Taxi in, shows on In cruise and Oceanic with the filters' Type set to Professional, and on the live map for an airport you ask for. Green chevrons show which way aircraft land and take off on the runways in use, and you can turn the map with two fingers. Airports whose taxiways aren't imported yet keep the simpler chart | Live | Tracking, maps and flight pages |
| MyPreflight Maps | A public site at maps.mypreflight.io that shows any airport on MyPreflight Map, on a globe or a flat map, with a search and a link for each airport. An airport's card has its type, passengers, local time, sunrise and sunset. No account needed for the map; the weather, NOTAMs and closures are for signed-in users | Live | Tracking, maps and flight pages |
| Closures on the map | On MyPreflight Map, runways and taxiways the ATIS or a NOTAM closes are red within their hours. Press one to read what closes it, in the ATIS's or NOTAM's own words. What can't be drawn is listed over the map. Closures from NOTAMs can be turned off in the filters | Live | Tracking, maps and flight pages |
| Signing in on MyPreflight Maps | Sign in with your MyPreflight account, through the app, and come back to the same airport with its METAR, TAF, ATIS and NOTAMs, closed runways and taxiways in red and the runways in use in green, with chevrons showing which way aircraft land and take off | Live | Tracking, maps and flight pages |
| Signing up on MyPreflight Maps | Create the free account on Maps. The same account opens the app | Planned | Tracking, maps and flight pages |
| Your own flight on MyPreflight Maps | See your current flight on Maps when signed in | Planned | Tracking, maps and flight pages |
| Search on the airport map | While taxiing, type a stand, gate or taxiway and the map takes you there; after landing, make a stand your arrival stand | Live | Tracking, maps and flight pages |
| Your aircraft while taxiing | See your aircraft move along the taxiways on MyPreflight Map, with the way you have taxied | Live | Tracking, maps and flight pages |
| Taxiways too narrow for your aircraft | On MyPreflight Map, the taxiways your aircraft's wingspan doesn't fit, in orange | Planned | Tracking, maps and flight pages |
| Airport ground detail | Taxiways, holding points, aprons and other ground elements come from OpenStreetMap with the rest of an airport. Operations move any of them by hand and put them back | Live | Airports |
| Airports from imports | Airports in your plan are created automatically, and their runways, terminals, stands and gates follow from OpenStreetMap in the background | Live | Airports |
| Airport from an IATA code | Operations type an IATA code and get the airport, its runways, terminals, stands, gates and boundary read from OpenStreetMap in the background, and see when that read fails | Live | Airports |
| OpenStreetMap upgrade | Operations review and apply airport data from OSM, ground detail included, in one read and one review | Live | Airports |
| Data quality grades | Find the airports that still need work | Live | Airports |
| Suggest a correction | Propose a fix to an airport, stand, gate, terminal or runway | Live | Airports |
| Review queue | Operations and admins accept or reject proposals | Live | Airports |
| Stand data from GSX | What GSX says about the stand you're parked at, its wingspan limit, jetway, hydrant fuel and position, reaches the review queue marked as coming from GSX | Live | Airports |
| Stand wingspan | Each stand can record the largest wingspan it takes, shown in the briefing and when picking a stand | Live | Airports |
| Fleet and operators | Manage airlines, aircraft, hold variants | Live | Aircraft and airframe continuity |
| Aircraft from imports | A registration in your plan that isn't in the fleet is added automatically, unconfirmed until operations confirm it | Live | Aircraft and airframe continuity |
| Technical logbook | Report and triage aircraft defects | Planned | Emergencies (MEL) |
| Loadsheet history | Keep every loadsheet revision and let the crew accept the last | Partial | — |

## Accounts

| Feature | In user language | Status | Decision |
| --- | --- | --- | --- |
| Setup after sign-up | A few short screens to choose the tools you fly with | Planned | — |
| Email and password sign-in | Sign in with your email and password | Live | — |
| Google sign-in | Sign in with Google once linked | Live | — |
| Discord sign-in and link | Pilots sign in with Discord once linked; join the server while linking | Live | — |
| Password reset and change | Reset by email link; change from your account page | Live | Notifications and comms |
| Email change | Move your account to a new address, confirmed by email | Live | Notifications and comms |
| Discord message switches | Turn each Discord DM on or off | Live | Notifications and comms |
| Transponder sign-in in the browser | Sign in to the Transponder by approving it in the browser with your pilot account, without typing a password | Live | Transponder |
| Signed-in sessions | See every browser and Transponder you're signed in on, and sign any of them out | Live | — |
| GSX switches | Turn the GSX integration on or off, and choose whether boarding and deboarding start by themselves when you request them through GSX | Live | Transponder |

## Platform

| Feature | In user language | Status | Decision |
| --- | --- | --- | --- |
| Installable app | Add MyPreflight to your home screen as an app | Live | Flight monitoring alerts (PWA only) |
| App updates | When a new version is ready, the installed app says so: Reload switches to it, What's new opens the changelog on the website. The account menu shows the version you're on, with the same link | Live | — |
| Side menu | Every place in the app on a rail down the left, with a narrow panel listing what's inside the one you're in. Your flight's panel holds its views, documents and readings. On a phone, the tabs and the Profile page do the same | Live | — |
| Account menu | Your name and email, Settings, the Discord community, the theme, What's new with your version, and Sign out behind the button with your initials, top right on a tablet or computer | Live | — |
| Light and dark | Follows your system theme, or pick Light or Dark in the account menu | Live | Accessibility and theming |
| Website | mypreflight.io marketing page with FAQ | Live | — |
| Changelog | Every change a pilot will notice, newest first, with the screen before and after it. The Tracker app, the Maps app and the Transponder each have their own | Live | — |

## In the brief, not built yet

None of these is built. Don't advertise them.

| Feature | Brief section |
| --- | --- |
| Sign-up without an admin (email, Google or Discord) | `../product/accounts-and-privacy.md` |
| Self-serve account deletion, email-hash and IP bans | `../product/accounts-and-privacy.md` |
| Flight-progress emails and email preference switches | `../product/decisions.md` → Notifications |
| Points, bonuses, penalties, repositioning fee, leaderboard | `../product/scoring.md` |
| Auto-finish of stale flights after about 24 hours | `../product/flight-lifecycle.md` |
| Plain-language METAR and TAF with icons | `../product/decisions.md` → Weather |
| A map of all of a pilot's past flights together | `../product/overview.md` → day one |
| In-flight fuel trend warnings | `../product/flight-lifecycle.md` → Live view |
| Mid-flight monitoring alerts (sim crash, tracking lost) | `../product/decisions.md` → Flight monitoring alerts |
| Web Push notifications | `../product/decisions.md` → Flight monitoring alerts |
| Transponder download page | `../product/transponder.md` |
| A rating of the landing or the flare in the debrief | `../product/transponder.md` → Debrief |
| Public pilot profiles, following, view counts | `../product/decisions.md` → Social |
| In-app "What's new" | `../product/brand/marketing.md` |
| "For flight simulation use only" label in the app | `../product/overview.md` → Hard lines |
| Creating unknown aircraft from open data | `../product/decisions.md` → Aircraft |
| Payments and paid features | `../product/business.md` |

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

### From the talk on 26 December 2026

Oskar liked each of these. None is scheduled. Where one changes how a screen looks, the design still has to be worked out: he approves it only after seeing a mock-up.

- **The flight is the navigation.** Six views in the order a crew lives them: departure briefing, taxi with the map, en route, arrival briefing, arrival taxi, debrief. The app moves to the next by itself, as it already does at off-block, and the pilot can always go back to any of them. It moves once for each event: a pilot who then opens something else isn't pulled back. If they touched the screen in the last few seconds, a small bar such as "Arrival briefing ready" shows instead. The Arrival briefing already opens at the planned top of descent. **Open:** whether a real descent before that should open it too.
- **Changed since you briefed.** The arrival briefing opens with a strip saying what is different since departure, such as a landing runway that is now closed. No alert is sent: crews brief again before descent anyway.
- **Connections at risk.** Some passengers and some cargo have an onward flight. A late flight shows how many connections are at risk, and the debrief says how many were missed. It is the captain's view of their passengers, not catering or announcements.
- **What the delay cost.** The debrief adds up missed connections, spoiled cargo and the compensation an airline would owe under EU rules.
  - More than three hours late on arrival: €250 up to 1,500 km, €400 for longer flights inside the EU and others up to 3,500 km, €600 beyond.
  - Over 3,500 km the airline may halve it when the delay is no more than four hours. So 280 passengers arriving in New York 3 hours 20 minutes late could cost €84,000, not €168,000.
  - It covers flights leaving the EU, and flights into it by an EU airline. Causes outside the airline's control, such as weather, are exempt.
  - The figure is for display and never touches points.
- **Where to next?** Between flights, the dashboard shows real flights leaving soon from the airport the pilot is at, instead of only "import from SimBrief".
  - The pilot keeps a hangar of the aircraft and liveries they own, and flights they can fly realistically come first. That also gets them a real registration.
  - "Plan in SimBrief" opens SimBrief with the flight filled in. When the pilot comes back with a matching plan, MyPreflight offers to brief it.
  - **Open:** where the schedules come from, and on what terms.
- **The captain's extra fuel.** Before or during boarding the pilot asks for extra fuel. SimBrief makes a new plan with it, everything else unchanged, and it comes in as the next F-PLN revision. The passengers and crew stay as they are.
  - The debrief says whether it was needed and what carrying it cost.
  - The fuel used can be entered any time after on-block, not only when closing the flight. It stays typed by hand, as on a real EFB.
  - If the figure is far from the aircraft's own, the debrief says so. No penalty: people misread.
  - **Open:** whether SimBrief lets us make the new plan for the pilot. We have no permission for that yet. Without it, a button takes the pilot to SimBrief to do it there: less convenient, but it works.
- **Technical log with consequences,** for pilots who turn it on. A firm landing is a note in the log; a very hard one takes the pilot's copy of the aircraft out of service for an inspection. Deferred defects appear in the departure briefing, such as an APU that doesn't work. It builds on the technical logbook under From the backlog, which says nothing blocks dispatch. **Open:** which of the two holds.
- **Better diversions.** Diversions work today, but no real flight has tested them; test them first.
  - A diversion is a situation handled well, like a go-around, never a failure. The debrief says so, a medical one above all.
  - While the pilot decides, every view helps: the closest suitable airports, each with its weather, NOTAMs and closed runways. The ETOPS airports' weather and NOTAMs are already followed; airports outside the plan aren't.
  - Afterwards the debrief tells what it meant for the passengers and the cargo, and "Where to next?" offers the onward flight with the same aircraft and passengers.
- **Passengers missing at the gate,** for pilots who turn it on. As boarding is about to end, the airline says three passengers have checked in but aren't at the gate: wait, or go without them?
  - Going means finding their bags in the hold, which takes time too. Either way it touches the on-time rate.
  - The moment comes from GSX's live boarding progress. GSX itself still boards everyone, so MyPreflight counts them as no-shows on the final loadsheet and says so. No new SimBrief plan is needed.
- **Passenger reviews.** After landing, a few passengers by name and seat say how it was: the landing, the turbulence, the delay, the missed connection. Each comes from something that was recorded, never made up.
  - They are put together from a few hundred short pieces written by hand, so they rarely repeat. Letting AI write them would need a decision first.
- **A NOTOC in two layers.** The full form and its PDF exist. Above them would sit only what needs the captain to act, such as "hold heating on, live animals", accepted with one press; the whole form stays below for those who enjoy it. **Open:** the design, which needs a mock-up.
- **First time here?** Before a pilot's first flight into a demanding airport, the briefing shows what makes it special: terrain, an unusual approach, curfews, places on the ground where crews take a wrong turn.
  - A first landing there earns a certificate, such as Madeira's, to show off beside the postcards.
  - "Want a challenge?" suggests flights to them, such as London to Innsbruck or to Madeira.
  - The list needn't be complete. The FAA publishes one of about 100 airports that need special captain qualification (2015, since updated), among them Kathmandu, Quito, La Paz, Tegucigalpa, Hong Kong and Aspen. In Europe airlines call them Category C: Innsbruck, Madeira and London City are the best known.
- **Month in flights.** A picture for each month, and one for the year: flights, hours, new countries, the longest flight. Made to share. It takes in the yearly recap under Claude's suggestions.
- **No logbook export.** Suggested and turned down: it helps pilots leave, and few would print it.
- **Shortened runways.** Many NOTAMs don't close a runway but shorten it, through works at one end or a moved threshold. The map would grey out the part that can't be used, and the briefing would say beside the planned runway how much less there is today and to check the performance. It never works out the performance itself. The wording varies a lot, so what the rules can't read is shown as text.
- **A friend as dispatcher.** Suggested and turned down: nobody would use it.
- **Take-off slots.** Parked, with strong doubts. A simulated slot clashes with VATSIM and SayIntentions, and MyPreflight briefs; it doesn't control traffic.
- **On-time performance.** A turnaround timeline runs against the scheduled off-block, and the pilot builds up an on-time rate, per airline and per aircraft. Only the off-block counts; a late start of boarding is a hint.
  - The targets below are by size of aircraft. We don't try to predict GSX.
  - **Open:** what is on time. The industry counts a departure less than 16 minutes late.
  - **Open:** whether it applies to every flight or only to one flown on a real schedule.

  | Aircraft | Boarding starts | Doors closed | Turnaround |
  | --- | --- | --- | --- |
  | Turboprop airliner, such as the ATR 72 | 25 min before | 5 min before | 30 min |
  | Regional jet, such as the E190 | 30 min | 10 min | 35 min |
  | Narrowbody up to the A320 | 35 min | 10 min | 45 min |
  | Larger narrowbody, such as the 737-800 and A321 | 40 min | 10 min | 50 min |
  | Widebody, such as the A350 and 777 | 45 min | 10 min | 90 min |
  | A380 and 747 | 50 min | 10 min | 120 min |
  | Freighter | — | 10 min | 90 min |
  | Business jet | 15 min | 5 min | — |

  Only some of this is published. American Airlines boards for 35 minutes on the A319 and A320 and for 40 on the 737, the A321 and every widebody. EUROCONTROL's scheduled turnaround in 2019 averaged 49 minutes for medium and 92 for heavy aircraft. Airbus's own shortest full turnarounds are 52 minutes for the A321, 55 for the A330-300, 62 for the A350-900 and 90 for the A380. The other figures are estimates for Oskar to correct.

#### Winter and weather

- **A winter operations card** in the briefing, there only when it matters:
  - **De-icing.** The weather says when it is likely. The holdover time, how long the fluid protects the aircraft, comes from the FAA's published tables for the weather and the fluid, and the whole table can be read. GSX names the fluid types.
  - A timer runs from the de-icing. It isn't always at the gate, so the map shows the de-icing pads.
  - A section explains de-icing, because most flight simmers have never learned it.
  - **Runway condition codes** from SNOWTAMs, 6 for dry down to 0, for each third of the runway, in the arrival briefing and as colours on the map. Oskar wants this one before the launch. **Open:** whether the FAA's NOTAMs carry SNOWTAMs for airports outside the US.
  - The codes would come from the first of these that has them: the SNOWTAM, the text of the real-world ATIS, then the runway state in the METAR, which gives the deposit, depth and braking but not the codes. In September 2021 the FAA said its system couldn't store other countries' SNOWTAMs in the new format; we haven't checked whether it can now.
  - **Every NOTAM about de-icing** at the airport gathered in one place, such as Oslo's.
  - De-icing comes before the launch or as the first feature after it.
- **Turbulence on the way.** "Expect moderate turbulence over Greenland", with the flight levels, in the briefing and on the map, from SIGMETs and forecasts, beside the weather charts SimBrief puts in the plan. Briefing only: a real EFB can't see the seatbelt sign, and pilots sleep over the Atlantic.
- **Crosswind guidance.** The wind across each runway is already shown. Add a guideline per aircraft type and mark a runway beyond it as dangerous. It is guidance, not a limit, because limits depend on the airline and the state of the runway.
- **Landing aids out of service.** NOTAMs that put an ILS, the approach lights or a PAPI out of service, on the arrival briefing beside the planned runway and on the map. The sim's own ILS may still work.
- **Weather check of the alternates.** Turned down: SimBrief does it.

#### Route and dispatch

- **Conflict zones and closed airspace** on the map and in the briefing, with the reason. Some airspace is closed to everyone or avoided by most. Some depends on the airline: Lufthansa can't cross Russia, a Chinese airline can. EASA publishes its bulletins as documents, so a short list kept by hand may be enough. **Open:** whether an API exists.
- **Reasons for extra fuel:** weather, ATC delays, tankering, the captain's own judgement. The debrief looks at each in its own way. **Open:** fuel prices by airport aren't public, so what tankering saves would be a rough figure.

#### Career and events, all switched on by the pilot

- **Crew rest.** After a long flight the crew rests before the next one, and "Where to next?" follows it.
- **Events in flight,** such as a medical emergency, with the choice to divert. The pilot picks which kinds can happen. Low priority, after the launch.
- **Captain's announcement.** A short text to read out, filled from the flight: time, weather, turbulence, delay. Each airline has its own way of saying it, which needs research: Lufthansa, British Airways, American, Delta and JetBlue first. Niche, but nice.

#### Gamification

- **Ranks** shown as stripes, from hours and from what the pilot controls. Never from lateness, which usually isn't the pilot's fault.
- **Certificates for sets of airports:** every demanding airport in Europe, all European capitals, all Scandinavian capitals. They stand beside the postcards.
- **Points for each flight:** 100 for a flight, rising to about 140 with its length, so two short flights still earn more than one long one. That is on purpose, and flying many short hops for points is fine: twenty short flights teach more about landings and the aircraft than one long one, most of which is watching the autopilot. More for following procedures, such as the right flaps for takeoff or the cabin signs before landing. **Open:** whether points are only ever added. The scoring rules have a repositioning fee and a penalty for unfinished flights.
- **A gentle rhythm:** a streak of weeks, never of days, and small weekly challenges such as landing somewhere new.
- **Seasonal events:** ski season in the Alps, summer to the Greek islands, Christmas in Rovaniemi. Each ends in a postcard or a certificate and gives us something to post.
- **Friends' flights** on the dashboard. Far future.
- **Turned down:** personal bests per route, and milestones for an aircraft, because the postcard stamps are enough.

#### Money

- **A supporter tier, not a paywall.** Everything core stays free. Supporters get what costs money each time it is used, such as plain-language NOTAMs, and extras such as a badge or special postcards.
- **Working with add-on developers:** feature a new airport or aircraft in "Where to next?", later with a referral link that earns a share and says so. **Open:** how this fits "No ads".

#### Turned down

- **Tips written by pilots about an airport.** They need moderating, and pilots fly different scenery of the same airport, so a tip that is right for one is wrong for another.
- **Translations,** until there is a very large community and people who can write each language natively. Good English beats a poor translation.
- **A theme that follows daylight at the aircraft.** The pilot sits in a dark room at home, not over Dallas. Following the device is right.

#### From Claude's criticism of the product

Oskar asked Claude to criticise the product and answered each point. What he decided is in `product/`; these are the ideas he liked.

- **What MyPreflight is, in one sentence.** Oskar's: one complete briefing solution, from pre-flight through detailed taxi maps to the Transponder that tracks the flight. He was also fine with "the most realistic briefing for flight simmers". What efbX can't match, in his view, is the maps: how real they look, and NOTAMs drawn on them. **Open:** the final wording.
- **Challenges and rewards are never pushed.** A pilot who only wants to fly just flies.
  - A switch in the setup screens shows or hides them.
  - The app learns: those who join in see more of them, those who skip them see fewer.
- **Features appear one by one.** A new pilot isn't told about postcards before the first flight. After it: "By the way, we give out postcards, and you just received one."
- **The Transponder starts with the simulator.** Someday. **Open:** how this fits "no installer, registers nothing"; it would need an entry in the simulator's own start list.
- **Points for a landing,** if they are ever built. Today the debrief only shows the figures. Oskar's ideal is about 300 ft a minute at touchdown, a slightly firm landing, so the softest one isn't the best.
- **VATSIM's ATIS on the map,** after the launch. Controllers usually follow the real NOTAMs, but the runways in use can differ from the real airport's.
- **Where to next?** should be able to change where its flights come from.
- **SimBrief as a risk.** Oskar isn't worried: we read plans the same public way as every add-on, so closing it to us would close it to everyone.
- **How pilots hear about the launch.** **Open:** to be researched.
- **Turned down:** listing which features stay free forever. What depends on others can't be promised, and he finds what we say today clear enough.

### Collectibles and profile

- Virtual type ratings: a certificate, never a lock on an aircraft. A few types cover most pilots: the A320 family, 737, A330 and A340, A350, and 777. Quality comes first. A short course per aircraft type (e.g. 10 sentences on operating the 777, then about 5 questions; a few hundred questions in total), shown as a certificate or badge on the profile. Content from AI, checked by airline experts or the community. Alternatively earned by experience, e.g. 25 flights on type.
- Yearly postcard editions, so pilots revisit cities to collect the new one.
- Physical postcards mailed to subscribers.

### Pricing

- A subscription of about one dollar a month once there are many pilots, say 10,000. With few pilots and well over a thousand airports, anything that costs money for each airport doesn't pay for itself.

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

### From the criticism of the product

Added by Claude while Oskar answered; he hasn't confirmed them.

- Use the registration, when it is known, to pick the right cabin among an airline's several.
- A hint beside the name field: "This shows on anything you share."
- When a pilot flies on VATSIM, its ATIS wins over the real-world one.
- For pilots who want career realism, their aircraft stays where they left it.
- Points count only for a real takeoff and landing, with no slewing in between.
- On the first flight, show only the essentials of the briefing, and details such as the NOTOC after a few flights.
- Make the Transponder easy to forget: it updates itself and stays out of sight.
- Virtual type ratings: decide where the lessons come from, because aircraft and add-on manuals are copyrighted.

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

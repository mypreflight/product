# Transponder

The Windows connector that streams flight data from the sim: what it does, how it updates, and how connection problems are shown.

Last reviewed: 2026-12-27

## Name and idea

Developed as **Transponder**. The public name isn't final.

Like a real transponder, it reports the aircraft's state. Our design is "ADS-B over HTTP": flight-tracking networks collect ADS-B from receivers; in our system the receiver is a server, so the program on the pilot's PC that transmits is the transponder. Slightly silly, deliberately so: flight geeks enjoy having their own transponder running at home.

Its icon carries the same idea: the MyPreflight wing in white on an indigo tile, inside fading rings, like a transponder answering a radar. At the smallest sizes it drops to the wing and one ring, so it stays legible.

## What it sends

The same kinds of fields a real transponder sends: position, ground speed, vertical speed, weight on wheels (airborne or not) and similar, roughly every 15 to 30 seconds.

- It sends positions only under the callsign of the pilot's current flight, and with no current flight it sends nothing. The callsign set on the aircraft in the sim is ignored.
- A pilot flying outside MyPreflight can type a callsign by hand: two to twelve letters, digits or hyphens.

### Takeoff and landing recording

For the debrief, the Transponder also records each takeoff and landing in detail.

- It records while the aircraft is on a runway or rolling faster than 40 knots, or flying less than 5,000 ft above the ground. That covers lining up, the takeoff roll and the climb to about 15 NM, and the approach from about 15 NM to the runway exit. Go-arounds, bounces and touch-and-goes fall inside it.
- It reads the sim about eight times a second below 200 ft and on the ground above 40 knots, and once a second otherwise: position, true altitude, height above the ground, airspeed, ground speed, vertical speed, pitch, bank, heading, G, the gear and flap handles, and whether the aircraft is on a runway.
- It also sends the values the sim records at each touchdown, such as the sink rate and pitch, and notes the sim rate and slew mode, so a landing flown sped up or slewed can be told apart.
- It records only for the pilot's current flight while it's transmitting, from check-in until the flight is closed. There's no setting: every pilot's flights are recorded, like their positions.
- It sends what it recorded every 30 seconds.
- The recording is kept as the sim gave it. MyPreflight works out the takeoff and the landing from it, so a better analysis later applies to flights already flown.
- Only the flight's captain can see the recording.

### Debrief

The Debrief page shows the captain how they flew the takeoff and the landing, drawn from the recording. It is Flight debrief, the last view in the flight's menu, where it opens at takeoff, and as a view of its own on a finished flight.

- The takeoff shows the runway with the path over it, the lift-off point, the roll and its share of the runway, the speed at lift-off, the rotation and the climb.
- The landing shows where the aircraft touched down, the rollout and the exit it took, the sink rate at touchdown, the approach and the flare.
- The approach is drawn beside a 3° path and the localiser's full scale, so the pilot can compare. It is not a verdict.
- The sink rate is the sim's own touchdown value, or worked out from the altitude when there is none. The sim's vertical speed isn't used for it, because it trails behind what the aircraft is doing.
- The taxiways and the exit show only at airports whose ground detail we hold. Elsewhere the runway is drawn alone.
- A flight with no recording says so and draws nothing in its place.
- The debrief shows the figures and gives no verdict such as "flare quality: good". Nothing is judged on data we can't trust.

## Footprint

- Windows only. Linux users can try Wine; no macOS or Linux builds, since they aren't worth the complexity now.
- One portable .exe. No installer, by choice.
- The one thing it puts outside its folder is a shortcut on the pilot's desktop. See Desktop shortcut below.
- It never starts with Windows on its own and registers nothing, so deleting its folder and the desktop shortcut removes it completely.
- If its folder can't be written to, it still runs, but without remembering the sign-in or keeping a log, and its screen says so. It never writes anywhere else instead.
- Console app running beside the sim, about 20 MB of RAM. Deliberately lightweight, so the sim isn't affected. This is a major selling point.
- Runs on the sim PC.
- Everything it's built from is checked every day for known security issues, and an update to any of it is reviewed before it ships. Nothing it relies on can change without that review.
- Sign-in through the browser only. See below.

## Sign-in

- The Transponder never asks for a password. It shows a short code and opens MyPreflight in the browser, where the pilot signs in the usual way (password, Google or Discord), checks that the code matches and approves. A pilot who didn't start the sign-in declines it instead.
- The code can be typed on any device, so the browser doesn't have to run on the sim PC.
- Only a pilot account can sign the Transponder in. A browser signed in to an Operations or admin account can't approve or decline the code; it offers to sign out, and signing back in as the pilot returns to the same code.
- A code lasts 10 minutes and works once.
- A Transponder sign-in lasts 90 days from its last use, so a pilot who flies regularly approves it once.
- The Transponder can do only what it needs: read the pilot, their flight, the Discord presence and the GSX switches, report boarding and deboarding, the other turnaround services and the stand GSX has the aircraft parked at, record its takeoffs and landings, and report its own status. Everything else is refused, from account settings to approving another device. Only the Transponder can report a step as coming from GSX.
- Pilots see each signed-in Transponder, named after its computer, on their account page and can sign it out there.
- The pilot can't sign out on the Transponder while it is transmitting, so a flight in progress can't lose its tracking. Signing out ends the session on MyPreflight too. If MyPreflight can't be reached, the computer forgets the session anyway.

## Offline behaviour

No buffering, by design. If the internet drops, streaming resumes when it's back and missed positions aren't backfilled. MSFS 2024 can't be flown offline anyway, so the extra logic isn't worth it.

The takeoff and landing recording is the one exception: the Transponder holds about the last 20 minutes of it while MyPreflight can't be reached and sends it once the connection is back, because a landing can't be flown again. Nothing is kept once the Transponder closes.

## Updates

- It looks for a new version every 15 minutes and says so on its screen. Nothing downloads until the pilot asks.
- A built-in updater downloads the new version into the browser's default download folder, usually Downloads.
- It can't replace itself while running, so it tells the user a new version has been downloaded and to run it.
- Starting the new version moves the desktop shortcut to it.
- The sign-in is kept beside the program. A new version moved into the old one's folder stays signed in; one started from Downloads asks the pilot to sign in once more.
- Files carry the version in the name, so users can tell which is newer.
- The download is checked against the size and checksum published with the release. A broken or mismatched download is deleted, never kept. It's saved beside any earlier download, never over it.
- Skipping an update is allowed for now. Some future releases with breaking changes may require it.
- We work carefully to avoid breaking changes in the first place.

## Desktop shortcut

- The first time it starts, the Transponder puts a **MyPreflight Transponder** shortcut on the pilot's desktop. It needs no admin rights.
- From then on the shortcut opens the newest version the pilot has started. A newer version takes it over wherever it was started from. An older one started by hand leaves it alone, unless the file it opens is gone.
- A shortcut the pilot deleted stays deleted.
- It only ever changes the shortcut it made. One of the same name that the pilot made is left alone.
- Pilots who don't want it can switch it off.

## When to start it

After the doors close and boarding is finished, before pushback. See `flight-lifecycle.md`.

## Its screen

The Transponder runs in a console window, with two views of the same thing. One key switches between them, and the Transponder remembers the choice for the next start.

- **Full view**, the default. At the top, who is signed in and the version, then one line on everything it talks to: the simulator, MyPreflight, the ADS-B receiver and Discord. Each link's state reads from its shape as well as its colour. Below that, the transponder itself, laid out like the face of a real one: callsign, squawk, mode, tail, ground speed and the time of the last accepted report. Then the current flight with what Discord shows, and the turnaround while GSX works the aircraft. When the log is open, it fills the space left over.
- **Simple view.** The MyPreflight wordmark and the four readings a transponder shows: callsign, squawk, mode and tail. It still shows whatever the pilot has to act on: a sign-in code, a fault, an update or debug mode.

In both views the keys sit on the bottom row of the window. A key held down counts as one press, so a hand resting on the keyboard doesn't switch a view or debug mode back and forth.

While the sim fills the screen, the Transponder still shows its state. Its icon in the Windows notification area takes the colour of a fault, standby, waiting for a flight or transmitting, and pointing at it names the callsign and how many reports have gone out. The console window's title says the same on the taskbar. The icon has no menu; the keys stay in the console.

## Connection problems

Today the app shows one generic message, roughly "the ADS-B server can't find the Transponder". It's a solid sign that something is off, but it covers very different causes:

| Cause | What happens |
| --- | --- |
| The browser | Windows and browsers put background tabs to sleep to save memory; Chrome and Firefox both do this, especially in energy-saver mode. The page then stops receiving updates although the service is fine. |
| A short internet drop | 10, 20 or 30 seconds, or a couple of minutes. |
| A sim crash | The sim is gone; the flight needs attention now. |

Direction:

- **Sim crash:** the Transponder detects it and sends a specific, urgent message: "check your flight sim immediately". Not built yet.
- **Short drop:** a grace period, no panic, because the connection may recover.
- **Can't recover:** tell the pilot as soon as possible, with a push notification on their phone or tablet.
- **The flight never ends because of it.** A lost connection only raises the alarm.
- **Open:** how long to wait before the notification, somewhere between 2 and 5 minutes, decided after testing on Oskar's PC. It may depend on the phase of flight.

## Debug mode

When something goes wrong, the pilot can record everything the Transponder does and send it with a bug report.

- One key turns debug mode on or off. It's off at every start.
- While it's on, every line the Transponder logs, down to the finest detail, goes into a text file beside it, named after the day and the flight's callsign. The Transponder's screen names the file while it's on.
- The file starts with what the Transponder logged earlier in the same run, so a problem that began before the pilot switched it on is still in it.
- A new flight, or midnight, starts a new file.
- For GSX it records what GSX offered when the Transponder connected, everything GSX sent apart from the drawing of its own menu, and why the Transponder did or didn't start boarding or deboarding.
- Sign-in secrets never go into it. The everyday log stays as short as before.

## Status on the flight page

While a flight is the pilot's current flight, the Transponder tells MyPreflight that it's running, whether it's connected to the simulator, whether it has found GSX and whether it serves the turnaround's counts to the browser on its computer. It does so every 15 seconds, and straight away when the simulator or GSX connects or drops.

A pilot with the GSX integration on sees this on their flight page, as a second line of readings under MyPreflight's own AOC and ADS-B:

| Reading | Green | Amber | Red | Gray |
| --- | --- | --- | --- | --- |
| XPNDR | The Transponder reported in the last 45 seconds | It has stopped reporting | — | Nothing heard from it yet, or AOC is down, so MyPreflight can't tell |
| SIM | The Transponder is connected to the simulator | It isn't | — | Unknown, because XPNDR isn't green |
| GSX | The Transponder is reading GSX | GSX isn't running, or hasn't been found yet | GSX runs without the ground service feed the Transponder reads | The Transponder is set not to read GSX, or unknown because XPNDR isn't green |

The rules:

- Each reading is its name in the colour of its state, with no word beside it; pointing at it names the state. See `brand/design-rules.md`.
- The Transponder reports its status whatever the GSX switches say. Only the second line waits for the integration to be on.
- The Transponder looks for GSX every 20 seconds. A GSX that runs without the ground service feed is asked again on the same interval, so one that's still loading turns green once it offers the feed.
- Nothing is kept. A Transponder that stops reporting, because it was closed or the internet dropped, reads amber after 45 seconds. A Transponder too old to report reads gray.
- Only the Transponder can report its status, and only for the pilot's own flight.

## Integrations

- GSX Pro: the automatic boarding and deboarding steps, the turnaround's progress, the other turnaround services and the stand the aircraft is parked at. All are below.

### GSX switches

Each pilot has three GSX switches in their settings:

| Switch | Starts as | What it does |
| --- | --- | --- |
| GSX integration | Off | Master switch for the automatic steps. The Transponder reads GSX and shows the turnaround either way. |
| Automatic boarding | On | Boarding starts by itself when the pilot requests it through GSX. |
| Automatic deboarding | On | Deboarding starts by itself when the pilot requests it through GSX, and finishes by itself when GSX completes it. |

The two automatic switches apply only while the integration is on. Turning the integration off keeps their positions, so turning it back on restores the pilot's choices.

With the switches on, the Transponder starts boarding when the pilot requests it through GSX on a checked-in flight, and starts offboarding when they request deboarding on a flight that's on block. If deboarding is requested before on-block is reported, the Transponder waits, and starts offboarding once on-block is reported if GSX is still running it. When GSX completes deboarding, the Transponder finishes offboarding, however it was started. A bypassed deboarding doesn't count, because passengers weren't seen off. Finishing boarding stays with the pilot, because it needs the final loadsheet, and nothing is ever sent to GSX.

Pilots change the switches on their account page. The integration starts off, so nobody gets the automatic steps without asking for them. Only pilots see and change these switches.

- A new pilot chooses it in the setup screens after sign-up (December 2026). Until those exist, and for a pilot who skips them, it starts off, because not every pilot flies with GSX.

### Turnaround progress

While GSX runs boarding or deboarding, the Transponder shares its progress with MyPreflight, and the briefing shows it live: boarding on the Preflight tab, deboarding on the Arrival tab. The flight progress card shows the estimate too, while either runs. On a cargo flight they read as loading and unloading cargo, without a passenger count, because GSX doesn't board passengers then.

What's shown, exactly as GSX counts it:

- passengers boarded, or off, out of the total;
- checked bags, as a percentage;
- cargo per hold (front, rear and so on): units loaded or unloaded out of the total, in the unit GSX counts, such as ULDs, with the trip of the cargo train serving the hold, such as trip 3 of 5;
- when it finished, or an estimate of when it will.

The rules:

- Only with the GSX integration on. With it off, nothing is shared, and the Transponder still shows the turnaround on its own screen.
- The figures are GSX's own, and they can disagree with ours. GSX takes the passenger count from SimBrief, so it usually matches the manifest, but not always. GSX simulates cargo on its own, ULDs included, so its holds and counts won't match the cargo manifest. The difference is accepted: the figures are for display only and never change the manifest, the loadsheet or the NOTOC.
- Boarding or deboarding is finished when GSX says so, not when a counter is full. All the passengers can be aboard while a hold is still loading.
- GSX gives no time remaining, so MyPreflight estimates it from how fast the passengers and each hold have moved so far. The finish is the latest of those estimates. Until there's progress to measure, it reads as estimating.
- A change, such as GSX starting or completing the service, is shared straight away, and the counts every few seconds. As with positions, nothing missed is sent later.
- On the computer the Transponder runs on, the captain's flight page reads the counts from the Transponder itself every 2 seconds, so they move as GSX counts. The browser asks once whether MyPreflight may reach apps on this computer. Saying no, or opening the flight on another device, shows the counts MyPreflight has. The estimate always comes from MyPreflight.
- When updates stop, because GSX or the Transponder was closed, the figures stay with the time they were last seen, without an estimate.
- Only the Transponder can share progress, and only for the pilot's own flight.
- **Open:** whether GSX reports cargo while deboarding. GSX's release notes say it reports cargo progress per hold, and its cargo trains do unload, but no recording has shown cargo during deboarding yet. Until one does, deboarding may show passengers and bags only.

### Other turnaround services

With the GSX integration on, the flight's activity log shows each change GSX reports for refuelling, catering, the jetway, stairs, ground power, de-icing, water, toilet service, cleaning and pushback: requested, started, finished or skipped, with the company GSX names for it.

- From check-in until the flight is closed, and only for the pilot's own flight.
- What GSX shows when the Transponder first sees the flight is where it starts counting. A service finished on the previous flight isn't logged again.
- Each change is logged once, however often it's sent. A change missed while the Transponder was offline isn't sent later.
- The entries only describe the turnaround. None of them moves the flight on.
- Planned: GSX's pushback reports off-block, the way boarding already starts from GSX.

### Stand from GSX

When GSX has the aircraft parked at a stand, the Transponder tells MyPreflight which one, with what GSX says about it.

- MyPreflight fills the flight's stand from it only while the stand is empty, so a stand the pilot or Operations entered is never replaced. The departure stand can be filled until boarding starts, the arrival stand from on-block until the flight is closed. A diverted flight's arrival stand is never filled.
- GSX names stands its own way, such as "Terminal 5C (551-596)|Stand 564". MyPreflight takes the stand's name from the end, ignores words like Gate or Stand in front of it, case, spaces, dashes and leading zeros, and fills the stand only when exactly one stand at the airport answers to it. Otherwise nothing changes.
- The match is strict because the arrival stand can't be changed after on-block, so a wrong stand filled then would stay.
- The activity log shows the change as coming from GSX.
- What GSX says about the stand goes to Operations as a proposal. See `platform-rules.md`.
- Only with the GSX integration on, from check-in until the flight is closed.

## Planned

- A download page. It doesn't exist yet and is a launch blocker. It must highlight the small footprint, that it's open source (anyone can inspect it), and how it's kept up to date. Agents draft it; Oskar reviews.

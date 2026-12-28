# Airport traffic

The paths real aircraft just flew into and out of an airport, replayed on the map, so a pilot can brief the arrival or departure. What is decided, what the research found and what is still open.

Last reviewed: 2026-12-28

**Planned**, after the launch. Nothing is built in the app. A prototype for Amsterdam (EHAM) was made on 28 December 2026 from real traffic, and Oskar found it promising.

## What it is for

- Charts say how an airport can be flown. Recent traffic shows how it is being flown now: which runways are in use, where arrivals are turned onto final and which way departures leave.
- The pilot watches the last minutes of traffic as a replay and knows what to expect.
- Like everything in MyPreflight, it is for flight simulation only.

## Decided

- **Built after the launch,** not before.
- **Paths only.** The pilot needs to see the paths flown. Exact times aren't needed.
- **The last 10 to 20 minutes are enough.** An hour isn't needed.
- **Any airport, on demand.** It is read when a pilot asks for it.
- **As few reads as possible,** from Flightradar24 and from any other service.
- **Flightradar24 is preferred.** Open sources are used if it isn't available.

## The prototype

- It replays 20 minutes around Amsterdam, 09:34 to 09:54 UTC on 28 December 2026: 29 arrivals and 38 departures that came within 100 nm.
- The pilot can play it or move through it at three speeds, show arrivals, departures or both, search, and pick a flight to highlight its path. Zoomed in, the airport is drawn as [MyPreflight Map](mypreflight-map.md).
- Arrivals and departures have different colours.
- It is a recording, not live.
- An earlier version covered a full hour and added landing times, a count of flights per runway, typical heights and speeds on the approach, and the weather. Oskar asked for the paths only, so these were taken out.

## What the research found

### How few positions still draw a good path

Every position comes with the aircraft's heading and speed, so the curve between two positions can be worked out. The test took one recorded hour at Amsterdam, kept only some of the positions, and compared the paths with the full recording. It covers three periods of 20 minutes and the flights within 40 nm.

| Over 20 minutes, a position every | Moments read | 90% of the path is within | The worst 1% is off by more than |
| --- | --- | --- | --- |
| 2 min | 11 | 0.35 nm | 0.9 nm |
| 3 min | 7 | 0.7 nm | 2.1 nm |
| 5 min | 5 | 2 nm | 4.8 nm |
| 10 min | 3 | 4.8 nm | 8 nm |

- With a position every 10 minutes, 13 of 131 flights had no path at all. At 5 minutes or less, every flight had one.
- Straight lines between positions are much worse: 1.9 nm instead of 0.7 nm at 3 minutes.
- The full recording has a position about every minute at best, so these figures compare with that, not with the exact path.
- The prototype uses 7 moments, 3 to 4 minutes apart. There, 90% of the path is within 0.9 nm and the worst point is 2.6 nm off.
- The last stretch to or from the runway is estimated from the flight's direction and the runways in use. For all 31 flights where that was needed, the runway matched the full recording.
- All of this is one airport on one morning, with one landing runway in use. A quiet airport, or one changing runways, is untested.

### How to keep the reads low

- **Share one replay.** Pilots who ask for the same airport within the next 20 minutes can get the replay already made, marked with its time. Nothing new is read.
- **Never read the same moment twice.** The past doesn't change.
- **Read only when asked.** An airport nobody opens costs nothing.
- **One queue for all airports,** with a limit per hour, that stops when the source refuses.

With 7 moments and a replay kept for 20 minutes, one airport costs at most 21 reads an hour however many pilots open it. That holds if arrivals and departures come in one read; if they need one each, everything doubles.

### Sources looked at

| Source | What we found |
| --- | --- |
| Flightradar24, public map | Used for the prototype. It gives past positions, so a replay can be made at the moment a pilot asks. We have no agreement for it |
| Flightradar24, official service | Needs a paid key. Price, terms and access to past traffic not checked |
| Open sources, such as adsb.lol and adsb.fi | What we could reach shows only the traffic now, so a replay on demand would mean recording every airport all the time. adsb.lol asks automated programs to use its service with a key, which we haven't tried |

## Open

- **Open:** the terms for Flightradar24's data. We need to know we may use it before building on it, because our rule is open or properly licensed data only.
- **Open:** the cost. A paid source goes against "free sources first", and with few pilots anything paid per airport doesn't pay for itself.
- **Open:** whether one read returns both arrivals and departures at a busy airport. The one test returned exactly 200 flights, which may be a limit.
- **Open:** how many moments to read. The tests point to 7 over 20 minutes.
- **Open:** how long one replay is shared before a new one is made. The research assumed 20 minutes.
- **Open:** where the pilot finds it: the Approach view, Preflight for the departure, the airport's page, MyPreflight Maps, or several of them.
- **Open:** whether it needs an account.
- **Open:** what the pilot sees at an airport with little or no recent traffic.
- **Open:** what to call it.

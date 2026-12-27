# Launch plan

Where MyPreflight stands, what's left before launch, and how we'll measure the beta.

Last reviewed: 2026-12-27

## Status

Private beta. No outside users yet. Everything is free. All core features work end to end (sign-up, SimBrief import, briefing, Transponder tracking, post-flight, flight page, map history), tested by hand over about 60 completed flights. The remaining work is polish.

## Launch bar

No launch until the features are satisfying, onboarding exists, and top-level marketing materials are ready. A polished experience is how we stand out.

## Timeline

| When | What |
| --- | --- |
| Christmas break | Lots of development time; bring MyPreflight Maps and the app together |
| January 2027 | Launch, open to everyone: anyone can sign up. There is no closed test group and no separate quiet beta first |

It was planned for the end of 2026. Moving it has no consequence, and nothing ships over the holidays just to meet a date.

Order of work: polish, then a round of first-user feedback, then new features.

## Before launch

- [ ] Onboarding, with setup screens after sign-up
- [ ] Signing up on MyPreflight Maps. Signing in is built, with the weather, NOTAMs and closures behind it. On its Weather, ATIS and NOTAMs tabs, sign-up takes the place of the date it opens
- [ ] Each pilot's own copy of an aircraft; see `decisions.md`
- [ ] Passengers on every imported flight, with the cabin layout found from the aircraft type; see `decisions.md`
- [ ] FAA production access for NOTAMs: asked for in December 2026, expected after the New Year
- [ ] Transponder download page
- [ ] Security audit (Oskar does it himself). Already in place: everything MyPreflight and the Transponder are built from is checked every day for known security issues, and updates are reviewed before they ship.
- [ ] UI polish: one consistent look across dozens of views, modals and components; high-value information shown well (e.g. cargo types and cold-chain details are currently shown poorly); the look of MyPreflight Maps brought to the maps in the app; mobile improvements in places; small, easy sign-up bugs
- [ ] Outstanding map history (faster) and flight page
- [ ] In-flight live view
- [ ] Licence change
- [ ] Marketing materials

## Onboarding flow

1. Sign up.
2. Set up the experience, the way Windows does on a new computer: a few short screens to choose the tools the pilot flies with, the GSX integration among them. Every screen can be skipped.
3. Import from SimBrief.
4. Get briefing materials right away and be impressed.
5. Trust us enough to download the Transponder.
6. Track a flight.

Trust on the first screens is critical: users have to run a local app on their sim PC, and without it half the tracking features are lost.

## Beta metrics

- Number of users
- Number of flights
- Number of Transponder connections

Funnel analysis (import → flight started → completed, and where users get stuck) and Hotjar-style UX analytics come later, in their own session.

## Feedback

GitHub issues and Discord. An in-app feedback system maybe later; it would slow development now.

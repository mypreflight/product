# Brand identity

How MyPreflight looks.

Last reviewed: 2026-10-20

Values below were read from mypreflight.io and the app on 2026-10-20. UI rules built on them are in `design-rules.md`.

## Character

- **Brand type:** a professional, faceless product brand. No founder's face.
- **Style:** minimal yet professional. Rich, thought-through minimal; never the kind of minimal that looks like there's nothing to say.
- **Three words:** precise, professional, dependable.
- **No airline logos.**

## Name

| Where | Form |
| --- | --- |
| Prose, titles, alt text, notifications | **MyPreflight** (one word, capital M and P) |
| Logotype beside the mark | **mypreflight**, all lowercase: `my` in Noto Sans 400, `preflight` in Noto Sans 700 |

The two forms are not interchangeable. Never bold the whole logotype.

## Logo

| File | What it is |
| --- | --- |
| `assets/mypreflight-mark.svg` | The mark, vector, indigo `#6875F5` |
| `assets/mypreflight-icon-512.png` | App icon, 512 × 512 |
| `assets/mypreflight-icon-180.png` | Touch icon, 180 × 180 |
| `assets/mypreflight-maps-icon-512.png` | MyPreflight Maps icon, 512 × 512 |
| `assets/mypreflight-social-card.png` | Social card, 1200 × 630: mark, logotype, headline and a live-map screenshot |

**MyPreflight Maps has its own icon:** a white map pin on Indigo 500 with the mark inside, in indigo. The main app has the mark in indigo on Gray 50, so the two are easy to tell apart.

**MyPreflight Maps has its own splash:** the end of runway 33 at Warsaw Chopin, drawn as MyPreflight Map draws it, with its red number and the logotype followed by "Maps". It fills the screen, in light and dark, instead of the Gray 50 ground below. It shows on phones and tablets only.

The rest of how Maps looks and sounds is in [MyPreflight Maps brand](maps.md).

The Maps icon comes from the mypreflight/maps-app repo, the others from mypreflight.io. The wordmark is live text in Noto Sans, not an image: set it with the weights above.

The name, the logo and everything in `assets/` are not covered by this repo's CC BY 4.0 licence. All rights reserved.

## Colour

| Role | Name | Value |
| --- | --- | --- |
| Primary accent | Indigo 500 | `#6875f5` |
| Accent hover, pressed | Indigo 600 | `#5850ec` |
| Accent tint | Indigo 50 | `#f0f5ff` |
| Brand background (splash, app icon) | Gray 50 | `#f9fafb` |
| App shell background (light) | Gray 100 | `#f3f4f6` |
| Dark background | Gray 950 | `#030712` |
| Body text (light) | Gray 800 | `#1f2937` |
| Muted text | Gray 500 | `#6b7280` |

- The app and the website use exactly this indigo. Other indigos are a visibly wrong hue next to the mark.
- Semantic colours (success, warning, info, danger) are for status only and always come with a word or icon.
- The website body is white in light mode.

## Type

| Use | Font | Weights |
| --- | --- | --- |
| Everything: headings, labels, body, controls | **Noto Sans** | 400 and 700 (the app also uses 600 for titles) |
| Figures people compare or sum: weights, fuel, times | **Roboto Mono**, tabular figures | 500 |

Noto Sans covers Latin and Latin Extended, so Polish diacritics work. Its OFL licence ships with the website.

## Imagery

- Real product screenshots only: component crops from the running app, never mock-ups or invented numbers. See `screenshots.md`.
- Postcards are the one AI-generated artwork: flat-vector travel posters, one per city.

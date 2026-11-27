# Moncton Lunar Calendar — Notion widget

A wide, short widget for Notion that shows the Moon phases for the next 7 days
as seen from **Moncton, New Brunswick, Canada** (Northern Hemisphere, Atlantic Time),
over an animated starry night sky.

- Phases are computed in the browser (Meeus, *Astronomical Algorithms*), so the widget
  updates by itself every day — no external service needed.
- The phase shown is the Moon at 9 pm Moncton time. Principal phases (New, First Quarter,
  Full, Last Quarter) are labelled on the Moncton calendar day on which they occur.
- Each Moon is a real photograph re-lit per pixel as a sphere to show the phase.
- **Blood Moons:** total lunar eclipses are predicted in the browser (Meeus ch. 54). On the
  Moncton calendar day of greatest eclipse, the photo itself is re-graded into a
  soft #A11D33 crimson palette and its lower rim drips. The drips are made of the Moon's
  own surface: they sway and swell as if about to fall, and every 6–12 s one of them lets
  go. It is labelled "Blood Moon". The eclipse is marked whether or not it is above Moncton's horizon.

## Preview a date

Add `?date=YYYY-MM-DD` to the URL to start the calendar on that day, e.g.
`?date=2026-02-28` shows the total lunar eclipse of March 3, 2026.

## Use in Notion

1. Publish with GitHub Pages (Settings → Pages → Deploy from a branch → pick this branch, `/ (root)`).
2. In Notion, type `/embed` and paste the Pages URL
   (`https://<user>.github.io/<repo>/`).
3. Resize the embed to a wide, low block (about 160–180 px tall).
   The page background is transparent so the rounded corners show Notion's background.
   If a host shows white corners, add `?bg=191919` (Notion dark mode) or `?bg=ffffff`.

## Credits

Moon photograph: **"FullMoon2010.jpg" by Gregory H. Revera**, via Wikimedia Commons,
licensed [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
Cropped and re-lit to show each phase (`assets/moon.jpg`).

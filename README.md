# Moncton Lunar Calendar — Notion widget

A wide, short widget for Notion that shows the Moon phases for the next 7 days
as seen from **Moncton, New Brunswick, Canada** (Northern Hemisphere, Atlantic Time),
over an animated starry night sky.

- Phases are computed in the browser (Meeus, *Astronomical Algorithms*), so the widget
  updates by itself every day — no external service needed.
- The phase shown is the Moon at 9 pm Moncton time. Principal phases (New, First Quarter,
  Full, Last Quarter) are labelled on the Moncton calendar day on which they occur.
- Each Moon is a real photograph re-lit per pixel as a sphere to show the phase.

## Use in Notion

1. Publish with GitHub Pages (Settings → Pages → Deploy from a branch → pick this branch, `/ (root)`).
2. In Notion, type `/embed` and paste the Pages URL
   (`https://<user>.github.io/<repo>/`).
3. Resize the embed to a wide, low block (about 160–180 px tall).

## Credits

Moon photograph: **"FullMoon2010.jpg" by Gregory H. Revera**, via Wikimedia Commons,
licensed [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
Cropped and re-lit to show each phase (`assets/moon.jpg`).

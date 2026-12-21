# Progress

## 2026-12-21 (MacBook) — before Yalda night

- Fal-e Hafez no longer waits for the language model: `data/site/hafez-fal.json`
  now holds every ghazal's text, and it is fetched while the cover is shown.
- Downloads: a part that sends nothing for 9 s (or goes silent for 15 s) is
  asked for again; the engine and the model download side by side.
- Cover opening: its pages are laid out ahead of time, the book keeps one
  picture while it moves, and the loading line waits until the motion ends.
- iPhone Safari: turning pages showed the old page mirrored through the new
  one, and the covered page through the old one. Fixed.
- Taps on the round buttons while a fal is closing or opening are ignored.
- Phone: the poem page buttons wrap to a second row; the cover loading line
  is short.
- Yalda look (Dec 20–23, Tehran time; `?yalda=1` / `?yalda=0` to test):
  big red Fal button, greeting on the first spread, a painted still life
  (candle, pomegranates, watermelon).

- Later the same day: the phone's Back button turns the book back one page
  (each turn leaves a history entry); on phones the small buttons and
  links answer to taps in a wider band; the "how it works" page has a
  short phone version. The Yalda line on the cover was removed and the
  big Fal button moved back above the search button.

## 2026-12-21 — phone check

- iPhone (also an iPhone 13): everything smooth.
- Samsung A17: the cover opening still stutters. Paused on purpose.
  Next time: record a performance trace of the opening from the Samsung
  (USB debugging + chrome://inspect on the Mac), then lower the drawing
  work without changing the look (ready-made shadow images instead of live
  blurs, fewer separate 3D layers, no clip-path animation on the boards,
  smaller raster size of the zoomed cover).

- Fixed: on phone-size screens the flower-and-bird drawing of the right page
  floated beside the book during the cover opening (a Yalda rule showed it
  inside the still hidden page).

- Fixed: at the end of every opening (also the fal reopening) the landed
  pages lay almost at the same depth and the browser swapped which one it
  drew, so poems flashed. Each covered page is now hidden when the next
  one lands on it.

## 2026-12-21 — full check

Every animation was checked frame by frame on a wide screen, a phone-size
screen and iPhone Safari (simulator): no flashes, mixed pages or leftovers.
Three small phone-only looks were found and left as they are for now:

- The last tapped round button stays blue (hover color sticks after a tap).
  Fix: hover color only under `@media (hover: hover)`.
- The turning page rises over the round buttons above the book for a moment.
  Fix: keep the round buttons above the book (z-index).
- During the cover opening the zooming book covers the round buttons for a
  moment. Fix: same as above.

Open: Samsung opening lag (see above); download speed on Iranian internet;
the three small phone looks above.

## 2026-12-21 — Yalda ads (Mac mini)

- Instagram @mahyarmozafar: 3 Yalda stories (hook, book video, link) and a
  25 s reel, all built from real iPhone screen recordings of the live site
  with a traditional Persian instrumental. code.with.mahyar: one link story.
- Portfolio case study (Persian + English) built on mahyarmozafar.ir,
  waiting for the final check before it goes live.

# Fret and Ink — Issue 001 Cover Reveal (Paint Bleed)

A live web animation: hot pink paint bleeds in and reveals the red Bailey
Spinn cover for Issue 001. Very slow (~10 second bleed), then the clean
cover holds. No crossfade anywhere — the cover is revealed only through the
paint, with a thin uneven pink rim at the bleed front.

## Why a web animation

The pre-rendered video versions kept looking too clean and AI-perfect. This
version draws the paint live on an HTML5 Canvas and roughens the paint edges
with an SVG turbulence displacement filter (`feTurbulence` +
`feDisplacementMap`), applied to the paint layer only — never to the cover.
The result is genuinely organic, hand-painted edges that polygon rendering
could not produce.

## How it works

- Two stacked canvases (1080×1920 backing store): the reveal canvas below
  shows the cover through a mask derived from the paint splats; the paint
  canvas above it holds only the pink rims, drips, droplets and speckles,
  and carries the SVG turbulence filter.
- The mask extends ~6px into the rim band so the displaced rim can never
  leave a black gap between itself and the revealed cover.
- Time-based `requestAnimationFrame` timeline, so the ~10s bleed paces the
  same on any display. Auto-plays on load; a Replay button restarts it.
- `cover.jpg` is the Issue 001 red cover, resized only (1080 wide) — never
  graded, filtered or cropped.

Live at https://fretandink.github.io/fret-and-ink-cover-reveal/

To make a video file for Instagram, screen-record the page while it plays.

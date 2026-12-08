# A Website That Builds Itself

A remake of the effect in the Short “I Built a Website That Builds Itself”
(https://www.youtube.com/shorts/o8c0Uh1O-1A) — personalised for Ignacio
Giordano Margni, game developer (Godot 4 · gameplay systems · 3D animation ·
multiplayer). This folder is the published portfolio (GitHub Pages):
`index.html` at the root, with project case studies in subfolders
currently `combat-fsm/`.

## Open it

Open `index.html` in any browser (double-click works — no server, no build
step, no dependencies besides optional Google Fonts).

- **Watch it build itself** (top-right) — auto-tour that scrolls through the
  page building each section, like the video.
- **↻ Replay build** — tears everything down (content hides, no skeleton
  boxes are drawn) and rebuilds via the pointer drags.
- Scrolling normally builds each section when its top passes just below
  the middle of the window (60% of viewport height), so the first boxes'
  pointer drags happen fully in view.
- The finale’s particle words (`IGNACIO ♥ GAME ON`) and the floating
  coloured bits are canvas effects; move the mouse over the words to scatter them.

## How the build effect works

Every animated block is `<div class="b"><div class="in">…</div></div>`:

1. `.assembling` — the block flies in invisibly from a random
   offset/rotation (no skeleton box is drawn), staggered by index (`--i`),
   while its pointer drags over it.
2. **Reveal pointers** — a fixed pool of **12 named cursors** (pip, zig,
   nova, hex, echo, pixel, bits, momo, aria, cursor-8, rex, luna), reused
   all along the page: each drag takes the soonest-free pointer, which
   then travels to the next box when it frees up. Like dragging a
   selection on a Windows desktop, each pointer travels to a corner of
   the box, **presses and holds**, drags diagonally to the opposite
   corner while a dashed selection rectangle expands tracking the
   cursor, and the box’s content pops in **on release** (`.b.done`).
   Big boxes get 2–3 drags (the first triggers the reveal; extras are
   decorative), queued through the same pool. All build timings run at
   70% speed (durations ×1.43).
3. `.built` — section marked complete once every box has been revealed.

`IntersectionObserver` (root shrunk to the 55–60% viewport band)
triggers sections on scroll; the two buttons replay /
auto-tour the whole sequence. `prefers-reduced-motion` shows the finished
page instantly with no animation.

## Customise

Everything is in the single `index.html`:

- Hero name/role/intro/stats, timeline rows, the three project cards
  (image + link), stack pills, and the contact button are plain HTML —
  search for `HERO`, `HOW I GOT HERE`, `SHIPPED`, `WHAT I BUILD WITH`,
  `CONTACT`.
- The Combat FSM and GOW Character Controller cards link to their
  case-study pages inside this repo (`combat-fsm/index.html`,
  `gow-character-controller/index.html`, with thumbnails from each
  page's `stills/`). All links are relative, so the folder works
  served from a domain root or a GitHub Pages project-path subfolder
  alike. The Fight System Remade card has no page yet and stays a
  plain (non-link) card marked “coming soon”.
- Particle words: the `WORDS` list in the script near the bottom.
- Colours/fonts are CSS variables at the top of the `<style>` block.

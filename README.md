# A Website That Builds Itself

A remake of the effect in the Short “I Built a Website That Builds Itself”
(https://www.youtube.com/shorts/o8c0Uh1O-1A) — personalised for Ignacio
Giordano Margni, game developer (Godot 4 · gameplay systems · 3D animation ·
multiplayer). It lives next to, and does **not** replace, `../portfolio/`.

## Open it

Open `index.html` in any browser (double-click works — no server, no build
step, no dependencies besides optional Google Fonts).

- **Watch it build itself** (top-right) — auto-tour that scrolls through the
  page building each section, like the video.
- **↻ Replay build** — tears everything down to wireframe skeletons and
  rebuilds.
- Scrolling normally also builds each section as it enters view.
- The finale’s particle words (`IGNACIO ♥ GAME ON`) and the floating
  coloured bits are canvas effects; move the mouse over the words to scatter them.

## How the build effect works

Every animated block is `<div class="b"><div class="in">…</div></div>`:

1. `.assembling` — the block flies in from a random offset/rotation as a blue
   wireframe “skeleton” (its `::before`), staggered by index (`--i`).
2. **Reveal pointers** — named cursors (pip, zig, nova…) sweep every box
   from one corner to the opposite corner (big boxes get 2–3 pointers).
   The box’s content pops in the moment its pointer lands in the far
   corner (`.b.done`), with a slight overshoot easing.
3. `.built` — section marked complete once every box has been revealed.

`IntersectionObserver` triggers sections on scroll; the two buttons replay /
auto-tour the whole sequence. `prefers-reduced-motion` shows the finished
page instantly with no animation.

## Customise

Everything is in the single `index.html`:

- Hero name/role/intro/stats, timeline rows, the three project cards
  (image + link), stack pills, and the contact button are plain HTML —
  search for `HERO`, `HOW I GOT HERE`, `SHIPPED`, `WHAT I BUILD WITH`,
  `CONTACT`.
- Project cards link to the existing portfolio:
  `../portfolio/combat-fsm/index.html` and `../portfolio/index.html`;
  the Combat FSM thumbnail uses `../portfolio/combat-fsm/stills/01-light-combo.png`.
- Particle words: the `WORDS` list in the script near the bottom.
- Colours/fonts are CSS variables at the top of the `<style>` block.

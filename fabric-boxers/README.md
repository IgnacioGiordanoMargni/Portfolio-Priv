# Fabric Boxers — game page

The **Fabric Boxers** game page, built in the **self-building style**
(same system as the parent portfolio in `../` and the sibling
`../combat-fsm/` / `../gow-character-controller/` pages): 12 pooled
named pointers click-hold drag every box corner-to-corner and reveal
it on release, dashed drag-selection rectangles, no skeleton boxes,
durations slowed ×1.43, build starts after `window.load` + 1s, and
scroll-triggered sections start when their top crosses the 55–60%
viewport band.

This is a **game** page (coming soon to Steam), not a demo or a
component page — the copy says so throughout.

## Structure

```text
fabric-boxers/
  index.html        # this page (single file)
  stills/
    trailer.PNG          # showcase close-up (keep this exact case:
                         #  GitHub Pages is case-sensitive)
    attack.png           # ring fight with health bars (Hit data card)
    fighter.jpg          # fighter mid-jab, captured in the Godot
                         #  project (The fighter card)
    ball_throw.png       # gallery: ball throw
    dance_gesture.png    # gallery: dance gesture
    shoot.png            # gallery: projectile shot
    gym-01-fight.jpg     # pool: jab vs dodge (portfolio card thumb)
    gym-02-heavy.jpg     # pool: heavy cross vs guard
    gym-03-uppercuts.jpg # pool: uppercut vs side dodge
    gym-04-wide.jpg      # pool: wide gym view
  README.md         # this file
```

Everything the page needs lives in this folder. No build step and no
server required — open `index.html` directly, or serve the repo root
and visit `fabric-boxers/`. All paths are relative, so it works on
GitHub Pages at a domain root or a project subpath.

**Trailer slot (ready for a real trailer):** the showcase section
currently shows `stills/trailer.PNG` in a player-style frame with a
“Trailer coming soon” pill. When a trailer exists, drop the MP4 in
this folder and swap the `.shot-frame` div for a `<video controls
playsinline preload="metadata" poster="stills/trailer.PNG">` element
(the CSS for `.video-shell`/`.video-bar` is already in the page, used
by the sibling pages).

## Page sections (`index.html`, single file)

1. **Hero** — FABRIC / BOXERS title, “Coming soon to Steam” throughout,
   stats (2 stacks · 33 scripts · 1 fighter model)
2. **01 · Step into the ring** — showcase frame with the in-game capture
3. **02 · Stack by stack** — system cards: HMVC model, input package,
   hit data, the fighter, authority-gated states, RPC sync, player
   identity; plus a capture gallery (ring fight, ball throw, dance
   gesture, projectile)
4. **03 · Under the hood** — component timeline + state pills
5. **04 · Built with** — spec rows (engine, stacks, animation, model,
   Steam platform)
6. **Contact finale** — particle words `FABRIC / BOXERS / STEAM`
   (JS `WORDS` list), back-to-portfolio + GitHub buttons

To edit the page, search the section banners (`HERO`, `SHOWCASE FRAME`,
`SYSTEMS, STACK BY STACK`, `UNDER THE HOOD`, `WHAT I BUILD WITH`,
`CONTACT`) in `index.html`.

## Source project

The Godot 4.7 project this page describes lives at
`../../fight-component-demo/` (workspace root). Its
`CODE_REFERENCE.md` is the engineering source of truth (33 GDScript
files; a typed state machine and an HMVC PlayerModel behind the
NewPlayer facade, plus MoveData, HitData and the Player.glb fighter;
multiplayer features are authority-gated state updates and
`@rpc("authority", "call_local")` visual sync). The split-body FSM /
split-body animator code present in the reference is **not** part of
what shipped here and the page does not claim it. Note the source folder currently
contains **no gameplay video** — hence the trailer slot above instead
of an embedded player. The `gym-*.jpg` stills were rendered with a
one-off Godot capture run in `../../fight-system-remade--mcp`
(its `ModernGim` scene + `IKPlayerReworkedV5.glb` fighters posed mid-
jab/cross/uppercut/dodge, NPC spectators ringside); the temporary
capture script was deleted after the run. Keep page copy in sync
with `CODE_REFERENCE.md`.

## Links

- Portfolio home: `../index.html` (its Fabric Boxers card links here;
  it replaced the former Fight System Remade card)
- Sibling case studies: `../combat-fsm/`, `../gow-character-controller/`

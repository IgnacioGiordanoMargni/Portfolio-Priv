# Combat FSM — case-study page

The Combat FSM project page, remade in the **self-building style**
(same system as the parent portfolio in `../`): 12 pooled named
pointers click-hold drag every box corner-to-corner and reveal it on
release, dashed drag-selection rectangles, no skeleton boxes,
durations slowed ×1.43, build starts after `window.load` + 1s, and
scroll-triggered sections start when their top crosses the 55–60%
viewport band.

## Structure

```text
combat-fsm/
  index.html                      # CURRENT page (self-building remake)
  index-v1-legacy.html            # previous design, preserved untouched
  combat-fsm-showcase-1080p60.mp4 # 1:00 showcase capture (1080p60)
  stills/                         # captures taken from that video
    00-title.png                  #   video poster / title card
    01-light-combo.png            #   \
    02-heavy-combo.png            #    |
    03-block.png                  #    |
    04-hit-reaction.png           #     > mechanics gallery (01–08)
    05-stun.png                   #    |
    06-death.png                  #    |
    07-reset.png                  #    |
    08-movement.png               #   /
    09-breakdown.png              # under-the-hood title card
  README.md                       # this file
```

Everything the page needs lives in this folder. No build step and no
server required — open `index.html` directly (relative paths) or serve
the workspace root and visit `portfolio/combat-fsm/`.

## Page sections (`index.html`, single file)

1. **Hero** — Combat FSM title, stats (11 states · 5 attacks · 31/40 damage)
2. **01 · The showcase** — embedded `combat-fsm-showcase-1080p60.mp4`
3. **02 · State by state** — mechanics gallery from `stills/01–08`
4. **03 · Under the hood** — component timeline, state-flow pills,
   `stills/09-breakdown.png`
5. **04 · Built with** — spec rows (engine, language, capture, assets)
6. **Contact finale** — particle words `COMBAT / BLOCK / COMBO`
   (JS `WORDS` list), back-to-portfolio + GitHub buttons

To edit the page, search the section banners (`HERO`, `SHOWCASE VIDEO`,
`MECHANICS`, `UNDER THE HOOD`, `WHAT I BUILD WITH`, `CONTACT`) in
`index.html`. Shared behaviour (pointer pool, drag timeline, triggers)
lives in the `<script>` at the bottom; timing constants are annotated
where they were scaled ×1.43.

## Source project

The Godot 4.7.2 project this page describes lives at
`../../CombatFSMPortfolio/` (workspace root). Its `README.md` is the
engineering source of truth (11 typed states, 5 `AttackData`
resources, combo buffering, HUD) — keep page copy in sync with it.

## Links

- Portfolio home: `../index.html`
- Portfolio home (parent folder): `../index.html`
  (its Combat FSM card links here)
- Source repo: https://github.com/IgnacioGiordanoMargni/Combat-FSM-Component-Godot-4.7.2

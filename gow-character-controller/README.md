# GOW Character Controller — case-study page

The GOW Character Controller project page, built in the **self-building
style** (same system as the parent portfolio in `../` and the sibling
`../combat-fsm/` page): 12 pooled named pointers click-hold drag every
box corner-to-corner and reveal it on release, dashed drag-selection
rectangles, no skeleton boxes, durations slowed ×1.43, build starts
after `window.load` + 1s, and scroll-triggered sections start when
their top crosses the 55–60% viewport band.

## Structure

```text
gow-character-controller/
  index.html                            # this page (single file)
  gow-character-controller-showcase-1080p60.mp4   # 1:00 showcase (1080p60)
  stills/                               # captures extracted from that video
    00-title.png                        #   video poster
    01-movement.png                     #   \
    02-block.png                        #    |
    03-light-combo.png                  #    |
    04-heavy-attack.png                 #     > mechanics gallery (01–08)
    05-heavy-combo.png                  #    |
    06-forward-light.png                #    |
    07-block-attack-block.png           #    |
    08-camera-orbit.png                 #   /
  README.md                             # this file
```

Everything the page needs lives in this folder. No build step and no
server required — open `index.html` directly, or serve the repo root
and visit `gow-character-controller/`. All paths are relative, so it
works on GitHub Pages at a domain root or a project subpath.

Captures note: the showcase video burns a caption bar into the bottom
of each segment (“Block – split-body guard”, “Heavy Combo: …”), so the
stills carry those labels — handy when they are reused elsewhere.

## Page sections (`index.html`, single file)

1. **Hero** — GOW / CONTROLLER title, stats (9 states · 6 attacks · 2400 frames)
2. **01 · The showcase** — embedded `gow-character-controller-showcase-1080p60.mp4`
3. **02 · State by state** — mechanics gallery from `stills/01–08`
4. **03 · Under the hood** — StateMachine, InputGatherer,
   SplitBodyAnimator, AttackState root motion, CameraMount pivot
5. **04 · Built with** — spec rows (engine, states, animation, capture)
6. **Contact finale** — particle words `GOW / RUN / BLOCK`
   (JS `WORDS` list), back-to-portfolio + GitHub buttons

To edit the page, search the section banners (`HERO`, `SHOWCASE VIDEO`,
`MECHANICS`, `UNDER THE HOOD`, `WHAT I BUILD WITH`, `CONTACT`) in
`index.html`. Shared behaviour (pointer pool, drag timeline, triggers)
lives in the `<script>` at the bottom; timing constants are annotated
where they were scaled ×1.43.

## Source project

The Godot 4.7.2 project this page describes lives at
`../../RootMotionPivotCamera/` (workspace root; its `project.godot`
names the game “GOW-Character-Controller”). The engineering analysis
at `../../RootMotionPivotCamera-project-analysis-2026-12-04.md` is the
source of truth for behaviour claims (9 active states, camera-relative
forward / character-relative strafe, split-body block, Hips-sampled
root-motion attacks, one-slot end-of-clip buffering, 2,400-frame
stress test) — keep page copy in sync with it. Note the prototype
intentionally has no hit/damage resolution; the page says so.

## Links

- Portfolio home: `../index.html` (its GOW Character Controller card
  links here — it replaced the former RootMotionPivotCamera card)
- Source repo: https://github.com/IgnacioGiordanoMargni/Godot-Character-Controller-3D
- Sibling case study: `../combat-fsm/`

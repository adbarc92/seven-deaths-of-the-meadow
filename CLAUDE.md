# CLAUDE.md

## Doc authority

The design is fixed. These files have authority over their subject; read
before changing anything they cover.

| File | Authority over |
|---|---|
| [DESIGN.md](DESIGN.md) | the loop, the state model, what may not be cut |
| [CONTENT.md](CONTENT.md) | every string in the game, and the voice rules |
| [ART.md](ART.md) | palette, drawing conventions, the colourblind constraint |
| [JS13K.md](JS13K.md) | competition rules, build pipeline, submission checklist |
| [docs/STATUS.md](docs/STATUS.md) | where the work actually is right now |

Before proposing any *new* work, read **DESIGN.md section 9** — a list of
things that look like oversights and are not. Spending the remaining byte
budget needs an explicit call from the user.

## Commands

- `npm test` — headless checks. `npm run build` — game.zip; fails over 13,312 B.
- `npm run max` — slower roadroller search, what ships. `npm run shots` — Chrome + Firefox suite.
- Roadroller is non-deterministic (±15 B per run); diff the `minify` candidate per change.

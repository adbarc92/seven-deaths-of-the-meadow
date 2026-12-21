# Status — Seven Deaths of the Meadow

## State summary

*Rewritten in place each session. Last: 2026-12-21.*

**TL;DR.** The entry was submitted at the deadline (05:00 America/Denver,
Sep 13, 2026) from `main` as it stood then, most likely `7aa80d1`. Since
then `main` has merged the ten-item post-jam expansion
([PR #10](https://github.com/adbarc92/seven-deaths-of-the-meadow/pull/10))
and the licence: PR #11 added MIT, PR #12 replaced it with MITNC-1.0
(`LicenseRef-MITNC-1.0`). No branch work is in flight. **No human has played
the expansion yet.**

The submitted build is the judged one: JS13K.md s5 only promises free updates
until the deadline. Everything on `main` since is post-jam.

**Byte budget.** Spent by the user's explicit call (2026-09-11) on the PR #10
items; any new item needs its own call.

**Last verified 2026-09-14, on the PR #10 branch** — not yet re-run on the
merged `main`:

| Check | Result |
|---|---|
| `npm run max` | 6151 / 13312 bytes (`minify` candidate 6708) |
| `npm test` | 137 passed, 0 failed |
| `npm run shots` | clean — Chrome + Firefox, dev file and shipped zip |

### What PR #10 added

A press binds to the site it began at; hold is grip (the dandelion, and
keeping the foal at the pond kills); a rainbow on the endings; waking where
you failed; a setting sun as the clock; an unread-journal cue; ambience; a
side-on unicorn; a second carving line found in the dark; the full name and a
third ending. One commit per item, each with its byte cost in the message.

### Known gaps

1. **No human has played the expansion.** Watch whether the dandelion teaches
   the grip rule before the pond kills a foal-holder.
2. **Item 9's prose is a first draft** — the third ending (`ENDINGS[2]` in
   `index.html`, CONTENT.md s4) and the two ring lines (CONTENT.md s2). The
   fit checks read `ENDINGS`, so a longer draft is caught.
3. **Audio is unheard.** Tests prove what the game asks of the audio graph,
   not what a speaker plays.
4. **The dusk wait on the winning path remains.** Keeping the clock across a
   respawn would be a checkpoint (CONTENT.md s6).
5. **The submitted build is untagged** and its byte count unrecorded.
6. **`npm run shots` flake** — one unexplained crash on Sep 10; clean since.

### Next steps, in order

1. Re-run `npm test`, `npm run shots` and `npm run max` on `main`; record the
   bytes here.
2. **Play `main` blind** (the Sep 5 protocol, in the archive): does the
   dandelion teach grip, does anyone read the sun as the clock, does anyone
   return to the ring in the dark? Fix the one thing they quit over — a
   clearer line or a shorter walk, never a softer rule.
3. Redraft item 9's prose (gap 2).
4. Listen to the ambience in Chrome and Firefox; the gains are in `ambience()`.
5. Tag the submitted build if the upload can be confirmed (gap 5).

### Considered and dropped (2026-09-14)

- **Death flowers** — a new meta field (DESIGN.md s5) that marks the site that
  killed you (CONTENT.md s6), and redundant once you wake on that spot.
- **The horn** — hold-is-grip already does its job, its ending would collide
  with item 9's, and its silhouette clashes with the player's horn (ART.md
  s1). The superseded spec is
  `docs/superpowers/specs/2026-09-08-meadow-debt-direction-design.md`.

**Bandwidth** is not part of this repo: it was split out to the private
[`adbarc92/bandwidth`](https://github.com/adbarc92/bandwidth) on Sep 10 and
archived on Sep 14.

## History

The Sep 3–14 session logs (pipeline, first playtest, playtest protocol, the
expansion) are frozen in [Status-2026-09-14.md](Status-2026-09-14.md).

# Rosetta link

**PROPOSED**, 2026-12-29. Written by Claude for the owner. No second model family has reviewed it.
Read at: this repo [`e1ba169`](https://github.com/JinnZ2/Voice-Integrity-Module/commit/e1ba169d3d6892967c7ae6ec6e0d84270f49a575), Rosetta-Shape-Core [`8306c18`](https://github.com/JinnZ2/Rosetta-Shape-Core/commit/8306c186277cc5a122bd1e5f2fe0946ccd21cd27).

[Rosetta-Shape-Core](https://github.com/JinnZ2/Rosetta-Shape-Core) already points to this repo. This page is the link back.

Rosetta-Shape-Core is the system of relations itself. [Geometric-to-Binary-Computational-Bridge](https://github.com/JinnZ2/Geometric-to-Binary-Computational-Bridge) explains how to run it with feedback and control. A shape there is what comes out of the relations. It is not a fixed box to sort things into, and the number of corners is not set in advance. (The owner's framing, 2026-12-29, recorded in Rosetta's [draft pull request 61](https://github.com/JinnZ2/Rosetta-Shape-Core/pull/61), not merged when this was written.)

## How the two connect

Both read a signal that changes over time. This repo sets how speech is carried: pace, pitch, emphasis and pause, each depending on what is being said and to whom. Rosetta has sensors that turn readings into a state. The shared physics is a signal with timing in it, where a pause carries information too. **Part of the connection is UNCLEAR**, see below.

This is a coupling, not an arrow: a change on either side should be readable on the other.

| what they share | here | in Rosetta | carried by code today? |
|---|---|---|---|
| timing, pitch and pause | `docs/prosodic-equations.md` | named as a signal in `bridges/voice-integrity-bridge.json` | labels only, one way: Rosetta reads the shape names in the bridge and no quantity. OBSERVED |
| a state read from a signal | none: this repo sets delivery and does not read a speaker | `bridges/voice-integrity-bridge.json` declares one; no code computes it | no. UNCLEAR |

## EXPLANATION GAP?

Rosetta's bridge puts six modes on the six corners of one shape and says "Voice modes ARE binary states". Six fixed positions and three yes-or-no bits are smaller than what is written here, where a pause is a function of three changing things.

PROPOSED reading: the idea is larger than either file shows. These are traces already in this repo, quoted as they stand and not filled in:

| where | commit | the words |
|---|---|---|
| `docs/prosodic-equations.md:27` | [`ea20932e`](https://github.com/JinnZ2/Voice-Integrity-Module/commit/ea20932e), 2026-03-24 | `Pause length is not fixed — it is a function of content completeness, cultural norm, and the active mode.` |
| `docs/prosodic-equations.md:30` | [`ea20932e`](https://github.com/JinnZ2/Voice-Integrity-Module/commit/ea20932e), 2026-03-24 | `Pause_Duration = f(content_completeness, cultural_norm, mode_selection)` |
| `protocol.json:8` | [`bfe4ab8d`](https://github.com/JinnZ2/Voice-Integrity-Module/commit/bfe4ab8d), 2025-08-22 | `"Tone mirrors function, not emotion",` |
| `protocol.json:135` | [`3e830ba4`](https://github.com/JinnZ2/Voice-Integrity-Module/commit/3e830ba4), 2026-08-14 | `"backend_adapter": "training/synthesis-targets.json defines conditioning targets, but no adapter to OpenVoice, Coqui, or any other backend exists."` |

## What does not line up today

- Rosetta labels the six corners with pleasure, arousal and dominance. This repo's rule is that tone follows function and not emotion, and it sets `emotion_simulation` to false. The two do not fit together as written. OBSERVED.
- Rosetta's bridge has 6 modes. This repo now has 22, in three families. OBSERVED.

Nothing above was corrected in either repo.

## Open (VOID)

- Which quantity should pass between the two. Timing looks like the candidate. PROPOSED, not settled.
- What Rosetta would give back to this repo.
- Whether the connection stated here holds. That is for a reviewer from another model family, and then the owner.

No `.fieldlink.json` was changed or added. Rosetta's own count of one-way links reads those files, so it will still list this repo until one is.

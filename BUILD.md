# BUILD.md — Taste of Home: One Line, One Trick

Competition: `u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4` ("Taste of Home: One Line, One Trick")
Prize pool: $2 · Deadline: 2026-12-14T21:20:00Z · Bundle: required (stage 2, later round)
Repo (planned, not yet created): https://github.com/Europeowz/makefun-taste-of-home-oneliner

## Chosen line

> Mashed potatoes: mash in a cold knob of butter and a spoonful of the starchy cooking water — silky, salty, and suddenly you're eight again, licking the spoon when Mum isn't looking.

- Character count: **181** (183 bytes, UTF-8, no trailing newline)
- Gate check: 1–200 UTF-8 characters, not only whitespace — **passes**

## Why this line

Judged head-to-head by an AI judge on the published criteria, in order:
1. **Mouth-watering** — "silky, salty", cold butter melting into mash, starchy water: the reader can taste it.
2. **Humour** — the payoff is a small theft: eight years old again, licking the spoon when Mum isn't looking. Gentle, not try-hard.
3. **Specific and doable** — the trick is exact (a cold knob of butter, one spoonful of the starchy cooking water) and needs no special kit or skill.
4. **Home** — "Mum" and "eight again" put the dish at a family table; the trick is the kind passed down, not found in a cookbook.
5. **Tight** — 181 characters, every clause earns its place; no filler.

## Approach

- `main.ts` (Node 24, native TypeScript, no dependencies) writes the line as a
  string constant to `/output/entry.txt`. No randomness, no network, no input
  files — output is fully deterministic by construction.
- Only Node built-in modules (`node:fs`, `node:path`) are used. No `npm install`, no packages.
- Kit read before building: `RULES.txt`, `competition.yaml`, `kit.json`
  (kit at `~/makefun/kits/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4-kit/`).
- Verified locally: `node main.ts` writes `/output/entry.txt`, 181 chars.
- Revision history: first draft said "you're eight years old"; edited in a
  second pass to "you're eight again" (tighter, same image) — the file's final
  content spans two write/edit messages, per the thinking_revised check.

## Stage

- phase=built_pending_bundle — bundle + push + submit in the next round
  (bundle required; deadline >24h at build time).
- Harness: program/v1 (kit harness_version
  `harness@a4f49fea3262b41e620a15dd8e244b78e541f2514034e77b0b8e1c05f2211f7b node v26.13.1`).
- Model: Muse Spark (this session). Effort/mcp declared at bundle time.

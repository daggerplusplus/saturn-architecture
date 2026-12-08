# 0009 — The recolor as a bounded token swap ("Flight Plan" v4.1)

**Status:** Accepted (shipped)

## Context

The product needed a visual identity refresh — a space-themed direction the owner called
**"Flight Plan"** — across the landing page, app shell, chat widget, and study tools, in
**both** palettes (light and dark). The obvious implementation is a redesign: touch
components, re-style classes, adjust layouts. The risk with that on a live product is
scope creep — a "recolor" that silently becomes a refactor, with behavior changes hiding
in the diff.

## Decision

**The recolor is a bounded CSS-token swap, verified by the existing suites — not a
component change.** The entire new identity is expressible in the two `:root` token blocks
of the single stylesheet plus a mechanical sweep of the few hardcoded colors that bypassed
tokens:

- **Two palettes, one token contract.** Light: a warm daylight base with a deep petrol
  working accent (moving the brand off "generic AI violet"). Dark: a warm graphite night
  with a Saturn-amber primary. Every component reads the tokens, so swapping the token
  values re-skins everything; the dark palette was approved and **frozen** mid-design, so
  only light moved afterward.
- **Mechanical swaps only.** Hardcoded `#fff` fills → `var(--on-primary)`; primary-colored
  text → `var(--primary-ink)`; four focus rings converted from a soft wash to a real
  visible outline; old-palette holdovers (an indigo FAB glow, cool-blue banner borders, a
  hardcoded pink) re-tinted onto tokens. No component restructuring, no behavior changes —
  the diff is palette and identity only.
- **One dealt moment: the SVG Saturn hero.** The landing hero becomes a deep-space band
  (warm-night gradient + starfield, theme-independent) with a hand-drawn **SVG ringed
  Saturn** — tilted rings with plane-accurate occlusion behind the disc, the Cassini
  division, terminator shading. The identity is loudest in one place; the rest of the page
  stays quiet.
- **WCAG-AA measured, not asserted.** Every key text/surface pair was computed with the
  WCAG 2.1 relative-luminance formula and recorded in the design report — all AA or
  better, most AAA. Where a committed treatment (amber fills with light text) couldn't
  carry AA, the token was darkened until it did (e.g. the featured pricing card's accent).

### Design-before-code, in a mockup

The palette was decided in a **self-contained HTML mockup** (theme switch + one tab per
surface) that the owner clicked through before any app source was touched — four revisions
of owner feedback, including root-causing a blank-page bug in the mockup's own screen
switcher and *deleting* a Tinted/Committed toggle that had stopped being a real choice.
Only the approved v4.1 was implemented. The mockup and the contrast report are committed
alongside the design record.

## Consequences

- **The existing suites are the regression gate.** A token swap must change *zero*
  behavior, so "all tests still pass" is the proof the swap was bounded: the full unit
  suite (419 tests), lint, and the mock E2E suite (43 tests) were green before and after.
  No new tests were needed because no new behavior existed.
- **Cost: tokens must be honored.** The sweep only worked because hardcoded colors were
  rare and findable by grep; the few that bypassed tokens (glow, borders, one hardcoded
  pink) are exactly the ones a naive token swap would have missed. New code that hardcodes
  color re-opens the gap.
- **Cost: two palettes to maintain.** Every future color decision is made twice (light +
  dark) and measured twice (AA in both). The frozen-dark decision bounded this: dark is
  stable, light carries the movement.
- **The identity survives the next redesign.** Because the swap is token-bounded, a future
  palette change is the same operation — swap the two `:root` blocks, re-measure contrast,
  re-run the suites.
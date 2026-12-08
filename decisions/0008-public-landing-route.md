# 0008 — Public pre-auth landing page as the root route

**Status:** Accepted (shipped)

## Context

The SPA's root used to be the login screen: an unauthenticated visitor's first byte of
product was a credential form. The platform had outgrown that front door — but adding a
real marketing site raised two questions the code had to answer:

1. **Where does it live?** A separate static site means a second deploy, a second origin,
   and drift between what the page promises and what the app does.
2. **What may it touch pre-auth?** Anything the landing page calls is an unauthenticated
   attack/abuse surface, and anything it renders becomes a claim the product has to keep
   true.

## Decision

**The landing page is a route in the existing SPA, and it is the pre-auth root.** The
router's unauthenticated branch renders `Landing` for the root *and* for any deep link;
Login and Register are reachable from its CTAs (or their own paths). The authenticated
shell below it stays fully gated — nothing about the landing page changes the auth model.

Three constraints make it cheap and safe:

- **Zero backend dependencies.** The page makes **no API call anywhere** — it renders
  pre-auth with the backend entirely out of the picture. The catalogue it shows is a
  committed list, not a live fetch; there is no pre-auth endpoint to rate-limit, scrape,
  or abuse.
- **The chat demo is offline.** The hero's "ask the AI professor" demo **replays canned
  Q&A locally** (a typing beat, then a pre-written grounded answer). It shows the real
  interaction shape without spending a single LLM token pre-auth, and the typed-input path
  answers with an honest redirect: the full professor lives inside the courses, after
  login. A live pre-auth demo would be a free, unauthenticated LLM endpoint — a direct
  amplification of the exact cost/DoS chain `../architecture/auth-and-security.md` closed.
- **Honest pricing.** The pricing section states the real model — start free (a small
  number of courses), one-time fee per extra enrollment, no subscription — and says
  outright that the premium model is still being finalized, with rates published before
  launch. No fake countdowns, no "contact sales" fog.

## Why not a separate static site

- One deploy pipeline (the SPA image), one origin, no cross-site drift.
- The CTAs are router navigations, not links — the handoff to login/register is a state
  change in the app that's already booting, not a full page load on another origin.
- The landing page inherits the app's theming and design tokens for free (it re-renders
  correctly in both palettes with no separate stylesheet).

The cost: the landing page ships inside the app bundle and is rendered by the same SPA —
a visitor gets the React boot before the page. Accepted: the page is static, and the boot
cost is one small bundle the app needs anyway.

## Consequences

- **The pre-auth surface stays at zero endpoints.** The e2e suite asserts the property:
  logged-out visitors get the landing page, the demo replays locally, and **no app-shell
  chrome or live catalog renders pre-auth**.
- **Marketing copy is owner debt, marked as such.** The catalogue one-liners and demo
  wording are placeholder copy the owner approved for the demo, flagged in the source for
  replacement with real catalogue copy — the page is honest about what it is rather than
  shipping invented testimonials or metrics.
- **Deep links degrade to the landing page**, not an error — the unauthenticated branch is
  the default, so any pre-auth path lands somewhere sane.
- **The auth screens are one click deeper** for returning users (root → login instead of
  root = login). Accepted trade for a real front door; the login path is one CTA away and
  still its own route.
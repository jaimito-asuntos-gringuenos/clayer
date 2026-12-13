# 0002: The clayer app is AGPL-3.0-or-later; the components stay MIT

- **Status:** Accepted. Amends [0001](0001-license-mit.md) for the app.
- **Decided:** 2026-12-13, by the maintainer, by poll

## Context

[0001](0001-license-mit.md) chose MIT for the whole project, at a point when clayer had
been described mainly as components to embed in a studio's own website. Later the same
day, the maintainer said clayer will also be "a full blown functional app in addition to
the components". Under MIT, anyone, a company included, could run that app as a closed,
paid hosted service without sharing their changes.

## Decision

- **The app**, meaning everything under [`app/`](../../app/), including its server and
  anything that stores a studio's data, is licensed **AGPL-3.0-or-later**
  ([`app/LICENSE`](../../app/LICENSE)).
- **Everything else**, including the components and the design tokens, stays **MIT**
  (the root [`LICENSE`](../../LICENSE)).
- **Code depends in one direction only.** App code may use components; component code
  never imports app code. The reasoning: MIT code can be included in an AGPL work, but
  a component that pulled in app code would carry AGPL terms into every studio website
  that embeds it, which is the problem 0001 set out to avoid.

## Alternatives considered

- **MIT for everything** (0001 as it stood). This is simpler, but accepts that a closed,
  hosted copy of the app could be resold.
- **AGPL for everything.** This protects the components too, but it leaves unclear what
  a studio embedding a component in its own site would have to share.

## Consequences

- AGPL's network clause (section 13) applies to anyone who **modifies** the app and lets
  people use it over a network: they must offer those users the modified source. A
  company selling a changed, hosted clayer has to publish its changes.
- A studio embedding a data-backed component on its own site talks to the app's server,
  which is AGPL code. Running that server unmodified is not modifying it.
- A contribution takes the license of the directory it lands in. A pull request that
  moves code across the `app/` boundary changes that code's license, and has to say so.
- **"-or-later"** follows the FSF's recommended notice. The poll asked for "AGPL" without
  a version clause, so this part was not explicitly chosen. Switching to
  AGPL-3.0-only is cheap while `app/` holds no code.
- This record is not legal advice, and no lawyer reviewed it as part of this decision.

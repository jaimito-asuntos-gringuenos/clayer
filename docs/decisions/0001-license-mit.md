# 0001: clayer is licensed under MIT

- **Status:** Accepted. Amended for the app by [0002](0002-app-agpl-components-mit.md).
- **Decided:** 2026-12-13, by the maintainer, by poll during repository setup

## Context

clayer is meant to be used and customized by any pottery studio. A large part of that
use is expected to be a studio embedding clayer's components in a website it already
has, alongside the studio's own code. The stack is not chosen yet
([#1 — Choose a stack and a theming model before building any tool](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/1)),
but every candidate so far includes that embedding case.

## Decision

The MIT license, with the copyright held by "the clayer contributors".

## Alternatives considered

- **AGPL-3.0.** Anyone who runs a modified version as a network service must publish
  their changes, which stops a company from reselling clayer as a closed product. It was
  not chosen because it is unclear what it would require of a studio whose own website
  code sits around clayer's components, and a studio should never have to ask a lawyer
  before using a firing fee calculator.
- **MPL-2.0.** Changes to clayer's own files must be shared, while a studio's code around
  them can stay private. It is a reasonable middle ground, but it is less familiar than
  MIT and is more to explain to a studio.
- **Apache-2.0.** MIT's terms plus an explicit patent grant, with a NOTICE file to
  maintain. The patent grant protects against a risk this project does not obviously
  have.

## Consequences

- Anyone, a company included, may take clayer, change it, and sell it without sharing
  the changes. That is accepted as the cost of making adoption as easy as possible.
- Contributors keep the copyright on what they contribute and license it under MIT.
  There is no contributor license agreement, and no sign-off (DCO) requirement has been
  decided.

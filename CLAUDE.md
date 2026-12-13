# Working in this repository as Claude

[CONTRIBUTING.md](CONTRIBUTING.md) applies in full. This file covers only what is
specific to an agent working here.

## There is no stack yet. Don't add one.

Until [#1 — Choose a stack and a theming model before building any tool](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/1)
is decided and written up in [docs/decisions/](docs/decisions/), do not add package
manifests, frameworks, build tooling, or CI that assumes a language. A spike to inform
that decision is fine: keep it on its own branch, and say in the pull request that it
is a spike.

clayer is **both a full app and a set of components** a studio can embed in its own
website. Every design choice has to work for both.

## The license boundary is `app/`

Everything under `app/` is AGPL-3.0-or-later; everything else is MIT
([docs/decisions/0002](docs/decisions/0002-app-agpl-components-mit.md)). App code may
import components. **Component code never imports from `app/`**, because that would carry
AGPL terms into every studio website that embeds the component. A change that moves
code across the boundary changes that code's license, and the pull request has to say
so.

## Never merge into `main`, and never push to it

Landing work on `main` is the maintainer's decision. Open a draft pull request, say what
you did and what you were unsure about, and stop. That holds even when CI is green and
the change is plainly correct. The seed commit that created `main` was pushed with the
maintainer's explicit permission, and that permission does not carry over.

Don't push tags or publish releases either.

## Say what a claim rests on

A number, a threshold, or a statement about how studios work carries its evidence: a
measurement (with the date and what it was measured against), a source, a maintainer's
decision, or nothing yet. "Nobody has checked this" is a legitimate answer, and the one
most worth writing down.

This bites hardest where a wrong answer costs a member money or puts them at risk:
firing fees, kiln status, and glaze food safety. On those, an honest "not recorded"
beats a confident guess. That rule is principle 4 in the [README](README.md).

## Studio-visible choices go to the maintainer with a picture

When a question for the maintainer is about something a studio or a member will see,
ask it with the poll tool and send a rendered mock or a screenshot to the side panel
first, naming it in the question. A question with nothing to draw says
`No visual: <why>`.

## Name an issue or pull request, don't just number it

Every reference carries the number **and** the title: **#2 — Firing fee calculator:
estimate a piece's kiln fee from its size and the studio's own rates**, not "#2". The
exception is the `Closes #N` line in a pull request body, which GitHub parses.

## Every pull request carries a `## Screenshot` section

A UI change gets a picture of what changed. Anything else gets the evidence it actually
has, or one line saying there is nothing to show and why. Never commit screenshots.

## Tokens, never literal styles

Components and app screens read their colours, type, radius and spacing from
`--clayer-*` design tokens. A literal colour or font in either is a bug, because it is the one thing a
studio restyling clayer cannot override.

## Example data is made up

Use invented studios, members and prices everywhere: tests, fixtures, mocks and docs.
Never a real studio's name, real price list or real member names.

## Claim an issue before working on it

Before starting on an issue, read its comments and check the open pull requests for
existing work. If there is none, leave a comment on the issue naming the branch you are
working on. If you stop, say so in another comment, so the claim doesn't block the next
session.

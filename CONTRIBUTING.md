# Contributing to clayer

Thank you for being here. clayer is at the very start: there is no code yet, so the most
useful help right now is knowledge of how real studios work.

## Ways to help now

- **Tell us what your studio needs.** [Propose a tool](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/new?template=tool_proposal.yml),
  or add to one of the existing tool issues (they are labelled
  [`tool`](https://github.com/jaimito-asuntos-gringuenos/clayer/labels/tool)). How your
  studio handles something today, on paper or in a spreadsheet, is exactly what we need.
- **Weigh in on the stack.** [#1 — Choose a stack and a theming model before building any tool](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/1)
  is open, and it decides everything after it.
- **Improve the docs.** If something here is unclear, it is a bug.

## Reporting a problem

Open an issue using the [bug report](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/new?template=bug_report.yml)
template. If the problem is a security issue, don't open an issue: [SECURITY.md](SECURITY.md)
says how to report it privately.

## Pull requests

1. Work on a branch, not on `main`.
2. Open the pull request as a draft until it is ready for review.
3. Link the issue it closes with a line that reads exactly `Closes #N`.
4. Fill in the template's **Screenshot** section. A change someone can see gets a picture
   of it. A change with nothing to show gets one line saying so and why.
5. The maintainer merges. Please don't merge your own pull request, even if you can.

There are no build or test commands yet, because there is no stack yet. They will be
written here when [#1](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/1)
is decided.

## Example data uses made-up studios

Screenshots, tests, fixtures and docs use invented studios, members and prices. Never
use a real studio's name, real price list or real member names, including your own
studio's, unless that studio has agreed to it in writing.

## Theming

Whatever the stack turns out to be, neither a component nor the app ever hard-codes a
colour, font, radius or spacing value. It reads a named design token (`--clayer-*`), so that any studio can
restyle it. This is the project's founding requirement, and review will hold every
component to it.

## Code of conduct

Everyone taking part agrees to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Two licenses, split by directory

- Everything under [`app/`](app/), the full clayer app, is
  [AGPL-3.0-or-later](app/LICENSE).
- Everything else, including the components and design tokens, is [MIT](LICENSE).

By contributing, you agree that your contribution is licensed under the license of the
directory it lands in. App code may use components, but component code never imports
anything from `app/`: doing so would carry the app's AGPL terms into every studio website
that embeds the component. [docs/decisions/0002](docs/decisions/0002-app-agpl-components-mit.md)
has the reasoning.

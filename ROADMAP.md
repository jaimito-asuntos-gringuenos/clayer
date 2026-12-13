# Roadmap

Where clayer stands, and what comes next. Each phase links to the issue that tracks it;
the issue is where the work is discussed, and this file only says what order things go in.

## Phase 0: Set up the repository (done when the setup pull request merges)

Licenses (MIT for the components, AGPL-3.0-or-later for the app in `app/`), README,
contributing guide, code of conduct, security policy, issue and pull request templates,
and a decision log. No code and no build tooling, on purpose: the stack is not chosen
yet.

## Phase 1: Choose a stack and a theming model

[#1 — Choose a stack and a theming model before building any tool](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/1).
Blocks every tool below.

Already settled: clayer is both a full app and a set of components a studio can embed
in its own website. The decision still has to answer the stack for each half, who hosts
the app, how a studio restyles everything, and what a studio with no developer has to
do. The candidates considered so far, and how each serves the components and the app,
are in the issue.

When it is decided, it gets written up in [docs/decisions/](docs/decisions/), and the
tooling that goes with it (package manifests, linters, tests, CI) lands with it.

## Phase 2: The first tool, and the app's foundations

Neither the first tool nor the order has been chosen. Two things follow from what the
tools do, without being decisions:

- The firing fee calculator is the only tool that stores nothing beyond a studio's own
  settings, so it is the only one that could ship before a server exists.
- The other three tools store data, and the server that stores it belongs to the app
  ([#7 — The clayer app: one place for a studio's tools, with sign-in, roles and the studio's own settings](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/7)).
  So the app's server, sign-in and roles have to exist before any of those tools can
  work, whether they appear inside the app or embedded on a studio's own site.

## Candidate tools and the app

| Tool | Issue | What a wrong answer costs |
|---|---|---|
| Firing fee calculator | [#2](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/2) | A member's money, in either direction |
| Kiln queue and firing log | [#3](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/3) | Someone opening a kiln that is still hot |
| Glaze library | [#4](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/4) | Someone eating from a glaze that leaches |
| Shelves and member hours | [#5](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/5) | Members' names and whereabouts seen by the wrong people |
| The clayer app | [#7](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/7) | Members' accounts and data, and possibly payments, exposed |

The last column is why each issue has a "What a wrong answer costs" section. A tool
that could cost a member money, or put them at risk, has to be honest about what it
does not know.

Have a tool your studio needs that is not here? [Propose it](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/new?template=tool_proposal.yml).

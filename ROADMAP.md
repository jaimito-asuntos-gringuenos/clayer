# Roadmap

Where clayer stands, and what comes next. Each phase links to the issue that tracks it;
the issue is where the work is discussed, and this file only says what order things go in.

## Phase 0: Set up the repository (done when the setup pull request merges)

License, README, contributing guide, code of conduct, security policy, issue and pull
request templates, and a decision log. No code and no build tooling, on purpose: the
stack is not chosen yet.

## Phase 1: Choose a stack and a theming model

[#1 — Choose a stack and a theming model before building any tool](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/1).
Blocks every tool below.

The decision has to answer four things: where a tool runs (inside the website a studio
already has, or as its own app), where a studio's data lives, how a studio restyles a
tool, and what a studio with no developer has to do to install one. The candidates
considered so far, with the case for and against each, are in the issue.

When it is decided, it gets written up in [docs/decisions/](docs/decisions/), and the
tooling that goes with it (package manifests, linters, tests, CI) lands with it.

## Phase 2: The first tool

Not yet chosen. Of the four candidates, only the firing fee calculator stores nothing
beyond a studio's own settings, so it is the only one that could ship before a backend
exists. That follows from what the tools do; it is not a decision about order.

## Candidate tools

| Tool | Issue | What a wrong answer costs |
|---|---|---|
| Firing fee calculator | [#2](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/2) | A member's money, in either direction |
| Kiln queue and firing log | [#3](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/3) | Someone opening a kiln that is still hot |
| Glaze library | [#4](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/4) | Someone eating from a glaze that leaches |
| Shelves and member hours | [#5](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/5) | Members' names and whereabouts seen by the wrong people |

The last column is why each issue has a "What a wrong answer costs" section. A tool
that could cost a member money, or put them at risk, has to be honest about what it
does not know.

Have a tool your studio needs that is not here? [Propose it](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/new?template=tool_proposal.yml).

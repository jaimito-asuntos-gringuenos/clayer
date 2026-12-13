# clayer

*Pronounced like "Claire".*

Open-source digital tools for community ceramics studios, built as reusable pieces
that any studio can restyle to look like its own.

A community studio keeps track of a lot of small things: what a firing costs, what is
in the kiln, which glaze is which, and who has which shelf. clayer is meant to be a set
of small tools for those jobs, each of which a studio can pick up on its own and dress in
its own colours, type and shapes.

**Status:** nothing is built yet. This repository holds the plan, the license, and how to
take part. The stack has not been chosen; that is
[#1 — Choose a stack and a theming model before building any tool](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/1),
and it blocks everything else.

## Planned tools

| Tool | What it does | Issue |
|---|---|---|
| Firing fee calculator | Estimates a piece's kiln fee from its size and the studio's own rates | [#2](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/2) |
| Kiln queue and firing log | What is in which kiln, at which cone, and whose work it is | [#3](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/3) |
| Glaze library | Recipes, test tiles, and the clay bodies each glaze was tested on | [#4](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/4) |
| Shelves and member hours | Who has which shelf, and who is in the studio | [#5](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/5) |

The order they get built in has not been decided. [ROADMAP.md](ROADMAP.md) has the phases.

## Principles (draft)

The first is the project's founding requirement. The other three are proposals, open to
argument, and will change once a real studio uses this.

1. **Any studio can make it look like its own.** Colours, type, corner radius and spacing
   come from named design tokens (`--clayer-*` CSS custom properties). No tool hard-codes
   a brand.
2. **A studio without a developer can use it.** Installing a tool should not need more
   than a studio's existing website already allows.
3. **A studio's data belongs to the studio.** It can be exported, and nothing is shared
   between studios unless a studio chooses to share it.
4. **Unknown is shown as unknown.** Where a wrong answer costs a member money or puts
   them at risk (a firing fee, a kiln's status, whether a glaze is food-safe), a tool
   shows what someone recorded and when, and shows "not recorded" rather than guessing.

## Where to start

| | |
|---|---|
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to propose a tool, report a problem, and open a pull request |
| [ROADMAP.md](ROADMAP.md) | The phases and where things stand |
| [docs/decisions/](docs/decisions/) | Decisions already made, and why |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | How we treat each other here |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability privately |

## License

[MIT](LICENSE). [docs/decisions/0001-license-mit.md](docs/decisions/0001-license-mit.md)
says why MIT and not a copyleft license.

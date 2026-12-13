# The clayer app

The complete app a studio can run. It assembles clayer's components in one place and
adds sign-in, roles, the studio's settings, and a server for the studio's data.

Nothing is here yet. The app is tracked in
[#7 — The clayer app: one place for a studio's tools, with sign-in, roles and the studio's own settings](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/7),
and it is blocked on
[#1 — Choose a stack and a theming model before building any tool](https://github.com/jaimito-asuntos-gringuenos/clayer/issues/1).

## License

**Everything in this directory is licensed under AGPL-3.0-or-later** ([LICENSE](LICENSE)).
That is unlike the rest of the repository, which is MIT. Code here may use clayer's
components, but component code must never import anything from here.
[docs/decisions/0002-app-agpl-components-mit.md](../docs/decisions/0002-app-agpl-components-mit.md)
says why.

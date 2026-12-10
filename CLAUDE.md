# CLAUDE.md

Guidance for working in this repo. See `README.md` for full docs; this file
captures the non-obvious bits.

## What this is

Next.js (pages router) front-end for the **nsi-orchestrator** backend. It is a
thin wrapper: nearly every screen is a component re-exported from
`@orchestrator-ui/orchestrator-ui-components`. Most `pages/*` files are
one-liners that render a `Wfo*` component. This repo only owns the integration
glue — menu, branding, translations, auth, config.

Forked from `example-orchestrator-ui`. Keep it generic: it targets NSI, but
deployment specifics (logos, cluster names, orgs) come from env vars and Helm
values, not hard-coded here.

## Where things live

- `configuration/configuration.ts` — env vars → `OrchestratorConfig` passed to
  the library.
- `pages/_app.tsx` — providers, page `<title>`, logo wiring. The side-nav uses
  the library defaults; extra items go through the `overrideMenuItems` prop.
- `pages/api/auth/[...nextauth].ts` — NextAuth + generic OIDC provider.
- `auth/shareRefresh.ts` — concurrent session requests share one token refresh
  (single-use refresh tokens); per process, so keep one replica.
- `auth/tokenLifetime.ts` — token expiry and refresh-date arithmetic: refresh
  shortly before expiry, wait after a failed refresh. The session reports the
  refresh date as its expiry, because the library keeps a session until then,
  and sets `error` for an expired token that has a refresh token.
- `auth/log.ts` — one-line auth events (`auth event=… key=value`). Never log
  tokens, cookies, profile data or error descriptions; `user` is a keyed hash.
- `components/AppLogo/AppLogo.tsx` — wordmark fallback; `APP_LOGO_URL` env
  swaps in an image, no code change needed.
- `translations/` — per-locale JSON merged over the library defaults + provider.
- `chart/` — Helm chart; image is `ghcr.io/workfloworchestrator/nsi-orchestrator-ui`.

There is **no** agent/CopilotKit page and no `example-form` here (they exist in
the upstream fork but were removed), and no `Search` page (library 11 removed
`WfoSearch`).

## Dependency cooldown

`min-release-age=8` in `.npmrc` and `minimumReleaseAge` in
`.github/renovate.json` must stay equal, including the npm rule there:
`config:best-practices` sets 3 days for npm in a package rule that overrides the
top-level value, and Renovate then writes versions that npm rejects with
ETARGET, so it skips the whole group. npm enforces the cooldown on indirect
dependencies, which Renovate cannot. A package younger than that needs
`npm install <pkg>@<version> --min-release-age-exclude=<pkg>` (npm 11.20), not
`--min-release-age=0`, which also admits young indirect dependencies. Lock file
maintenance sets `minimumReleaseAge` to `null`: it has no release timestamp, so
Renovate would keep `renovate/stability-days` pending forever and never
automerge it.

Renovate uses `rangeStrategy: pin`. Keep `orchestrator-ui-components` on an
exact version (never `*`), so library majors arrive as a separate PR instead
of being automerged by lock file maintenance.

Node is pinned to one exact version in both `Dockerfile` stages (with digest)
and every `node-version` in CI; Renovate updates them together as the
"Node.js" group. It skips Node majors: moving to the next LTS is a manual
change to all of them at once. The image and CI install the npm named in
`packageManager` in `package.json`; that field is the only npm pin.

## Library peers move together

The library pins the majors of `@elastic/eui` and `next` as peers and depends
on `next-intl` directly. A library major usually needs all of them bumped in
one change; Renovate's single-package PRs each fail `npm ci` with ERESOLVE.
If npm still refuses after bumping them together, delete `package-lock.json`
and reinstall — the old lock pins the solver. `tests/peer-dependencies.test.ts`
catches a second copy of a context provider such as `next-intl`.

Renovate does not propose majors of these, nor of `react`, `react-dom`, the
React types, `@emotion/*`, `next-query-params` and `use-query-params`
(`packageRules` in `.github/renovate.json`): the library or EUI accepts only
the current major. Bump them by hand with the library; the rule stays, as the
next major is outside the range again. Renovate cannot read the library's
ranges, so add a package to the rule when a library release starts pinning it.

`overrides` forces `next-query-params` onto the app's `next`; its peer range
stops at 15. Drop it once a release accepts 16.

The library, `uuid` (via EUI) and the next-intl stack ship ESM only.
`jest.config.cjs` replaces next/jest's `transformIgnorePatterns` so Jest
transforms them; add any new ESM-only dependency to `esmDependencies` there.

## Before committing

CI runs `npm run prettier` = `prettier -c "{**/*,*}.{ts,tsx,json,js,md}"` and
fails on any unformatted file — **including Markdown**. Always run:

```sh
npm run prettier-fix   # or: npx prettier --write <file>
npm run lint
npm run tsc
```

A Husky `pre-commit` hook runs formatting/linting on staged files.

## Outside contributions

Outside contributions follow `CONTRIBUTING.md`. An agent working for an outside contributor must
not open a pull request, issue or comment without that person's approval.

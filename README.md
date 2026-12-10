# NSI Orchestrator UI

A [Next.js](https://nextjs.org) front-end for **nsi-orchestrator**, the
central orchestration layer of the NSI (Network Service Interface) stack.
It wraps the published `@orchestrator-ui/orchestrator-ui-components`
library ([Elastic EUI](https://eui.elastic.co/) based) and adds the
navigation, branding, translations, and authentication wiring for the NSI
deployment.

It was forked from
[`example-orchestrator-ui`](https://github.com/workfloworchestrator/example-orchestrator-ui)
and tailored to the NSI domain: it points at the nsi-orchestrator
backend (REST + GraphQL + optional WebSocket) and ships a Helm chart for
deployment onto Kubernetes.

---

## Table of contents

- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Configuration](#configuration)
    - [Backend connection](#backend-connection)
    - [Authentication (OAuth2 / OIDC)](#authentication-oauth2--oidc)
    - [UI feature toggles](#ui-feature-toggles)
- [Project layout](#project-layout)
- [Customization](#customization)
    - [Navigation & menu items](#navigation--menu-items)
    - [Branding (logo)](#branding-logo)
    - [Translations](#translations)
    - [Adding pages](#adding-pages)
- [npm scripts](#npm-scripts)
- [Building & deploying](#building--deploying)
- [Local Keycloak for OAuth testing](#local-keycloak-for-oauth-testing)
- [Updating the component library](#updating-the-component-library)
- [Breaking changes](#breaking-changes)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- Integration with nsi-orchestrator, with sensible defaults
- Subscription, workflow, task and metadata management pages
- OAuth2 / OIDC login via NextAuth with refresh-token rotation
- Internationalization: `en-GB` (default) and `nl-NL`, both extensible
- Theme toggle (light / dark) and per-environment banners
- Standalone Next.js production output, containerized and packaged as a
  Helm chart

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>(Elastic EUI)"]
    UI["nsi-orchestrator-ui<br/>Next.js 16 · pages router"]
    Backend["nsi-orchestrator<br/>(REST + GraphQL + WebSocket)"]
    OIDC["OIDC Provider<br/>(e.g. Keycloak)"]

    Browser <--> UI
    UI -->|REST + GraphQL + WS| Backend
    UI -->|/api/auth/* · NextAuth| OIDC
```

The application is intentionally thin: nearly all screens come from
`@orchestrator-ui/orchestrator-ui-components`. This repo wires those
components into a Next.js app and provides the integration glue
(`pages/_app.tsx`, `configuration/`, `translations/`,
`components/AppLogo/`).

## Prerequisites

- **Node.js 24+** (the Docker image uses `node:24-alpine`)
- **npm** (the lockfile is `package-lock.json`)
- A running nsi-orchestrator backend to talk to.

## Quick start

```sh
git clone git@github.com:workfloworchestrator/nsi-orchestrator-ui.git
cd nsi-orchestrator-ui

npm install
cp .env.example .env
# edit .env — at minimum, for local dev you typically want:
#   OAUTH2_ACTIVE=false
#   ORCHESTRATOR_API_HOST=http://localhost:8080
#   ORCHESTRATOR_GRAPHQL_HOST=http://localhost:8080

npm run dev    # http://localhost:3000
```

Point the `ORCHESTRATOR_*` variables at your nsi-orchestrator instance.

## Configuration

All runtime configuration is read from environment variables.
`configuration/configuration.ts` maps them into the `OrchestratorConfig`
object that is passed to the component library;
`pages/api/auth/[...nextauth].ts` reads the OAuth/OIDC variables.

A complete starter set lives in `.env.example` — copy it to `.env` (or
`.env.local`) and adjust.

### Backend connection

| Variable                     | Description                                                   |
| ---------------------------- | ------------------------------------------------------------- |
| `ORCHESTRATOR_API_HOST`      | Base URL of the orchestrator REST API (scheme + host + port). |
| `ORCHESTRATOR_API_PATH`      | Path prefix appended to the API host (e.g. `/api`).           |
| `ORCHESTRATOR_GRAPHQL_HOST`  | Base URL of the GraphQL endpoint.                             |
| `ORCHESTRATOR_GRAPHQL_PATH`  | Path of the GraphQL endpoint (e.g. `/api/graphql`).           |
| `ORCHESTRATOR_WEBSOCKET_URL` | WebSocket URL for live updates.                               |
| `USE_WEB_SOCKETS`            | `true` to enable WebSocket-driven updates.                    |

### Authentication (OAuth2 / OIDC)

Authentication is handled by [NextAuth](https://next-auth.js.org/) with
a generic OIDC provider configured from the `wellKnown` URL. PKCE +
state checks are enabled, and access tokens are refreshed automatically by
the first session request in the 5 minutes before they expire (a tenth of
the lifetime for short-lived tokens). Concurrent requests with the same
token share one refresh, so providers with single-use refresh tokens work.
The sharing is per process; run one replica.

A failed refresh is retried after 30 seconds. Once the access token has
expired without a refresh, the session carries an error and the UI signs in
again.

| Variable                                | Description                                                                                                        |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `OAUTH2_ACTIVE`                         | Set to `false` to disable login entirely (handy for local dev).                                                    |
| `OAUTH2_CLIENT_ID`                      | OAuth2 client ID.                                                                                                  |
| `OAUTH2_CLIENT_SECRET`                  | Optional. Omit for public/PKCE-only clients.                                                                       |
| `OIDC_CONF_FULL_WELL_KNOWN_URL`         | Full URL to the OIDC `.well-known/openid-configuration` document.                                                  |
| `NEXTAUTH_PROVIDER_ID`                  | Internal NextAuth provider id (e.g. `keycloak`).                                                                   |
| `NEXTAUTH_PROVIDER_NAME`                | Human-readable name shown on the sign-in screen.                                                                   |
| `NEXTAUTH_AUTHORIZATION_SCOPE_OVERRIDE` | Optional. Override the requested scopes (default: `openid profile`). Include `offline_access` for a refresh token. |
| `NEXTAUTH_SECRET`                       | Standard NextAuth secret for signing session tokens (required in prod).                                            |
| `NEXTAUTH_URL`                          | Public base URL of the deployed UI (required by NextAuth in production).                                           |

Some providers accept only the `openid` scope and issue refresh tokens when the client has them
enabled. Set `NEXTAUTH_AUTHORIZATION_SCOPE_OVERRIDE` to `openid` for those.

With `offline_access` the request carries `prompt=consent`, which providers
require for a refresh token. A provider that honours it shows its consent
screen at every sign-in, including the one the UI starts when a session has
expired.

> **Heads up:** several auth env vars were renamed in commit `edec88c`.
> See [`breaking-changes.md`](./breaking-changes.md) if you're upgrading
> from an older version.

### Authentication logging

The server writes one line per authentication event, `info` to stdout and
failures as `warn` to stderr:

```
auth event=signin outcome=ok user=3f9a1c02b7d4 refresh_token=present expires_in=3600
auth event=refresh outcome=ok user=3f9a1c02b7d4 access_token=valid refresh_in=3300
auth event=refresh outcome=failed user=3f9a1c02b7d4 access_token=expired status=400 error=invalid_grant
auth event=refresh outcome=failed user=3f9a1c02b7d4 access_token=valid reason=TypeError cause=ECONNREFUSED
auth event=refresh outcome=failed user=3f9a1c02b7d4 access_token=valid reason=discovery status=502
auth event=signout user=3f9a1c02b7d4
```

`user` is an HMAC of the subject, keyed with the NextAuth secret, so it
changes when the secret does. `access_token` is the state of the access token
when the refresh started (`valid` means an early refresh, `unknown` that the
provider sent no lifetime) and `refresh_in` the seconds until the next one.
`reason` is the error name of a request that got no answer and `cause` its
system error code. Tokens, cookies, profile data and error descriptions are
never logged. A session that ends or is renewed in the browser shows up as
`signout` or a new `signin`.

### UI feature toggles

| Variable                              | Description                                                                                                                                        |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ENVIRONMENT_NAME`                    | Label shown in the top bar (e.g. `DEVELOPMENT`, `STAGING`, `PRODUCTION`).                                                                          |
| `APP_LOGO_URL`                        | URL of a logo image shown beside the built-in Workflow Orchestrator icon. See [Branding](#branding-logo).                                          |
| `APP_NAME`                            | Header wordmark text and browser tab title (e.g. `ANA Orchestrator`); defaults to the Workflow Orchestrator wordmark.                              |
| `USE_THEME_TOGGLE`                    | `true` to show the light/dark theme switcher.                                                                                                      |
| `SHOW_WORKFLOW_INFORMATION_LINK`      | `true` to show a "more info" link on workflow pages.                                                                                               |
| `WORKFLOW_INFORMATION_LINK_URL`       | Target URL of that link.                                                                                                                           |
| `SHOW_WORKFLOW_USER_GUIDE`            | `true` to show the workflow user guide.                                                                                                            |
| `EXPAND_WORKFLOW_USER_GUIDE_ON_START` | `true` to open the workflow user guide expanded; needs `SHOW_WORKFLOW_USER_GUIDE`.                                                                 |
| `SHOW_BETA_WORKFLOW_LAYOUT_TOGGLE`    | `true` to show the "Layout: Classic \| New (beta)" toggle on the start-workflow and process detail pages.                                          |
| `ENABLE_SUPPORT_MENU_ITEM`            | `true` to add a "Support" menu item.                                                                                                               |
| `SUPPORT_MENU_ITEM_URL`               | Target URL for the support menu item.                                                                                                              |
| `ENABLE_AO_STACK_STATUS`              | `true` to show the AO-stack status indicator.                                                                                                      |
| `AO_STACK_STATUS_URL`                 | Endpoint that the stack-status widget polls.                                                                                                       |
| `START_WORKFLOW_FILTERS`              | Pipe-separated list of workflow categories to expose on the start page. Underscores are converted to spaces, e.g. `Create \| Modify \| Terminate`. |

## Project layout

```
.
├── components/AppLogo/        # branding override rendered in the side nav
├── configuration/             # env → OrchestratorConfig mapping
├── pages/                     # Next.js routes (pages router)
│   ├── _app.tsx               # providers, logo, auth wiring
│   ├── index.tsx              # WfoStartPage
│   ├── settings.tsx
│   ├── subscriptions/         # list + detail
│   ├── workflows/             # list, detail, "new"
│   ├── tasks/                 # list, detail, "new"
│   ├── metadata/              # products, product blocks, resource types, tasks, …
│   └── api/
│       └── auth/[...nextauth].ts   # NextAuth + OIDC provider
├── translations/              # en-GB / nl-NL message catalogs + provider
├── font/                      # Inter web font
├── public/                    # static assets (favicon, etc.)
├── chart/                     # Helm chart (nsi-orchestrator-ui)
├── .env.example               # template — copy to .env
├── next.config.js             # i18n + standalone output + transpiled deps
├── Dockerfile                 # multi-stage Next.js standalone build
└── docker-compose.yml         # Keycloak dev instance for OAuth testing
```

Most pages are one-liners that delegate to a component from
`@orchestrator-ui/orchestrator-ui-components`. For example:

```tsx
// pages/index.tsx
import { WfoStartPage } from '@orchestrator-ui/orchestrator-ui-components';

export default function Index() {
    return <WfoStartPage />;
}
```

This makes it easy to override individual screens by editing one file.

## Customization

### Navigation & menu items

The side navigation uses the library's default menu items. To change it, pass
an `overrideMenuItems` function to `<WfoPageTemplate>` in `pages/_app.tsx`; it
receives the default items and returns the list to show:

```tsx
const addMenuItems = (defaultMenuItems) => [
    ...defaultMenuItems,
    { name: 'Example', id: '20', href: '/example' /* … */ },
];
```

Add, remove, or reorder entries there to shape the navigation.

### Branding (logo)

The header keeps the built-in Workflow Orchestrator icon and renders a
per-deployment logo and/or wordmark **beside** it, driven by two env
vars (both optional):

| `APP_LOGO_URL` | `APP_NAME` | Header shows                                     |
| -------------- | ---------- | ------------------------------------------------ |
| —              | —          | `[icon]` + "Workflow" / "Orchestrator" (default) |
| —              | set        | `[icon]` + your text                             |
| set            | —          | `[icon]` + your logo image                       |
| set            | set        | `[icon]` + your logo image + your text           |

`APP_NAME` also sets the browser tab title. `components/AppLogo/AppLogo.tsx`
(`getAppLogo()`) and `styles.ts` own this rendering.

**Supplying the logo image.** Two ways:

- **Host it yourself** — set `APP_LOGO_URL` to any reachable URL (or a
  `data:` URI for a small inline image).
- **Ship it with the chart** (no external hosting) — paste the file into the
  Helm value `branding.logo`; the chart mounts it into the served `public/`
  dir and points `APP_LOGO_URL` at `/branding/<fileName>` automatically. SVG
  pastes as text; for local installs use
  `--set-file branding.logo=./logo.svg`, and for ArgoCD inline it as a block
  scalar in `valuesObject`. Binary formats (PNG) should use the `APP_LOGO_URL`
  data-URI route instead. See `chart/values.yaml`.

Static assets such as `favicon.png` live in `public/`.

### Translations

`translations/` contains the per-locale JSON catalogs that get **merged**
into the standard messages shipped with the component library. Add or
override keys on a per-key basis; missing keys fall back to the library
defaults.

See [`translations/README.md`](./translations/README.md) for the full
override rules, including how dynamic form-field translations from the
backend `translations/${locale}` endpoint are merged into
`pydanticForms.backendTranslations`.

To add a new locale:

1. Drop a `<locale>.json` next to the existing ones.
2. Add it to the `locales` array in `next.config.js`.
3. Add a matching `case` in `translations/translationsProvider.tsx`.

### Adding pages

Because this is the Next.js **pages router**, you add a new route simply
by creating a file under `pages/`. To make it appear in the nav, pass an
`overrideMenuItems` function to `<WfoPageTemplate>`, see
[Navigation & menu items](#navigation--menu-items).

## npm scripts

| Command                | Purpose                                     |
| ---------------------- | ------------------------------------------- |
| `npm run dev`          | Start the Next.js dev server on port 3000.  |
| `npm run build`        | Production build (emits standalone output). |
| `npm start`            | Serve the production build.                 |
| `npm run tsc`          | Type-check the project without emitting.    |
| `npm run lint`         | Run ESLint.                                 |
| `npm run prettier`     | Check formatting.                           |
| `npm run prettier-fix` | Apply Prettier formatting.                  |
| `npm test`             | Run Jest (passes with no tests).            |

A Husky `postinstall` hook is registered for pre-commit checks.

## Building & deploying

The included `Dockerfile` produces a small two-stage image:

```sh
docker build --build-arg VERSION="$(git describe --tags --always)" -t nsi-orchestrator-ui .
docker run --rm -p 3000:3000 --env-file .env nsi-orchestrator-ui
```

Internally it runs `next build` with `output: 'standalone'` (see
`next.config.js`) and copies only the runtime artifacts into the final
image. `node server.js` is the entry point and the container listens on
port `3000`. Published images live at
`ghcr.io/workfloworchestrator/nsi-orchestrator-ui`.

The Helm chart under `chart/` deploys the image onto Kubernetes.

## Versioning

The release git tag is the only place a version is written by hand. The `package.json` version is
the placeholder `0.0.0`; `.github/workflows/build-push-container.yml` checks out with
`fetch-depth: 0`, resolves the version with `git describe --tags --always`, and passes it as
`--build-arg VERSION=...`. The `Dockerfile` then runs `npm version` before `next build`, so a tag
builds `0.2.0` and any other commit builds `0.2.0-3-g1a2b3c4`. A build without the argument fails
rather than producing a mislabelled image.

For production deployments, remember to set:

- `NEXTAUTH_URL` to the public URL of the UI
- `NEXTAUTH_SECRET` to a strong random value
- the `ORCHESTRATOR_*` variables to your real backend
- `OAUTH2_*` and `OIDC_CONF_FULL_WELL_KNOWN_URL` for your IdP

## Local Keycloak for OAuth testing

`docker-compose.yml` ships a [Keycloak](https://www.keycloak.org/)
container to test the OAuth2 flow locally:

```sh
KEYCLOAK_PORT=8081 \
KEYCLOAK_ADMIN=admin \
KEYCLOAK_ADMIN_PASSWORD=admin \
docker compose up
```

Then create a realm + client in the Keycloak admin UI and point the
`OAUTH2_*` and `OIDC_CONF_FULL_WELL_KNOWN_URL` variables at it.

## Updating the component library

All `@orchestrator-ui/*` packages are pinned to an exact version, so
library upgrades (including majors) arrive as reviewable Renovate PRs.
To upgrade by hand:

```sh
npm install --save-exact @orchestrator-ui/orchestrator-ui-components@<version>
```

Check the library's release notes for breaking changes and backend
requirements (e.g. 9.0.1 needs orchestrator-core >= 5.5.0 for workflow
guides). See [`update-instructions.md`](./update-instructions.md).

## Breaking changes

Notable version-to-version breakage (env-var renames, prop changes,
etc.) is tracked in [`breaking-changes.md`](./breaking-changes.md). Read
it before you upgrade.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions made with AI tools are welcome, but a human
must review, test and stand behind them. Before sending a pull request:

```sh
npm run lint
npm run tsc
npm run prettier
npm test
```

The Husky `pre-commit` hook will run formatting/linting on staged files
automatically.

## License

See the upstream
[Workflow Orchestrator](https://github.com/workfloworchestrator)
organization for licensing terms.

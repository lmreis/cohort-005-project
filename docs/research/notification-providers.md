# Hosted in-app notification providers for Cadence

**Question:** Which hosted in-app notification provider should Cadence use? Cadence is a small learning-sandbox app built with React Router v8.3 (framework mode, SSR), React 19.2, TypeScript 5.9, a Node server, and SQLite/Drizzle. The weighting is a generous free tier and quick setup first, then real-time updates if the prebuilt inbox gives them for free.

**Date researched:** 2026-11-18. Every source below was read on that date. Package versions come from the npm registry (`registry.npmjs.org/<pkg>/latest`) and the published tarballs, read the same day.

**Candidates:** Knock, Novu, MagicBell and Courier. SuprSend gets a brief note at the end.

## TL;DR

- **Knock** and **Novu** fit best. Both free tiers allow about 10k per month with no credit card. Both have a React 19-compatible prebuilt inbox with real-time updates built in. Both let the inbox run with just a public key in development and add signed-user auth for production.
- **Knock** has the richest free tier: unlimited workflows, unlimited seats, no hard cap, and the full seen/read/interacted/archived state set. Its server SDK is a thin, fetch-based client that is easy to fake.
- **Novu** has the cheapest paid step ($30/mo vs Knock's $250/mo). Its dev setup is simpler (HMAC of the user id, not RS256 JWTs) and its docs walk through a React Router quickstart. On the free plan it is capped at 5 workflows and 24 h activity retention, and dev and prod runs share one quota.
- **Courier** is workable. It requires a backend-minted JWT even in dev, its docs say the inbox is client-side only, and you must call `listenForUpdates()` to get real time. Test sends are billable.
- **MagicBell** has the smallest free allowance (1,000 deliveries/mo). Its `@magicbell/react` package declares no React peer range, and it requires a server-signed JWT from day one.
- **Verdict:** Knock or Novu. There is no single clear winner (details at the end).

## 1. Free-tier limits

| | Free allowance | Feature gates on free | Card needed? | Next tier |
|---|---|---|---|---|
| **Knock** (Free) | 10,000 messages/mo, with "We don't hard cap your messages." A message is "a single message delivered to a single user on a single channel". Unlimited stored profiles. 500 guide recipients. ([pricing](https://knock.app/pricing)) | Knock branding cannot be removed. No custom roles, SAML or audit logs. Unlimited workflows, seats, environments and feed retention. 30-day logs. ([pricing](https://knock.app/pricing)) | "no credit card required" ([pricing](https://knock.app/pricing)) | Starter $250/mo, 50k messages ([pricing](https://knock.app/pricing)) |
| **Novu** (Free) | 10,000 workflow runs/mo. One run is one workflow execution per subscriber after fan-out, and runs **across all environments** count toward the quota. Unlimited subscribers. ([pricing](https://novu.co/pricing), [pricing.md FAQ](https://novu.co/pricing.md)) | Up to 5 workflows, 3 team members, 2 environments, 24 h activity-feed retention. Novu branding stays, because the removal toggle "is disabled on the free plan" ([pricing](https://novu.co/pricing), [prod guide](https://docs.novu.co/platform/inbox/prepare-for-production)) | "No credit card required" ([pricing](https://novu.co/pricing)) | Pro from $30/mo, 30k runs, $1.20 per extra 1k ([pricing](https://novu.co/pricing)) |
| **MagicBell** ("Builder", $0) | 1,000 deliveries/mo across all channels, 1 project, unlimited users ([pricing](https://www.magicbell.com/pricing)) | Not stated | Not stated. **Ambiguous:** the FAQ says deliveries over the limit are charged per use, which implies billing details on a "$0" plan ([pricing](https://www.magicbell.com/pricing)) | Startup $249/mo, 50k deliveries ([pricing](https://www.magicbell.com/pricing)) |
| **Courier** (Developer) | 10,000 sends/mo. A send is one template to one recipient, and extra channels don't add sends. "Sends from Test and custom environments count the same as Production." ([pricing](https://www.courier.com/pricing)) | Not stated for branding, retention or seats. **Ambiguous:** the pricing page does not say whether Inbox is in the free plan, and neither do the [Inbox overview](https://www.courier.com/docs/platform/inbox/inbox-overview) or the [auth page](https://www.courier.com/docs/platform/inbox/authentication) | Not explicit. "Add a credit card to move to Courier's Business plan" implies no card on Developer ([pricing](https://www.courier.com/pricing)) | Business $0.005 per send, "including the first 10,000" ([pricing](https://www.courier.com/pricing)) |

**Staleness:** None of the Knock, Novu or MagicBell pricing pages show an effective date. Courier's pricing page says it was published 2026-11-12, so it is current. Novu's FAQ answer for "What is a workflow run?" was empty in the HTML render, so the definition above comes from the [markdown rendition](https://novu.co/pricing.md).

## 2. Prebuilt React inbox and React 19 / SSR

| | Package (latest, publish date) | React peer range | SSR notes |
|---|---|---|---|
| **Knock** | `@knocklabs/react` **0.15.1** (2026-11-06) | `react` / `react-dom` `^17 \|\| ^18 \|\| ^19`. It also lists optional-looking peers on `next` and `@tanstack/react-router` (npm registry) | The published `dist/esm/index.mjs` carries a `"use client"` directive (checked in the tarball). The [feed docs](https://docs.knock.app/in-app-ui/react/feed) say nothing about SSR. |
| **Novu** | `@novu/react` **3.20.0** (2026-11-16), which wraps `@novu/js` (Solid.js-based UI) | `^18 \|\| ^19` (npm). The docs say "React 19 is also supported" ([inbox overview](https://docs.novu.co/platform/inbox/overview)) | The [Next.js quickstart](https://docs.novu.co/platform/quickstart/nextjs) marks components `'use client'`. There is also a `@novu/nextjs` package. The docs say nothing about SSR, but the [React quickstart](https://docs.novu.co/platform/quickstart/react) uses React Router (`routerPush={(path) => navigate(path)}`). |
| **MagicBell** | `@magicbell/react` **1.14.0** (2026-07-29). The older `@magicbell/magicbell-react` 11.5.1 is no longer in the docs | **None declared** (npm registry), so React 19 support is unverified. The legacy package declared `react >= 18.3.1` | Components ship with `"use client"` (tarball). The [React docs](https://www.magicbell.com/docs/libraries/magicbell-react) say nothing about SSR. |
| **Courier** | `@trycourier/courier-react` **9.3.5** (2026-11-09), built on Web Components (`courier-ui-inbox`) | `react >=18`, `react-dom >=18` (npm) | "Courier Inbox and Toast support Next.js but **render client-side only**" ([React docs](https://www.courier.com/docs/sdk-libraries/courier-react-web)) |

**React Router SSR guidance (inference, not vendor-stated):** `"use client"` has no effect in React Router framework mode. No vendor documents rendering the inbox on the server. All four inboxes need a browser session (sockets, user token), so render them after hydration in every case. Either mount them in a `useEffect` gate or use `React.lazy` inside a client-only wrapper. I tried to run a `renderToString` smoke test of each package, but this environment did not allow it, so SSR import safety is unverified.

## 3. Real-time updates

- **Knock:** The feed is described as "real-time" over "socket connections". `auto_manage_socket_connection` disconnects inactive tabs, and an experimental BroadcastChannel option syncs tabs ([feed docs](https://docs.knock.app/in-app-ui/react/feed)). Real time works by default.
- **Novu:** The inbox "manages the real-time unread count" and syncs interactions "in real-time" ([inbox overview](https://docs.novu.co/platform/inbox/overview)). The README documents an overridable `socketUrl` ([npm README](https://www.npmjs.com/package/@novu/react)), and `@novu/js` depends on `socket.io-client` and `partysocket` (npm registry). The EU socket URL is `wss://eu.socket.novu.co` ([prod guide](https://docs.novu.co/platform/inbox/prepare-for-production)). Real time works by default.
- **MagicBell:** The docs say nothing about it. The package depends on `reconnecting-websocket` and ships `internal/stores/realtime-store.js` (npm registry and tarball). It is likely built in, but undocumented.
- **Courier:** You must call `inbox.listenForUpdates()` after sign-in to open the WebSocket. "Without it, the inbox loads once and doesn't update" ([React docs](https://www.courier.com/docs/sdk-libraries/courier-react-web)).

## 4. Node server SDK and trigger call

- **Knock:** `@knocklabs/node` 1.41.1. It is "generated with Stainless", uses global `fetch` (a custom `fetch` can be injected) and retries twice by default ([README](https://github.com/knocklabs/knock-node)).
  ```ts
  const knock = new Knock(); // reads KNOCK_API_KEY
  await knock.workflows.trigger('new-comment', { recipients: ['user-1'], data: { ... } });
  ```
- **Novu:** `@novu/api` 3.20.0. `@novu/node` is deprecated, with support ending 2025-03-20 (npm registry). It runs on Node, Bun, Deno and Workers, and supports a custom `HTTPClient` with `beforeRequest` hooks ([TS SDK docs](https://docs.novu.co/platform/sdks/server/typescript)).
  ```ts
  const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY });
  await novu.trigger({ workflowId: 'new-comment', to: { subscriberId: 'user-1' }, payload: { ... } });
  ```
- **MagicBell:** `magicbell-js` 1.8.0, using `import { Client } from 'magicbell-js/project-client'`. The documented send path is `client.broadcasts.createBroadcast({ title, content, recipients: [{ externalId }] , ... })` ([JS docs](https://www.magicbell.com/docs/libraries/magicbell-js)). `@magicbell/core` is deprecated (npm registry).
- **Courier:** `@trycourier/courier` 10.0.1 (published 2026-11-17). It requires Node 20+. `client.send.message({ message: { to, content } })` reads `COURIER_API_KEY`, and `client.auth.issueToken({ scope, expires_in })` mints inbox JWTs ([npm README](https://www.npmjs.com/package/@trycourier/courier)). To reach the inbox, you add `inbox` to the message routing ([Inbox overview](https://www.courier.com/docs/platform/inbox/inbox-overview)).

## 5. Recipient identity and inbox auth

| | Identity | Auth | Required? |
|---|---|---|---|
| **Knock** | `user={{ id }}`, which is your own user id. Recipients are created on trigger. | An RS256 JWT with `sub` set to the user id. The backend signs it with `signUserToken('user-1')` from `@knocklabs/node` using `KNOCK_SIGNING_KEY`, and the token is passed as `userToken` ([security docs](https://docs.knock.app/in-app-ui/security-and-authentication), [README](https://github.com/knocklabs/knock-node)) | **Off by default.** The public key alone works in dev. "Production environments should enable enhanced security mode" ([security docs](https://docs.knock.app/in-app-ui/security-and-authentication)) |
| **Novu** | `subscriberId`, which is your own user id. Missing subscribers are auto-created ([Next.js quickstart](https://docs.novu.co/platform/quickstart/nextjs)). | `subscriberHash` = HMAC-SHA256(secretKey, subscriberId) as hex, computed server-side with `node:crypto` ([prod guide](https://docs.novu.co/platform/inbox/prepare-for-production)) | You enable it per environment with a toggle. Once it is on, "the Inbox will not load" without the hash ([prod guide](https://docs.novu.co/platform/inbox/prepare-for-production)) |
| **MagicBell** | `user_external_id` and/or `user_email` | An HS256 User JWT signed with the project secret and passed as `token` to `Provider` ([user auth](https://www.magicbell.com/docs/api/authentication/user), [React docs](https://www.magicbell.com/docs/libraries/magicbell-react)) | Always. `token` is a required prop. No dev alternative is documented. |
| **Courier** | `userId` | A JWT minted by `POST /auth/issue-token` (`client.auth.issueToken`) with scope `user_id:<id> inbox:read:messages inbox:write:events`. Set `expires_in`, because a token without it never expires. The SDK does not refresh tokens ([auth docs](https://www.courier.com/docs/platform/inbox/authentication)) | Always. It is "the auth model for every Courier client SDK". No dev alternative is documented. |

## 6. Read / seen / archive state

- **Knock:** seen, read, interacted, archived and link_clicked are tracked as independent timestamps ([message statuses](https://docs.knock.app/send-notifications/message-statuses)). The badge can count `unseen` or `unread`, and the popover marks items seen on open ([feed docs](https://docs.knock.app/in-app-ui/react/feed)).
- **Novu:** unread/read, archived and snoozed. The README's localization keys include `inbox.status.archived`, `unread` and `unreadRead` ([npm README](https://www.npmjs.com/package/@novu/react)), and the [inbox overview](https://docs.novu.co/platform/inbox/overview) mentions snoozing. No separate "seen" state is documented.
- **MagicBell:** read/unread is documented ([React docs](https://www.magicbell.com/docs/libraries/magicbell-react)). Seen and archive are not documented on that page.
- **Courier:** read, opened and archived timestamps, with tabs that filter by `status` and `archived` ([React docs](https://www.courier.com/docs/sdk-libraries/courier-react-web)).

## 7. Faking in tests

No vendor documents official mocks for the inbox or server SDK. The practical approach is the same for all four:

1. Put a `Notifier` adapter in front of the trigger call. Use an in-memory fake in Vitest and the real SDK in prod.
2. Render the inbox client-only, so server tests never touch it.

Per vendor:

- **Knock:** The SDK is a thin, generated HTTP client with an injectable `fetch` and `maxRetries` ([README](https://github.com/knocklabs/knock-node)). Channels support a sandbox mode that produces a "Not sent" status ([message statuses](https://docs.knock.app/send-notifications/message-statuses)). Separate environments are free.
- **Novu:** The SDK is a generated client with a pluggable `HTTPClient` ([TS SDK docs](https://docs.novu.co/platform/sdks/server/typescript)). A Dev environment exists, but its runs count toward the 10k quota ([pricing.md](https://novu.co/pricing.md)).
- **MagicBell:** The SDK is a generated `magicbell-js` client. No test mode is documented.
- **Courier:** Isolated Test and Production environments, each with its own key ([quickstart](https://www.courier.com/docs/getting-started/quickstart)). "Test sends are billable", so avoid hitting Courier in CI.

## 8. Setup effort (signup to first notification in the inbox)

- **Novu (about 5 steps, the lowest effort):** sign up, `npm i @novu/react`, and render `<Inbox applicationIdentifier subscriberId />`. Then create a workflow with an In-App step in the dashboard and click **Trigger** → **Test Workflow** ([React quickstart](https://docs.novu.co/platform/quickstart/react)). No backend code is needed to see the first notification.
- **Knock (about 6 steps):** sign up, create an in-app feed channel and a workflow, then `npm i @knocklabs/react` and render `KnockProvider` + `KnockFeedProvider` + `NotificationFeedPopover` with the public key and channel id ([feed docs](https://docs.knock.app/in-app-ui/react/feed)). Trigger from the dashboard or `knock.workflows.trigger`. In dev, the token is not needed.
- **Courier (about 6 steps, plus a backend route on day one):** get an API key, add a server route that calls `client.auth.issueToken`, `npm i @trycourier/courier-react`, then call `signIn({ userId, jwt })` and `listenForUpdates()` and render `<CourierInbox />`. Finally, send with `inbox` in the routing ([Inbox overview](https://www.courier.com/docs/platform/inbox/inbox-overview), [auth docs](https://www.courier.com/docs/platform/inbox/authentication)).
- **MagicBell (about 5 steps, plus JWT signing on day one):** get the API key and secret, sign an HS256 User JWT on the server, `npm i @magicbell/react`, render `<Provider token><Inbox/></Provider>`, then send with `createBroadcast` ([React docs](https://www.magicbell.com/docs/libraries/magicbell-react), [user auth](https://www.magicbell.com/docs/api/authentication/user)).

**SuprSend (brief):** `@suprsend/react-inbox` is deprecated on npm ("Package no longer supported"). Its replacement is `@suprsend/react` 1.6.0, which declares a loose `react >= 16.8.0` peer. The server SDK is `@suprsend/node-sdk` 1.15.1 (npm registry). I did not evaluate SuprSend further.

## Comparison table

| | Knock | Novu | MagicBell | Courier |
|---|---|---|---|---|
| Free allowance | 10k messages, soft cap | 10k runs (dev + prod combined) | 1k deliveries | 10k sends (test counts) |
| Free gates | branding only, roughly | 5 workflows, 3 seats, 24 h retention, branding | unclear | unclear (Inbox on free not stated) |
| Card on free | No | No | Not stated | Not stated (implied no) |
| React pkg | `@knocklabs/react` 0.15.1 | `@novu/react` 3.20.0 | `@magicbell/react` 1.14.0 | `@trycourier/courier-react` 9.3.5 |
| React 19 peer | Yes | Yes | Not declared | `>=18` (open-ended) |
| SSR | Render client-only (not documented) | Render client-only (not documented) | Render client-only (not documented) | Documented client-only |
| Real-time | Built in | Built in | Built in (undocumented) | Opt-in `listenForUpdates()` |
| Node SDK | `@knocklabs/node` `workflows.trigger` | `@novu/api` `novu.trigger` | `magicbell-js` `broadcasts.createBroadcast` | `@trycourier/courier` `send.message` |
| Inbox auth | RS256 JWT, optional in dev | HMAC hash, optional toggle | HS256 JWT, always | API-minted JWT, always |
| States | seen/read/interacted/archived | read/unread/archived/snoozed | read/unread | read/opened/archived |
| Test story | thin fetch client, sandbox channels, free envs | pluggable HTTP client, Dev env (counts) | none documented | Test env (billable) |
| Setup effort | Low | Lowest | Medium | Medium |

## Recommended shortlist

1. **Knock.** It has the most generous and least gated free tier: unlimited workflows and seats, no hard cap, and no card. It also has real-time with no extra calls, the fullest set of engagement states, token auth that is optional in dev, and the easiest server SDK to fake (generated, `fetch`-injectable). The cost of outgrowing the sandbox is high ($250/mo), but that is irrelevant at sandbox scale.
2. **Novu.** It has the fastest path to a first notification (dashboard trigger, no backend code), a React Router-based quickstart, the simplest prod auth (one HMAC line), and a $30 paid step. The 5-workflow cap and the shared dev/prod quota are the main free-tier constraints.

**Single clear winner: no.** Knock and Novu both fully meet the stated priorities: a no-card free tier of about 10k per month, a React 19 inbox with built-in real time, and dev-optional user auth. Each leads on a different priority, so the choice comes down to taste. Knock wins on free-tier headroom and state richness. Novu wins on setup speed, auth simplicity and upgrade cost. I lean towards Knock for a sandbox that may grow many notification types, since Novu's free plan caps workflows at 5.

## Sources

- Knock pricing: https://knock.app/pricing
- Knock React feed: https://docs.knock.app/in-app-ui/react/feed
- Knock security and authentication: https://docs.knock.app/in-app-ui/security-and-authentication
- Knock message statuses: https://docs.knock.app/send-notifications/message-statuses
- Knock Node SDK README: https://github.com/knocklabs/knock-node (also https://www.npmjs.com/package/@knocklabs/node)
- Novu pricing: https://novu.co/pricing and https://novu.co/pricing.md
- Novu React quickstart: https://docs.novu.co/platform/quickstart/react
- Novu Next.js quickstart: https://docs.novu.co/platform/quickstart/nextjs
- Novu Inbox overview: https://docs.novu.co/platform/inbox/overview
- Novu prepare for production (HMAC): https://docs.novu.co/platform/inbox/prepare-for-production
- Novu TypeScript server SDK: https://docs.novu.co/platform/sdks/server/typescript
- `@novu/react` README: https://www.npmjs.com/package/@novu/react
- MagicBell pricing: https://www.magicbell.com/pricing
- MagicBell React: https://www.magicbell.com/docs/libraries/magicbell-react
- MagicBell User JWT: https://www.magicbell.com/docs/api/authentication/user
- MagicBell JS client: https://www.magicbell.com/docs/libraries/magicbell-js
- Courier pricing: https://www.courier.com/pricing
- Courier React SDK: https://www.courier.com/docs/sdk-libraries/courier-react-web
- Courier Inbox overview: https://www.courier.com/docs/platform/inbox/inbox-overview
- Courier Inbox authentication: https://www.courier.com/docs/platform/inbox/authentication
- Courier quickstart: https://www.courier.com/docs/getting-started/quickstart
- `@trycourier/courier` README: https://www.npmjs.com/package/@trycourier/courier
- npm registry metadata (versions, peers, deprecations, publish dates) for every package named: `https://registry.npmjs.org/<package>`

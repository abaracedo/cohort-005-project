# Which third-party notification service fits Cadence?

Research for issue #2. Findings only; the decision is issue #3.
Researched 2026-12-08 from vendor docs and pricing pages (pricing changes often; re-check before deciding).

Context: Cadence is React Router 8 + Node + SQLite (Drizzle). It already sends transactional email through Postmark (`app/lib/mailer.server.ts`). Goal: in-app notifications (bell, unread count, list) backed by a hosted service.

Confidence markers: **[gap]** = the page fetched did not say; needs a follow-up read or a trial account before relying on it. Everything else is stated on the cited page.

## Summary table

| Service | Ships inbox UI (bell / unread / read state) | React / headless | Free tier | Paid entry | User identity + security | Postmark | Local dev without live account |
|---|---|---|---|---|---|---|---|
| Knock | Yes: feed with badge counts, read/seen/archive | `@knocklabs/react` components; headless primitives | 10,000 messages/mo | $250/mo (Starter) | User id + public key; signed JWT (RS256) in enhanced-security mode | Yes (native channel) | No emulator; CLI pull/push; environments |
| Novu | Yes: `<Inbox />` with bell, real-time unread count | `@novu/react` (React 18+), hooks, `@novu/js` | 10K workflow runs/mo | $30/mo (Pro) | subscriberId; HMAC `subscriberHash` | Yes | Self-host OSS, but needs MongoDB + Redis (not SQLite) |
| Courier | Yes: `<CourierInbox />` with unread badge, toasts | `@trycourier/courier-react` v9; headless [gap] | 10,000 sends/mo | $0.005/send (Business) | userId + backend-issued scoped JWT | Yes | Test environment with separate keys; no emulator |
| MagicBell | Yes (inbox is the core product) | React components + separate headless SDK (`useBell`, `unreadCount`) | 1,000 deliveries/mo | $249/mo (Startup) | external id/email + optional HMAC, or User JWT | Not in listed email integrations; SMTP listed [gap] | Not covered [gap] |
| SuprSend | Yes: inbox with read/seen/archive | `@suprsend/react`; headless hooks | 10,000 notifications/mo | $100/mo (Essentials) | Signed JWT user tokens (HMAC subscriber_id deprecated) | Yes | Not covered [gap] |
| Pusher Channels | No: realtime transport only | `pusher-js`; build UI yourself | 200k msgs/day, 100 connections | $49/mo | Private-channel auth endpoint on your server | n/a (not email) | Not covered [gap] |
| Ably | No: realtime transport; history is not a read-state store | Ably SDKs; build UI yourself | 500 MAU | from $29/mo (annual) | Server-signed JWT/tokens with clientId + capabilities | n/a | Not covered [gap] |

Key structural split: Knock, Novu, Courier, MagicBell and SuprSend store per-user notifications and read state for you. Pusher and Ably only push messages in real time; Cadence would still need its own SQLite table for notifications and read state.

## Per-service findings

### Knock
- Inbox: a feed is a per-user list of in-app messages; Knock tracks "accurate badge counts" and read, seen and archive state. Drop-in React components and lower-level primitives for headless UIs; websocket real-time included. [Overview](https://docs.knock.app/in-app-ui/overview)
- React: `@knocklabs/react`; `NotificationIconButton` is the bell, `NotificationFeedPopover` the list; badge counts "seen" by default, `badgeCountType="unread"` counts unread. The page does not document headless hooks. [React feed](https://docs.knock.app/in-app-ui/react/feed)
- Pricing: Free = 10,000 messages/mo, 500 guide recipients, unlimited profiles; feed included on free. Starter $250/mo incl. 50,000 messages, then $0.005 each. A message is one message to one user on one channel, so in-app plus email = 2. [Pricing](https://knock.app/pricing)
- Identity/security: client authenticates with public key + user id by default. Enhanced security mode rejects requests without a signed user token (RS256 JWT, `sub` = user id, Node SDK `signUserToken`, 3600s default expiry). Off by default in dev; Knock warns a public-key request can act as any user without it. [Security](https://docs.knock.app/in-app-ui/security-and-authentication)
- Postmark: native channel; needs Postmark server API key, from address, and an `email` property on the recipient. Optional delivery webhooks. [Postmark](https://docs.knock.app/integrations/email/postmark)
- Local dev: CLI pulls/pushes workflows to a local directory and promotes across environments; no local emulator described. [CLI](https://docs.knock.app/developer-tools/knock-cli)

### Novu
- Inbox: prebuilt `<Inbox />` React component (`@novu/react`, React 18+, supports 19); bell sub-component; unread count updates in real time; read state syncs to backend. Hooks in `@novu/react` or `@novu/js` for custom UI. [Inbox](https://docs.novu.co/platform/inbox/overview)
- Identity: pass subscriber id (profile fields optional); subscribers created on first session. Updating an existing subscriber's profile requires HMAC `subscriberHash`. [Inbox](https://docs.novu.co/platform/inbox/overview)
- Pricing: billed per workflow run (one workflow for one subscriber, any number of channels), unlimited subscribers. Free 10K runs/mo, 5 workflows, 24h activity feed. Pro $30/mo (30K runs, then $1.20 per 1K). Team $250/mo. Open-source self-hosting available. [Pricing](https://novu.co/pricing)
- Postmark: supported provider; server API key + verified sender. [Postmark](https://docs.novu.co/platform/integrations/email/postmark)
- Self-host/local: requires MongoDB and Redis (plus Node 22, pnpm, 8GB RAM recommended for dev). SQLite is not mentioned. [Self-hosting](https://docs.novu.co/community/self-hosting-novu/overview), [Run locally](https://docs.novu.co/community/run-in-local-machine)

### Courier
- Inbox: `@trycourier/courier-react` v9; `courier.shared.signIn({ userId, jwt })` then `<CourierInbox />`; unread count badge in header and unread dots; toasts. Older `@trycourier/react-inbox` is deprecated. Page does not describe a bell or headless hooks. [Inbox](https://www.courier.com/docs/platform/inbox/inbox-overview)
- Auth: backend calls `POST /auth/issue-token` with the API key and a scope such as `user_id:<id> inbox:read:messages inbox:write:events`; always set `expires_in`; SDKs do not auto-refresh tokens; EU workspace uses a separate host. [Authentication](https://www.courier.com/docs/platform/inbox/authentication)
- Pricing: Developer free 10,000 sends/mo; Business $0.005 per send (including the first 10,000); a send = one template to one recipient regardless of channel count. [Pricing](https://www.courier.com/pricing)
- Postmark: supported; server token + from address. [Postmark](https://www.courier.com/docs/external-integrations/email/postmark)
- Local dev: separate environments, each with own keys ("Start with Test"); no emulator described. [Authentication](https://www.courier.com/docs/platform/inbox/authentication)

### MagicBell
- Inbox is the core product; React, Preact, Svelte, web components, and a separate headless React SDK are listed. [Docs index](https://www.magicbell.com/docs/), [Headless SDK](https://magicbell.com/docs/libraries/react-headless)
- Per the headless SDK, `useBell` exposes `unreadCount` and `markAllAsSeen`; identity via `userExternalId`/`userEmail` with optional HMAC `userKey`; React components also accept a User JWT. Source: web-search summary of the headless docs and a package mirror, not read directly from the primary page; verify. [React components](https://www.magicbell.com/docs/libraries/magicbell-react)
- Pricing: Builder free = 1,000 deliveries/mo, 1 project; Startup $249/mo = 50,000 deliveries, then $0.0025 each. Deliveries counted per channel. [Pricing](https://www.magicbell.com/pricing)
- Email: the docs index lists Amazon SES, Mailgun, Ping Email, SMTP, SendGrid; Postmark is not listed (Postmark offers SMTP, so SMTP may work; untested here). [Docs index](https://www.magicbell.com/docs/)
- Local dev: a Push Notification Test Toolkit and CLI exist; no local-emulator details found. [gap]

### SuprSend
- Inbox: handles read, seen, archive state; drop-in React components and headless hooks; package `@suprsend/react` (older `@suprsend/react-inbox` is unsupported); auth moved from HMAC subscriber_id to signed JWT user tokens. Page did not cover a bell or badge in detail. [Inbox overview](https://docs.suprsend.com/docs/inbox-overview)
- Pricing: Free 10,000 notifications/mo; Essentials $100/mo (50,000, then $2 per 1,000); Business $250/mo (50,000, then $5 per 1,000). Each channel per user counts separately; email provider costs are paid to the provider. [Pricing](https://www.suprsend.com/pricing)
- Postmark: supported vendor; server token, verified sender, optional status webhook. [Postmark](https://docs.suprsend.com/docs/postmark)
- Local dev/sandbox: not covered. [gap]

### Pusher Channels (low-level)
- Not an inbox. Private channels require a server-side authorization endpoint called on `subscribe`. [Private channels](https://pusher.com/docs/channels/using_channels/private-channels/)
- Cache channels keep only the last event, for up to 30 minutes; no history found. Cadence would store notifications and read state itself. [Cache channels](https://pusher.com/docs/channels/using_channels/cache-channels/)
- Pricing: free Sandbox 200k messages/day, 100 connections; Startup $49/mo (1M/day, 500 connections); Pro $99/mo. [Pricing](https://pusher.com/channels/pricing/)
- Pusher Beams overview mentions no inbox or persistence. [Beams](https://pusher.com/docs/beams/)

### Ably (low-level)
- Token auth: server signs JWT with API key; carries `clientId` and capabilities; max 24h TTL for access tokens. [Token auth](https://ably.com/docs/auth/token)
- History is "not a database": no per-user read tracking; defaults not stated on the fetched page. Read state must be stored by Cadence. [History](https://ably.com/docs/storage-history/history)
- Pricing: free up to 500 MAU with all features, 1-month message retention; Pro from $29/mo (billed annually, 1K MAU example); Business from $349/mo. [Pricing](https://ably.com/pricing)

## Cross-cutting observations

- **SQLite constraint:** none of the hosted services require a database from Cadence. Only self-hosted Novu has infrastructure needs (MongoDB + Redis), which Cadence does not run.
- **Fronting Postmark:** Knock, Novu, Courier and SuprSend all document Postmark as a provider. MagicBell does not list it. Pusher and Ably do not do email. Cadence could keep `mailer.server.ts` as is or route email through the vendor.
- **Billing units differ:** per message (Knock), per workflow run (Novu), per send (Courier), per delivery per channel (MagicBell), per notification per channel (SuprSend), per connection/message (Pusher), per MAU (Ably). The same event sent in-app and by email counts twice on Knock, MagicBell and SuprSend, once on Novu and Courier.
- **Security pattern:** every inbox vendor needs Cadence's server to mint a signed token or HMAC per logged-in user; Cadence's session user id would be the vendor user id.
- **Local dev story is thin everywhere:** no vendor documented a local emulator. Practical options are a free-tier dev environment per vendor, or stubbing the client in tests.

## Open gaps to close before issue #3
- MagicBell: confirm bell/unread/JWT on the primary pages; Postmark via SMTP.
- SuprSend: bell, badge count, sandbox/dev environments.
- Courier: headless support, whether users must be pre-created.
- Pusher and Ably: testing/local story not checked.
- Pricing is page-level only; no volume estimate for Cadence was applied.

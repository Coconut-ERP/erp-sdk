---
name: erp-miniapp
description: Builds mini apps on Coconut ERP with erp-sdk — small web apps that use the ERP as their database, access control and identity, opened inside the ERP in an iframe. Covers starting with `erp-miniapp init` (Next.js + Bun), declaring tables in schema.json and checking them with `assertSchema`, Telegram-style signed initData and `session()`, service-account permissions, per-feature roles (ERP groups via `member()` or an app role table — always asked of the user), and the deploy contract (Railpack, PORT, own subdomain, schema review). Use when the user wants an app on the ERP ("a leave request app", "a data entry form for staff", "a dashboard app for managers", "a web app without its own database") or mentions mini apps, schema.json, initData or deploying to the ERP. Scripts that only read or write existing data are erp-data.
---

# Mini apps on the ERP

A mini app is a small web app installed per workspace and served at its own
subdomain (its own origin, no path prefix). The ERP opens it in an iframe pointing
at that origin and supplies its data, access control and user identity through
Telegram-style signed initData. The
**server** half is required: it holds the API key and calls the ERP through the
SDK. The **frontend** half is optional and never sees the key.

Four constraints shape every design:

1. **The app cannot create tables.** Its service account is a `writer` — full on
   records, files and dashboards, read-only on objects and fields. It declares the
   tables it needs in `schema.json`, and the deployer reviews and creates them. → §2
2. **The app never receives a user JWT.** It receives signed `initData` and trades it
   for a verified identity with `session()`. → §3
3. **The API key rotates on every deploy.** Read `process.env.ERP_API_KEY`; never
   hard-code it or keep it anywhere else. → §5
4. **Who may use which feature is a design decision you MUST ask the user about**
   before writing it — ERP roles and groups, or the app's own role table. → §4

## 1. Start with erp-miniapp init

Every mini app starts from `erp-miniapp-cli`:

```bash
npm i -g https://github.com/Coconut-ERP/erp-miniapp-cli/releases/download/latest/erp-miniapp-cli.tgz
erp-miniapp init leave-request
```

It writes a Next.js + Bun project with `@erp/miniapp-ui`, erp-sdk, `schema.json`,
the initData bridge (`src/lib/client/init-data.ts`, `withErp` in
`src/lib/api/route.ts`), the SDK boot in `src/lib/erp/`, and installs these skills
into the project. `erp-miniapp zip` packages it for deploy (→ §5). Iterate on it
rather than starting from nothing.

**In an `erp-miniapp init` project**, the tables are declared in
`src/lib/erp/schema.ts` (`declaration()`) — that is the source of truth;
`bun run schema` regenerates `schema.json` from it, so never edit `schema.json` by
hand there. Boot is lazy, in `src/lib/erp/app.ts` (`getErp()`), and runs
`assertSchema(declaration())`. Edit those files; don't add the snippet below.

**Other setups** (plain Node, Express, …) boot in this order, reading `schema.json`
from the project root:

```ts
import { readFileSync } from "node:fs";
import { createMiniApp } from "erp-sdk";

const schema = JSON.parse(readFileSync("schema.json", "utf8"));   // run from the project root

const app = await createMiniApp({
  baseUrl: process.env.ERP_BASE_URL,
  apiKey: process.env.ERP_API_KEY,
  permissions: [                                  // a missing permission fails at boot
    { resource: "object", action: "read" },
    { resource: "object:field", action: "read" },
    { resource: "object:record", action: "read" },
    { resource: "object:record", action: "create" },
  ],
});

const { "Leave Request": leaves } = await app.assertSchema(schema);   // one clear error on mismatch
```

Declare only the permissions the app uses. Never declare `*`, `object:create` or
`object:field:create`: a service account never holds them, so the app would die at
boot with `MissingPermissionsError`.

## 2. Declare tables in `schema.json`

The deployer reviews `schema.json` at the project root. In an `erp-miniapp init`
project, write the declaration in `src/lib/erp/schema.ts` and run `bun run schema` to
regenerate `schema.json`. In other setups, edit `schema.json` directly. Either way it
holds the same shape — each object is the body of `POST /objects` plus its `fields`:

```json
{
  "objects": [
    {
      "name": "Leave Request",
      "fields": [
        { "name": "Requester", "type": "single_select", "config": { "source": "workspace_users" } },
        { "name": "Reason", "type": "long_text" },
        { "name": "Status", "type": "single_select",
          "config": { "source": "static", "options": ["pending", "approved"] } }
      ]
    }
  ]
}
```

Check it before uploading:

```js
import { validateSchema } from "erp-sdk";
validateSchema(schema);          // string[] of backend errors, no credentials needed; [] = valid
await app.schemaPlan(schema);    // diff against the live workspace, never throws
```

`formula` / `lookup` / `rollup` cannot be declared; a `relation` names its target in
`config.targetObject` by table name; and a schema can only add — retyping an existing
field is a `conflict` someone fixes by hand. Format, types and rules:
`references/schema.md`.

## 3. Know who is using the app

Every frontend request carries `X-Init-Data`; the server turns it into a verified
user with `app.session(initData)` → `{ user, client, expiresIn }`, cached per string.
initData lives **5 minutes** with no refresh token, so a 401 is routine and the
frontend asks the host for a fresh string with
`window.parent.postMessage({ type: "erp-miniapp:request-init-data" }, "*")`. `parseInitData()` in the browser is
unverified and for display only. Middleware, frontend code and caching:
`references/identity.md`.

Pick one authority model early:

| | App authority (default) | User authority (opt-in) |
| --- | --- | --- |
| Calls run as | the app's service account | `session(initData).client` / `asUser(token)` |
| `createdBy` | the service account | the real user |
| Who can do what | everyone who opens the app gets every feature | the user's own IAM and row scope |
| Keeping users' data apart | **the app's job**, with `where` | the server's |

Under app authority every per-user query filters on the **verified** id from
`session()`, never on an id the frontend sent (`req.erp` is the Express middleware's
result; in the Next.js template `withErp` passes
`{ erp: { app, objects }, user }` — `erp.app` is the `ErpClient`, `erp.objects` the
resolved handles):

```ts
const { user } = req.erp;
await leaves.create({ Requester: user.id, Reason: req.body.reason });
const mine = await leaves.records()
  .where("Requester", "equals", user.id)   // leaving this out leaks other users' data
  .fetchAll();
```

## 4. Feature permissions — ask before you build them

When the app gates features ("only managers approve", "HR sees every request"), it
knows who is calling from `session()`, and decides what they may do in one of two
ways:

| | A. The ERP's roles and groups | B. The app's own role table |
| --- | --- | --- |
| Source | `app.member(user.id)` → `roles` (workspace role + custom IAM groups) and `permissions` (`resource:action`, `*` expanded, denies removed) | An object declared in `schema.json` (e.g. `App Role`: user → role) that the app reads |
| Managed by | Workspace admins, in the ERP | Whoever the app lets edit that table |
| Fits | Roles that already mean something in the company (HR, Kế toán) | Roles that exist only in this app (approver of team X) |

```ts
const member = await app.member(req.erp.user.id);   // membership id or user id
const canApprove = member.roles.includes("Trưởng phòng");
```

**MUST: ask the user which model to use before implementing any permission** —
which features are gated, who holds each, and whether those people are already an
ERP group (A) or should be listed in the app (B). Do not pick one silently, and do
not hard-code user ids. Details, caching and both implementations:
`references/identity.md#feature-permissions`.

## 5. Deploy contract

The ERP builds with Railpack and runs the container behind Traefik. The app must:

- have a start command (Node: a `start` script);
- **listen on `process.env.PORT` and bind `0.0.0.0`**, not `localhost`;
- read every credential from the environment, where the ERP injects `ERP_BASE_URL`,
  `ERP_API_KEY`, `ERP_WORKSPACE_ID`, `PORT` and `ERP_DATA_DIR` (a persistent volume
  at `/.data` that survives redeploys — write files there, not in the app folder).

Each app gets its own subdomain (its own origin, Traefik `Host()` routing, nothing
rewritten), so absolute paths and asset URLs work as written — no path-prefix or
relative-URL requirement. The ERP shows that origin in an iframe.

Package with `erp-miniapp zip`: it runs `bun run check` when the project has a
`check` script (`--no-check` skips it), keeps `bun.lock`, and leaves out
`node_modules`, `.next`, `.git`, `.env*` (except `*.example`), build/agent folders and
npm/yarn/pnpm lockfiles — full list in `references/deploy.md`.

**Never set `ERP_ENV=development` on an installed app**: every record write becomes a
dry run, and the app looks healthy while saving nothing.

After install the ERP deploys on its own — unless `schema.json` needs review. Then the
app waits at `schemaStatus: "pending"` with **no build** until the deployer approves;
that is not a build failure. Sources, lifecycle and the error table:
`references/deploy.md`.

Changing the deployer's workspace structure with an admin key is not the app's job —
ask first.

## References

- `references/schema.md` — `schema.json` format, field types, backend rules,
  `validateSchema` / `planSchema` / `assertSchema`, evolving a schema.
- `references/identity.md` — the initData flow, frontend and server code, the two
  authority models, feature permissions, a security checklist.
- `references/deploy.md` — runtime contract, packaging, install sources, schema
  review, status lifecycle, operations, logo, common errors.
- Skill `erp-data` — queries, relations, `DataFrame`, SQL.
- Skill `erp-tools` — workflows, the drive, and the task board (reached through
  `session(initData).client`, never the app's own key).

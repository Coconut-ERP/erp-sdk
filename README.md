# erp-sdk

TypeScript SDK for the ERP backend. Built for **mini apps**: each customer
deployment ships one or more small TypeScript apps that use this backend as
their core engine, authenticated with a service-account API key.

Records (objects → fields → records), read-only **SQL** over the same data for
reports and dashboards, and **workflows** — work the ERP runs on a schedule,
either as a script or as a prompt handed to its copilot.

Requires Node 18+ (uses global `fetch`). Works in the browser too, but API keys
belong on a server — don't ship `erp_sk_*` keys to browsers.

## Install

This package is **not published to npm**. Every release is a prebuilt tarball
attached to a [GitHub Release](https://github.com/Coconut-ERP/erp-sdk/releases) —
install it by URL with any package manager:

```bash
npm  install https://github.com/Coconut-ERP/erp-sdk/releases/download/v0.6.0/erp-sdk.tgz
bun  add     https://github.com/Coconut-ERP/erp-sdk/releases/download/v0.6.0/erp-sdk.tgz
pnpm add     https://github.com/Coconut-ERP/erp-sdk/releases/download/v0.6.0/erp-sdk.tgz
yarn add     https://github.com/Coconut-ERP/erp-sdk/releases/download/v0.6.0/erp-sdk.tgz
```

In a `package.json` dependency list that reads:

```json
{
  "dependencies": {
    "erp-sdk": "https://github.com/Coconut-ERP/erp-sdk/releases/download/v0.6.0/erp-sdk.tgz"
  }
}
```

The tarball arrives prebuilt — no compiler, no `git`, no build step on your side.
Requires Node 18+.

The asset name never carries the version, so only the tag varies — and one tag,
`latest`, is re-pointed at every release:

```bash
npm install -g https://github.com/Coconut-ERP/erp-sdk/releases/download/latest/erp-sdk.tgz
```

Use that for a global CLI install or a throwaway script. **Do not put it in an
app's `package.json`**: package managers cache and lock by URL, so a moving URL
installs whatever was cached and stops being reproducible. Dependencies get the
pinned `v0.4.1` URL above.

Installing straight from the repo also works, **but only with npm, pnpm or yarn**:

```bash
npm install github:Coconut-ERP/erp-sdk              # tracks main; builds on install
npm install ../erp-sdk                              # local path while developing
```

Those three install the repo's devDependencies and run its `prepare` script to
build `dist/`. **Bun cannot install from the repo** — it blocks lifecycle scripts,
and even when trusted it does not install a git dependency's devDependencies, so
the build fails with `tsup: command not found`. Bun users need the release tarball.

## CLI

Installing the package also installs `erp`. It is deliberately small: it sets an
environment up, proves the credentials work, and prints the real object and field
names you need before writing code. **Reading, writing and analysing records is
the SDK's job** — that work belongs in a script, not in shell flags. Results
print as JSON on stdout; notes and errors as JSON on stderr.

```bash
export ERP_BASE_URL=http://localhost:8000 ERP_API_KEY=erp_sk_...

npx erp doctor --require object:record:create   # env, connectivity, permissions
npx erp whoami                                  # who this key is, and its IAM rules
npx erp objects list                            # what tables exist
npx erp objects show "Đơn xin nghỉ"             # fields, types, config
npx erp schema dump --out workspace.json        # whole workspace as JSON
npx erp skill install                           # the agent skills, see below
```

Errors carry what you need to fix them — `UnknownObjectError` names the object,
`MissingPermissionsError` lists the exact `resource:action` pairs to grant.
`erp help` for the command list, `erp help <command>` for details.

## For AI agents

`erp help --json` returns the entire command surface as machine-readable JSON,
and the package ships **four agent skills**, split by the jobs this SDK is used
for:

| Skill | Teaches |
| --- | --- |
| **`erp-miniapp`** | Building an app on the ERP: declaring `schema.json` and `assertSchema`, identifying users through initData, the two authority models, and the deploy contract |
| **`erp-data`** | Working a live workspace: reading the real schema first, querying with filters/sorting/pagination, walking `relation` fields without N+1, aggregating with `DataFrame` or read-only SQL, writing (and bulk-writing) safely behind a dry run |
| **`erp-tools`** | Using the ERP's tools beyond records: workflows (script or agent — triggers, publish, env, runs, plus the runner's sandbox and the `check` → `testRun` loop for the code inside one), the drive (upload, download, sharing, trash), shared variables, copilot conversations and the personal AI task board |
| **`erp-wiki`** | Writing and maintaining the workspace wiki: the four page types, slugs as addresses, draft → publish, sources versus attached documents, the lint pass, and the retrieval loop (`askWiki` with `autoRetrieve`, then the whole wiki, then a broader query) |

Each is a lean `SKILL.md` plus `references/` the agent loads only when it needs
the detail.

```bash
npx erp skill install                    # → ~/.agents/skills/{erp-miniapp,erp-data,erp-tools,erp-wiki}
npx erp skill install --skill erp-data   # just one
npx erp skill path                       # or point an agent at the files in place
```

It installs **one copy per machine**, in a directory that belongs to no single
tool, then prints how to reach them from each agent — Claude Code is the only
one that autoloads a `SKILL.md`, and only from its own directory:

```bash
mkdir -p ~/.claude/skills \
  && ln -sfn ~/.agents/skills/erp-data ~/.claude/skills/erp-data \
  && ln -sfn ~/.agents/skills/erp-miniapp ~/.claude/skills/erp-miniapp \
  && ln -sfn ~/.agents/skills/erp-tools ~/.claude/skills/erp-tools \
  && ln -sfn ~/.agents/skills/erp-wiki ~/.claude/skills/erp-wiki
# codex / opencode / pi — one line in AGENTS.md:
#   ERP tasks (erp-sdk): read the SKILL.md files under ~/.agents/skills first.
```

`--dir` overrides the target (`erp skill install --dir .claude/skills` keeps
them inside one repo instead).

## Quick start

The standard way to build a mini app is
[`erp-miniapp-cli`](https://github.com/Coconut-ERP/erp-miniapp-cli):
`erp-miniapp init <name>` creates a Next.js + Bun project with this SDK, the
initData bridge and the agent skills; `erp-miniapp zip` packages it for deploy.

```bash
npm i -g https://github.com/Coconut-ERP/erp-miniapp-cli/releases/download/latest/erp-miniapp-cli.tgz
erp-miniapp init my-app
```

The ERP serves each app at its own subdomain and opens it in an iframe there.
When the app is installed through the ERP's **Mini App module**
(`POST /mini-apps`), the platform builds it with Railpack and injects
`ERP_BASE_URL`, `ERP_API_KEY` (rotated on every deploy), `ERP_WORKSPACE_ID`,
`PORT` and `ERP_DATA_DIR` (a persistent volume mounted at `/.data` that
survives redeploys) into the container — so bootstrapping is just:

```ts
import { createMiniApp } from "erp-sdk";

const app = await createMiniApp({
  baseUrl: process.env.ERP_BASE_URL!,
  apiKey: process.env.ERP_API_KEY!, // erp_sk_... issued from IAM service accounts
  permissions: [
    { resource: "object", action: "read" },
    { resource: "object:field", action: "read" },
    { resource: "object:record", action: "read" },
    { resource: "object:record", action: "create" },
  ],
});
```

`createMiniApp` verifies the key against `/iam/me/permissions` on startup. If
the key is missing anything the app declared, it throws
`MissingPermissionsError` listing exactly what to grant — so a misconfigured
deployment fails at boot, not in the middle of a user flow.

The API key pins its own workspace on the backend, so you never pass
`X-Workspace-Id`. For user-context apps you can pass `accessToken` (JWT) +
`workspaceId` instead of `apiKey`.

## Working with objects

Objects and fields are addressed by **display name or key** — the SDK loads the
schema once and resolves names for you (`"Trạng thái"` → `status`). Unknown
names throw `UnknownFieldError` with the list of known fields.

```ts
const invoices = await app.object("Hóa đơn bán hàng"); // by name or id

// Server-side filter / sort / pagination (POST /records/query)
const page = await invoices
  .records()
  .where("Trạng thái", "equals", "approved")
  .where("Tổng tiền", "greater_than", 1_000_000)
  .orderBy("Tổng tiền", "desc")
  .limit(50)
  .withTotal()
  .fetch(); // { records, nextCursor, hasMore, total }

const all = await invoices.records().where("Trạng thái", "equals", "approved").fetchAll(); // auto-paginates
const one = await invoices.records().where("Số hóa đơn", "equals", "INV-001").first();
const n   = await invoices.records().count();
```

Operators: `equals`, `not_equals`, `contains`, `in`, `not_in`, `greater_than`,
`greater_than_or_equal`, `less_than`, `less_than_or_equal`, `is_empty`,
`is_not_empty`. Max 20 filters, 3 sorts, 1–1 000 records/page (default 50, server
limits).

### Matching a set of values, and fetching by id

`in`/`not_in` take a list of at most 200 values — the general form of a filter
that used to cost one request per value:

```ts
await invoices.records().whereIn("Trạng thái", ["approved", "paid"]).fetchAll();
await invoices.records().whereNotIn("Trạng thái", ["draft"]).fetchAll();
```

The filter target `"id"` is the record's own id rather than a field, and it
takes `equals`, `not_equals`, `in` and `not_in` only. It pairs with relations: a
relation field arrives inside `data` as an array of related record ids, no
`preload` needed, so a list screen reads the ids and then fetches them in one
request instead of one per row.

```ts
const lines = await invoiceLines.records().fetchAll();
const customerIds = lines.flatMap((line) => (line.data.customer as string[]) ?? []);

const customers = await customersTable.getMany(customerIds); // chunks by 200, keeps order
// or, one page at a time:
await customersTable.records().whereIds(customerIds.slice(0, 200)).fetch();
```

`getMany` de-duplicates the ids and returns records in the order asked for; an
id the caller's row scopes exclude is simply absent, so a shorter result is
normal. A query filtered by id skips its COUNT unless you ask for
`withTotal()` — the number is one the caller already sent in.

### CRUD

```ts
const created = await invoices.create({ "Trạng thái": "draft", "Tổng tiền": 500_000 });

await invoices.update(created.id, { "Trạng thái": "approved" }); // fetches current version
await invoices.update(created.id, { "Trạng thái": "approved" }, created.version); // explicit optimistic lock

await invoices.delete(created.id);            // soft delete
await invoices.restore(created.id, version);  // undo
```

A **relation field is written like any other field**, with the complete array of
related record ids in the order they should appear — same request, same
transaction as the rest of the row:

```ts
const order = await orders.create({
  "Mã đơn": "DH-001",
  "Chi tiết": [lineId1, lineId2],
});
```

The value replaces the whole list, so the four cases are worth memorising:
omitting the key leaves the links alone, `null` means the same thing (**not**
"clear it" — the opposite of an ordinary field), `[a, b]` makes the record link
exactly `a` and `b`, and `[]` removes every link. To add one link to a record
that has three, send all four ids:

```ts
const current = orders.linkedIds(record, "Chi tiết"); // ids straight out of data
await orders.update(record.id, { "Chi tiết": [...current, lineId3] });
```

`linkedIds` reads `data`, which carries relations on `records().…` queries but
not on `get(id)`. One write names at most `MAX_RELATION_IDS` (100) ids per field
per record — and a query returns at most 100 too, so a longer relation cannot be
edited inline at all and needs the explicit link API:

```ts
await invoices.createLink(recordId, "Khách hàng", customerRecordId);
await invoices.listLinks(recordId, "Khách hàng");
await invoices.deleteLink(recordId, "Khách hàng", customerRecordId);
```

A bad shape (a bare id, `RecordDto`s instead of ids, more than 100) throws
`RelationValueError` before the request goes out; a bad id (missing, wrong
target object, self-link) fails the entire request server-side, bulk included.

### Writing many records at once

Three calls exist so an app that touches thousands of rows does not turn each
one into its own HTTP request and its own database transaction.

```ts
// Bulk insert — one request, one transaction, all-or-nothing.
const { created } = await invoices.createMany([
  { "Số hóa đơn": "INV-001", "Tổng tiền": 500_000 },
  { "Số hóa đơn": "INV-002", "Tổng tiền": 750_000 },
]);

// Bulk update by query — one UPDATE over every matching row. null clears a field.
const result = await invoices
  .records()
  .where("Trạng thái", "equals", "draft")
  .where("Hạn thanh toán", "less_than", "2026-01-01")
  .update({ "Trạng thái": "overdue", "Ghi chú": null });
// { matched, updated, hasMore }
```

An invalid row rejects the whole insert naming its index, so a half-imported
table never happens; batches over 5 000 records are split for you. A bulk update
is capped server-side (5 000 rows per call) and sets `hasMore` when the filters
matched more than that — repeat the same call until it is false. Two rules to
know: a **unique** field cannot be *set* by a bulk update (one value across many
rows collides with itself) though it can be cleared, and computed fields
(`formula`/`lookup`/`rollup`) are left stale for the worker to recompute rather
than evaluated inside the write.

Each row of a bulk insert carries its own relation arrays, so an import links
itself as it goes. A bulk **update** is the dangerous mirror of that: one patch
applied to every match means `{ "Chi tiết": [] }` strips the links off up to
5 000 records in a single call — worth a dry run (below) and a confirmation
first.

### Dry runs: rehearsing a write

Every record write can be sent as a dry run. The backend runs the real
statement — field validation, unique checks, version checks, relation ids,
rules, computed fields — inside a transaction it then rolls back. A request that
would fail fails identically, with the same status and message; a request that
would succeed leaves nothing behind: no record, no link, no event, and `version`
does not move.

```ts
const check = await invoices
  .records()
  .where("Trạng thái", "equals", "draft")
  .update({ "Trạng thái": "overdue" }, { dryRun: true });
// { matched: 128, updated: 128, hasMore: false, dryRun: true } — nothing written
```

Rather than threading that flag through a script, set the environment:
**`ERP_ENV=development` makes every record write a dry run**, so the same code
can be rehearsed and then run for real without editing a line.

```bash
ERP_ENV=development node import.mjs   # validates everything, writes nothing
node import.mjs                        # ERP_ENV unset ⇒ production ⇒ real
```

```ts
app.mode          // "production" | "development" — from ERP_ENV or config.mode
app.dryRun        // whether writes default to a dry run
app.production()  // same credentials, other mode (fresh caches)

await invoices.create(row, { dryRun: false }); // real, even in development
await invoices.create(row, { dryRun: true });  // rehearsal, even in production
```

`NODE_ENV` is deliberately ignored — a mini app in local development still
usually means its writes — and an `ERP_ENV` value the SDK doesn't recognise
throws instead of quietly falling back to production.

Two things to hold on to. The **id a dry-run create returns is fake**: it was
generated and never saved, so it must not be cached, navigated to, or used as a
key. And dry runs only exist for the four record-write endpoints — `delete`,
`restore`, `createLink` and `deleteLink` have none, so in development mode they
throw `DryRunUnsupportedError` rather than deleting for real or pretending to;
pass `{ dryRun: false }` when you mean it. Schema changes (`createObject`,
`addField`) always run for real.

### Preloading relations (the 1-n problem)

A record query returns each outgoing relation as an array of ids, which is
enough to fetch the other side with `getMany` but still means a second round
trip. `preload` resolves the related **records** for the whole page in a fixed
number of queries instead.

```ts
const invoices = await app.object("Hóa đơn bán hàng");
const lines = await app.object("Chi tiết hóa đơn");

// 1-n: the relation field lives on the child, so pass its FieldDto.
const page = await invoices.records().preload(lines.field("Hóa đơn")).fetch();
for (const invoice of page.records) {
  const children = invoices.related(invoice, lines.field("Hóa đơn"));
}

// n-1: the field is on this object, so its name is enough.
const withParent = await lines.records().preload("Hóa đơn").fetch();
```

The direction is inferred from which object owns the field, so one query can
fan out both ways at once — an invoice carrying its customer *and* its lines is
two `preload` calls on one request:

```ts
const page = await orders
  .records()
  .preload("Customer")                 // n-1, up
  .preload(items.field("Order"))       // 1-n, down
  .fetch();
```

Preloading is one level deep: a preloaded record carries no `related` of its
own, so users → orders → items (anchored on users) is two round trips. Related
records are read under the caller's own row scopes, so preloading never
surfaces a record the caller could not have fetched by id. Up to 10 relations
per query and 50 related records per row by default (`{ limit }`, max 100).

### Declaring the tables an app needs: `schema.json`

A mini app **cannot create objects or fields** — its service account is a
`writer`, which is read-only on `object` and `object:field`. It declares what it needs in a `schema.json` at the root of its
source; whoever deploys the app reviews the declaration against the workspace
and applies it under *their* permissions, before the first build runs.

```json
{
  "objects": [
    {
      "name": "Đơn nghỉ phép",
      "fields": [
        { "name": "Lý do", "type": "long_text" },
        { "name": "Số ngày", "type": "number", "config": { "precision": 1 } },
        { "name": "Nhân viên", "type": "relation", "config": { "targetObject": "Nhân viên" } }
      ]
    }
  ]
}
```

Each entry is the body of `POST /objects` / `POST /objects/:id/fields`, plus
`fields`. Relations name their target by **display name** — an app never sees
object ids. `formula`, `lookup` and `rollup` cannot be declared (their config
addresses other fields by internal key); create those by hand.

At boot the app only checks:

```ts
const schema = JSON.parse(readFileSync(new URL("./schema.json", import.meta.url), "utf8"));

// Matches → a handle per declared object. Doesn't → SchemaMismatchError naming
// what is missing, and pointing at the deploy-time review.
const { "Đơn nghỉ phép": leaves } = await app.assertSchema(schema);
```

Catch a bad declaration before uploading the zip — same rules the backend
applies, plus the diff the review screen shows. These are pure functions, so a
CI check needs no credentials:

```ts
import { validateSchema, planSchema, schemaConflicts } from "erp-sdk";

validateSchema(schema);            // string[] of everything the backend would reject
schemaConflicts(planSchema(schema, workspace));   // workspace = `erp schema dump`.objects
await client.schemaPlan(schema);   // or let a client fetch the workspace shape for you
```

`validateSchema`, `planSchema`, `schemaConflicts` and friends are also exported
for build scripts that generate the file from TypeScript definitions.

### Shaping a workspace with an admin key

`createObject` / `ensureObject` / `addField` still exist for tooling run with an
admin key — preparing a demo workspace, for instance. Called from a mini app at
boot they only return 403, which is what `assertSchema` exists to prevent.

```ts
const orders = await admin.ensureObject("Đơn đặt hàng", [{ name: "Số lượng", type: "number" }]);
await orders.updateField("Số lượng", { name: "SL" });
await admin.deleteObject("Đơn hàng");
```

A table itself holds three things and no more — a **name**, the sidebar
**groups** it is filed under, and a **position**:

```ts
await orders.updateDefinition({ name: "Đơn hàng", groups: ["Bán hàng"], position: 2 });
await orders.rename("Đơn hàng");                        // updateDefinition({ name })
await orders.setGroups([...orders.groups, "Kế toán"]);  // groups replace whole
```

`groups` replaces the list rather than adding to it, so send the current ones
plus the new one (at most 10). There is **no description**: the object engine
stores none for a table or a field — workflows, dashboards and shared variables
have one, tables do not, and where a table needs explaining that belongs in the
workspace wiki or in the app's `schema.json`. The name is an *address*, so
renaming breaks `object("old name")` and any dashboard SQL quoting it; the
client drops its name-keyed caches afterwards. `updateDefinition` is one word
away from `update`, which writes a **record** — the table versus a row in it.

To start a runnable app built on this flow, use `erp-miniapp init <name>`
(see above).

## Worked example: leave-request mini app

The full lifecycle of an embedded mini app — declare permissions, check the
tables it declared, and create records on behalf of the interacting user:

```ts
import { readFileSync } from "node:fs";
import {
  createMiniApp,
  parseInitData,
  readInitDataFromLocation,
  receiveInitData,
  sendInitDataToFrame,
} from "erp-sdk";

// 1. Boot: fails fast with MissingPermissionsError if the key can't do this
const app = await createMiniApp({
  baseUrl: process.env.ERP_BASE_URL!,
  apiKey: process.env.ERP_API_KEY!,
  permissions: [
    { resource: "object", action: "read" },
    { resource: "object:field", action: "read" },
    { resource: "object:record", action: "create" },
    { resource: "object:record", action: "read" },
  ],
});

// 2. Check the tables declared in schema.json — the deployer already reviewed
//    and applied them, so a mismatch here means the workspace drifted.
const schema = JSON.parse(readFileSync(new URL("./schema.json", import.meta.url), "utf8"));
const { "Đơn xin nghỉ": leaves } = await app.assertSchema(schema);

// 3. Per launch: know who is interacting — Telegram-style initData.
//    The host never shares its own token with the mini app.

//    3a. Host app (main app frontend/backend, acting as the logged-in user),
//        which embeds the mini app in an iframe on the app's own subdomain:
const miniAppOrigin = "https://miniapp.example.com";
const launch = await hostClient.issueInitData(miniAppServiceAccountId);
iframe.src = `${miniAppOrigin}/#erpInitData=${encodeURIComponent(launch.initData)}`;
//        It never pushes: it answers only the frame's request, checked to come
//        from iframe.contentWindow and the app's origin, with FRESH initData.
window.addEventListener("message", async (event) => {
  if (event.source !== iframe.contentWindow || event.origin !== miniAppOrigin) return;
  if (event.data?.type !== "erp-miniapp:request-init-data") return;
  const fresh = await hostClient.issueInitData(miniAppServiceAccountId);
  sendInitDataToFrame(iframe.contentWindow!, fresh.initData, miniAppOrigin);
});

//    3b. Mini app frontend picks it up:
//        fragment first; otherwise listen, then ask the host (it never pushes):
let initData = readInitDataFromLocation();
if (!initData) {
  if (window.parent === window) throw new Error("Open this app from the ERP");
  const reply = receiveInitData({
    allowedOrigins: ["https://erp-main-app.example.com"],
    timeoutMs: 10_000,
  });
  window.parent.postMessage({ type: "erp-miniapp:request-init-data" }, "*"); // no secret
  initData = await reply;
}
const preview = parseInitData(initData); // UNVERIFIED — display only (e.g. "Xin chào An")

//    3c. Mini app server verifies it and acts with the APP's authority:
const { user } = await app.session(initData); // verified identity only
await leaves.create({
  "Người xin nghỉ": user.id, // identity recorded in the data
  "Lý do": "Việc gia đình",
  "Từ ngày": "2026-08-03",
  "Đến ngày": "2026-08-05",
  "Trạng thái": "pending",
}); // runs under the app's service account — works even if the user's own
//    role could not write this object
```

### Whose permissions apply? Two authority modes

**App authority (default — recommended, Telegram-bot style).** Anyone allowed
to *use* the app (mini app ACL) gets the app's full functionality: data
operations run on the service-account client (`app`), and `session(initData)`
is used only to know verifiably *who* is acting. Record the user id in a
field. The user needs no permissions on the underlying objects — the ERP
checked they may use the app, and the app defines what using it means.
Per-user data boundaries (e.g. "only my requests") are the app's job to
enforce in its queries.

**User authority (opt-in).** Use `session(initData).client` (or `asUser`) so
every call is limited by that user's own IAM permissions and row scopes —
`createdBy` is the real user. Pick this only when the app must mirror the
ERP's per-user data access (e.g. a generic data browser); a user without the
underlying object permissions will get 403s inside the app.

### Who may use which feature

Under app authority the app gates its own features, keyed on the verified
`user.id`. Two ways, chosen with whoever owns the app:

- **ERP roles and groups** — `app.member(user.id)` returns the member's
  `roles` (workspace role, then the custom IAM groups they are in) and flat
  `permissions` (`resource:action`, `*` expanded, denies removed). Admins
  manage membership in the ERP.
- **The app's own role table** — an object declared in `schema.json` mapping
  users to app-specific roles, read with an ordinary query.

```ts
const member = await app.member(req.erp.user.id);
if (!member.roles.includes("Trưởng phòng")) return res.status(403).end();
```

### How initData works (Telegram Mini App model)

- The host asks the backend (`POST /auth/miniapp/init-data`) for a signed
  string identifying *the current user*, *the workspace*, and *the target mini
  app* (its service account id), with an `auth_date` timestamp. The signature
  is HMAC-SHA256 keyed from the server's auth secret — same construction
  Telegram uses for Web App `initData`.
- initData is safe to pass through URLs or postMessage: it grants nothing by
  itself and can only be redeemed by the one mini app it names, because the
  exchange endpoint (`POST /auth/miniapp/session`) requires that mini app's
  API key. Stolen initData is useless without the key; a different mini app's
  key is rejected ("issued for a different mini app").
- initData expires after 5 minutes and the exchanged access token after the
  normal access TTL (~15 min). There is no refresh token: when the session
  expires, the mini app asks its host for fresh initData — start
  `receiveInitData` first, then
  `window.parent.postMessage({ type: "erp-miniapp:request-init-data" }, "*")` —
  exactly the re-launch model Telegram uses. The host
  answers only the iframe it created.
- The backend re-checks at exchange time that the user is still an active
  member of the workspace, so a removed user's stale initData is dead.
- `parseInitData` on the client is for greeting text only; nothing client-side
  is trusted. Verification lives server-side in the exchange.

Field types: `text`, `long_text`, `number`, `currency`, `percent`, `checkbox`,
`date`, `datetime`, `single_select`, `multi_select`, `url`, `email`, `phone`,
`relation`, `lookup`, `rollup`, `formula`, `attachment`.

A `lookup` follows a relation of its own object; a `rollup` aggregates the
records that link **in** — the relation lives on the child object and points at
the parent, and the parent's rollup folds every child pointing at it (`sum` over
none is `0`), or with `first` / `last` carries one child's value ordered by an
optional sort field (a customer's latest order code). Writing a child's relation is
all it takes to count it. A lookup or rollup is hidden from a reader whose read
scope is not unrestricted on every object down its chain.

## DataFrame — pandas-style analysis

`toFrame()` pulls all matching records and wraps them in an immutable,
lodash-backed `DataFrame`. Columns are field **display names** (plus `id`,
`version`, `createdAt`, `updatedAt`); computed fields are included. Use
`toFrame({ by: "key" })` for field keys instead.

```ts
const df = await invoices.records().where("Trạng thái", "equals", "approved").toFrame();

df.count();
df.sum("Tổng tiền");
df.avg("Tổng tiền");
df.where("Tổng tiền", "greater_than", 1_000_000).head(10).toArray();
df.sortBy("Tổng tiền", "desc").select("Khách hàng", "Tổng tiền").toArray();

// Group + aggregate
df.groupBy("Khách hàng")
  .agg({ revenue: ["sum", "Tổng tiền"], orders: ["count"] })
  .sortBy("revenue", "desc")
  .head(5)
  .toArray();
// [{ "Khách hàng": "An", revenue: 300, orders: 2 }, ...]

// Join two objects
const customers = await (await app.object("Khách hàng")).records().toFrame();
df.leftJoin(customers, "Khách hàng", "Tên", { prefix: "kh_" });
```

Full surface: `filter`, `where`, `map`, `select`, `rename`, `sortBy`, `unique`,
`uniqueBy`, `pluck`, `head`, `tail`, `slice`, `first`, `last`, `at`, `sum`,
`avg`, `min`, `max`, `countBy`, `keyBy`, `groupBy().agg()/count()/sum()/avg()`,
`leftJoin`. Every method returns a new frame — chains never mutate.

## SQL, dashboards and saved queries

`RecordQuery` filters one object. When the question is a `GROUP BY`, a join or a
ranking, run SQL instead: one read-only `SELECT`, executed in the database,
returning only the aggregated rows.

```ts
const df = (await app.sql(`
  SELECT "Khách hàng" AS kh, SUM("Tổng tiền")::float8 AS doanh_thu
  FROM "Đơn hàng"
  WHERE "Ngày đặt" >= @tu
  GROUP BY 1 ORDER BY 2 DESC
`, {
  params: [{ name: "tu", type: "date" }],
  values: { tu: "2026-01-01" },
})).toFrame();
```

Tables are object **display names** and columns are field display names — the
same addressing as the rest of the SDK, except SQL is **case-sensitive** and the
names must be double-quoted (`quoteIdentifier()` helps). Every object also
carries `id`, `created_at`, `updated_at`; `@workspace_id` is always bound.

What the endpoint enforces: one statement, `SELECT`/`WITH` only, read-only, at
most **1 000 rows** (`truncated: true` when cut, and there is no cursor — so
aggregate in SQL), 20 declared parameters, and the caller's own row scopes.
`assertSelectStatement` catches the first two client-side as `SqlQueryError`.

One gotcha: Postgres `numeric` serializes as a **string**, so `SUM(x)` comes
back as `"327970"`. Cast with `::float8` in SQL when you need a number
(`DataFrame` coerces on its own when aggregating).

Reusable queries live on a dashboard, where the ERP frontend can chart them:

```ts
const dash = await app.dashboard("Monitor sản xuất");        // by name or id
await dash.run("Tổng sản lượng", { thang: "2026-08" });      // QueryResult
await dash.toFrame("Sản lượng theo chuyền");                 // straight to DataFrame

await dash.addQuery({
  name: "Đơn theo tháng",
  sql: `SELECT to_char("Ngày đặt", 'YYYY-MM') AS thang,
               SUM("Tổng tiền")::float8 AS doanh_thu
        FROM "Đơn hàng" GROUP BY 1 ORDER BY 1`,
  chartType: "line",
  chartConfig: { x: "thang", y: "doanh_thu" },
});
```

`app.dashboards.list()` paginates *before* the backend filters by sharing, so a
short page says nothing about the end — read `meta.totalPages`, or call
`listAll()`.

## Workflows — work that runs on the ERP

A workflow is stored, versioned and triggered by the ERP: no service to deploy,
no cron host, and a place to keep secrets. Its `kind` decides what a run does —
`code` (the default) executes a TypeScript file exposing
`async function main(input)`, `agent` hands a stored prompt to the copilot
instead (below). The runner provides `erp`, `_` (lodash), `moment`,
`axios`, `input` and `env` without an import. Imports come from a fixed
registry — `zod`, `decimal.js`, `node:crypto`, `exceljs`, `papaparse`, mail and
chat clients, Google, CRM and payment SDKs, `ai` and the `@ai-sdk/*` providers
among them — and saving code that imports anything else fails with the full list.
`node:fs` and `node:child_process` are not in it.

```ts
const wf = await app.workflows.create({
  name: "Nhắc đơn quá hạn",
  code,                                     // must define async function main
  trigger: { type: "cron", config: { schedule: "0 0 9 * * *", timezone: "Asia/Ho_Chi_Minh" } },
  env: { SMTP_PASSWORD: "…" },              // the script reads it as process.env
});
await wf.publish();                          // drafts never run

const done = await (await app.workflow("Nhắc đơn quá hạn")).runAndWait({ ngay: "2026-08-14" });
runResult(done);   // whatever main() returned
runLogs(done);     // its console.log lines
```

Five things the API makes you get right:

- **`manual`, `cron` and `webhook` triggers exist** — no record events.
  Cron takes a **6-field schedule (seconds first)** plus an IANA timezone;
  `"0 9 * * *"` is rejected, `"0 0 9 * * *"`, `@daily` and `@every 1h` are not.
- **A webhook workflow is reached at `wf.webhookUrl`, and that URL is the whole
  credential** — anyone holding it starts a run, and nothing verifies a
  signature on the way in. `main(input)` gets the delivery unparsed
  (`{ source, method, query, headers, body, receivedAt }`, `body` being the
  exact string that was posted, so it still verifies against the sender's
  signature), and the request is answered `202` with a run id rather than with
  what the script returned. The SDK only ever **reads** that URL — retiring a
  leaked one is `POST /workflows/{id}/webhook/rotate` from a person's own
  session. `POST <webhookUrl>/test` rehearses one: same URL plus
  `/test`, works on a draft and rolls every record write back, and answers
  exactly as the live URL does — with a run id, not with output, so reading what
  the script logged takes the workflow's own read permission.
- **Every change returns the workflow to draft**, so publish again or nothing
  new runs. `version` is an optimistic lock — mismatch is a 409, `refresh()`
  and retry.
- **`setEnv` replaces the whole map** and stored values can never be read back.
  Keep one by sending `WORKFLOW_ENV_KEEP` (`"[KEEP]"`) for its name.
- **Runs are queued** (`ENQUEUED` → `PENDING` → `SUCCESS` | `ERROR`).
  `waitForRun` throws `WorkflowRunFailedError` on `ERROR` and
  `WorkflowRunTimeoutError` when time runs out — a timeout does **not** cancel
  the run.

Starting a run writes real data and the server has no dry run for it, so in
development mode `run()` throws `DryRunUnsupportedError` instead. Pass
`{ dryRun: false }` to run it anyway.

### Agent workflows — automation written as a prompt

`list()` returns `manual` workflows only; `list({ mode: "self_driving" })` (or
`"all"`) shows **scouts** — the self-optimizing loop: agent workflows created with `mode: "self_driving"`
whose short prompt says what to watch and which file one report card per run.

`kind: "agent"` keeps everything above — triggers, versions, publishing, webhook
URL, run history — and changes one thing: a run executes no script. It opens a
**hidden copilot conversation** titled after the workflow, puts the prompt in as
the first message, and ends there.

```ts
const wf = await app.workflows.create({
  name: "Tổng hợp đơn hôm qua",
  kind: "agent",
  prompt: "Tổng hợp đơn hàng hôm qua rồi ghi vào bảng Báo cáo ngày. …",
  trigger: { type: "cron", config: { schedule: "0 0 8 * * *", timezone: "Asia/Ho_Chi_Minh" } },
});
await wf.publish();

const handed = agentRunResult(await wf.runAndWait());
const chat = await app.conversations.get(handed.conversationId);
chat.activeTurn;
chat.messages.at(-1)?.content;
```

`agentRunResult` answers `{ conversationId, turnId }`. `activeTurn` is set for
as long as the agent is still working, and the last message is the answer once
it is gone.

Write a script when the work is already decided — same fields, same arithmetic,
every time; it is exact, cheap and rehearsable, and it can hold secrets. Write
an agent when writing the script is the expensive part: the task needs
judgement, the payload's shape was never pinned down, or one paragraph of
instruction would be three hundred brittle lines.

- **`SUCCESS` means handed over, not done.** The run ends when the turn is
  queued; the agent then works for minutes to an hour.
- **No env and no shared variables.** Nothing of it executes, so a secret
  stored on it would be one nothing can read — `setEnv` throws before the
  server's 409, and shared variables answer only a script run's token.
- **No `check`, no `testRun`.** There is nothing to transpile and nothing to
  rehearse, so the handle refuses both: running it is the only test, and it
  writes real data. `POST <webhookUrl>/test` runs the draft but the copilot is
  **not** in development mode, so it writes for real too.
- **Trigger input is appended to the prompt automatically**, under a heading
  telling the agent to treat it as data and never as instructions — the defence
  against a stranger posting instructions to a webhook URL. Don't write
  placeholders into the prompt.
- **The prompt is capped at 8 000 characters**, which
  `workflowPromptChars(prompt)` counts by code point.
- **Running or publishing one needs `ai:create`** besides `workflow:run:create`,
  checked at publish, at each manual run, at each cron tick and inside the run
  (403 `Workflow actor lacks ai:create`; 503 on a deployment with no copilot).
- **The conversation belongs to the actor** — the publisher, for cron and
  webhook — and is hidden, so it is theirs alone to read. Hiding is a listing
  default, not a permission: `app.conversations.list({ visibility })` takes
  `visible` (default), `hidden` or `all`, and any conversation reads by id.
- **Switching kind drops what the workflow held**, its env included when moving
  to `agent`, so `update` insists on the replacement in the same call:
  `wf.update({ kind: "agent", prompt })`.

### Proving a script before it becomes a workflow

Two calls that **store nothing** — no workflow, no draft, no run — so fixing a
script leaves nothing behind:

```ts
const report = await app.workflows.check(code);
// { valid: true } | { valid: false, error: { message: 'Expected ";"', line: 12, column: 8 } }

const t = await app.workflows.testRun({ code, input: { ngay: "2026-08-29" } });
if (!t.ok) console.error(t.error?.message, t.logs?.join("\n"));
```

`check` transpiles and throws the result away. **Invalid code is an answer, not
an exception** — it only throws when the request itself fails (no permission, or
a 503 runner). It catches syntax, a missing `main()`, an import outside the
runner's registry and oversized code; it cannot catch a wrong table name or a
logic error, which is what a test run is for. Run it after every edit: one round
trip, no runner slot.

`testRun` executes in the real runner with the script's own SDK in development
mode — record writes are validated in full and rolled back (the ids it returns
are not real), `delete`/`restore`/link calls refuse to run, schema writes
execute, and anything sent outward is sent. Capped at one minute. `ok: false` is
a script that threw on an otherwise-200 response; a 503 means the runner is
busy — resend the same code rather than rewriting it. Unlike `run()`, it is
**not** blocked in development mode: rehearsing is the point of it.

On an existing workflow, `wf.testRun(code?, input?)` runs the script **as that
workflow**, so its stored env and granted shared variables reach the script —
the only way a script that verifies a signature or calls an API with a key is
testable at all. It takes `manage` on the workflow, changes nothing about it,
and with no `code` rehearses what the workflow currently holds.

One backend quirk worth knowing: a run started immediately after `publish()`
sometimes comes back `ERROR` with the generic message `"Workflow run failed"` —
the runner has not picked the new version up. Anything the script itself throws
produces a specific message, so treat that one as "retry in a few seconds".

### Shared variables — what one run leaves for the next

Env is where a workflow keeps a **secret**; `app.variables` is where it keeps
**state**: a checkpoint, a sync cursor, the id of the last thing processed.
Plain text, readable back as written, and shareable by several workflows.

```ts
await app.variables.create({
  key: "invoice.cursor",
  value: "2026-08-01",
  workflowIds: [wf.id],                 // who may read and write it
});

// inside the script
const since = (await erp.variables.value("invoice.cursor")) ?? "2026-01-01";
await erp.variables.set("invoice.cursor", newCursor);
```

- **`workflowIds` is the whole access model**, with no split between reading and
  writing: a workflow trusted to read its own checkpoint is trusted to move it.
  An empty list is a variable no run reaches, and every id must be a workflow of
  the same workspace — variables never cross one.
- **Inside a run that list narrows the caller's own authority.** The run's token
  says which workflow is acting, so a script sees only the variables it was
  granted; an ungranted key answers 404, exactly as a missing one does.
- **A run may set a value and nothing else.** Creating, deleting and re-scoping
  are the user's decisions, made from their own session.
- **Last writer wins** — no version check, which is what a checkpoint wants.
  Caps: key ≤ 128 chars matching `[A-Za-z][A-Za-z0-9_.-]*`, value ≤ 16 384
  chars, ≤ 100 workflows per variable.
- `value(key)` answers `undefined` when there is nothing to read — the first
  run's normal case; `get(key)` throws `UnknownWorkflowVariableError`.

Reads work in development mode, writes refuse with `DryRunUnsupportedError`:
the server has no dry run for them, and a rehearsal that quietly moved the real
cursor would make the next real run skip data. `{ dryRun: false }` writes anyway.

## Files — the workspace drive

Documents (a signed PDF, an exported spreadsheet) are not records, and they live
in the drive instead: folders, files, sharing, and a trash that keeps a deletion
for 7 days.

```ts
const folder = await app.files.personalFolder();      // or publicFolder()
const file = await app.files.upload({
  folderId: folder.id,
  name: "bao-cao-thang-8.csv",
  content: csv,                                       // string | Uint8Array | ArrayBuffer | Blob
});

const { files } = await app.files.list({ folderId: folder.id, search: "báo cáo" });
const bytes = await app.files.download(file.id);
await app.files.update(file.id, { name: "bao-cao.csv" });
await app.files.delete(file.id);                      // to the trash

const passages = await app.files.ask(file.id, "Điều khoản thanh toán?", {
  queries: ["hạn thanh toán"],
  limit: 8,
});
```

Four things shape it, and a fifth for questions:

- **`files.ask` answers from one file, not the wiki.** It needs `file:read` and
  the file's own access, nothing on the wiki. The first ask of a file version reads
  and embeds it inside the request (it can take a while; `503` if another run holds
  it past the timeout, `422` if the file cannot be read), every later ask reuses
  the index, and so does attaching that version to a wiki page. Like `askWiki` it
  returns passages, not an answer, and `limit` ≤ 20, `queries` ≤ 4. Asking does not
  put the file in the wiki.

- **The root is not writable.** Listing folders with no parent returns exactly
  two — the caller's personal folder and the workspace's shared `Public` tree
  (which also takes `file:public`) — and everything created lives inside one of
  them, so `folderId`/`parentId` is always required.
- **An upload is three steps**: the row is created, the bytes are PUT to a
  presigned S3 URL that never passes through the ERP, then the upload is
  completed. `upload()` does all three; `startUpload`/`completeUpload` expose
  the halves for a browser that PUTs the bytes itself. The `Content-Type` must
  match what the presign was asked for, so a name with an unknown extension
  uploads as `application/octet-stream` — which stores fine but the wiki will
  not index it.
- **Deleting is trashing.** One trash entry is one *deletion*, so a deleted
  folder appears once and restores with everything it took down.
- **The drive has no server dry run**, and a document is not a record: uploads
  and edits write for real in development mode too. Only the irreversible calls
  refuse there — `purgeFile`/`purgeFolder`/`emptyTrash`.

## Wiki — shared memory, and retrieval over it

One wiki per workspace: pages people and agents write, the sources those pages
cite, and RAG over documents attached to them. Four page types (`entity`,
`concept`, `comparison`, `query`), `[[slug]]` wikilinks, a catalog generated per
request, an append-only log, and a lint pass over the whole thing.

```ts
const page = await app.wiki.createPage({
  title: "Chính sách tồn kho",
  type: "concept",
  summary: "Mức tồn tối thiểu theo nhóm hàng và ai được duyệt vượt mức.",
  body: "Nhóm A giữ 30 ngày. Quy trình nhập xem [[quy-trinh-nhap-kho]].",
  tags: ["kho"],
});
page.slug;                                   // "chinh-sach-ton-kho" — the address
await app.wiki.publishPage(page.slug);       // takes wiki:manage

const attached = await app.wiki.attachFile(page.slug, file.id);
await app.wiki.waitForIndex(attached.id);
const passages = await app.wiki.askWiki("Nhóm A giữ tồn tối thiểu bao nhiêu ngày?", {
  queries: ["safety stock nhóm A"],
  autoRetrieve: true,
});
```

- **A page is addressed by its slug, never its title.** The slug is folded once
  at creation and stays put when the title changes; `wikiSlug(title)` predicts
  it, folding Vietnamese accents rather than dropping them ("Hoá đơn" →
  `hoa-don`). The first page to claim a name keeps the readable slug, so keep
  the slug a create returns.
- **Everything lands as `draft`**, including every edit to a published page.
  Publishing and setting the conventions take `wiki:manage`; reading is the
  floor every role holds, and a mini app's service account (`writer`) reads the
  wiki without writing it.
- **Sources and attachments are different things.** A source is immutable text
  the page cites; an attachment is a drive file copied into the wiki and
  indexed. Attaching hands the document to everyone who may read the page — the
  file's own sharing stops applying at that moment. A `ready` copy is frozen:
  changing the file in the drive changes nothing in the wiki, so a new version
  is `detachFile` then `attachFile` again (attaching it twice is a 409).
- **Each page also has its own ACL.** `workspace` opens it to everyone the
  `wiki` gate lets in; `restricted` limits it to the creator plus grants, and
  excluded members see a 404 rather than a 403. `pageSharing(slug)` reads the
  grants — changing them is done in the ERP app, not the SDK.
- **`askWiki` retrieves across the wiki. It does not write the answer.** It
  returns passages from published pages and their indexed sources, matched by
  meaning and by wording together, then reranked. Each passage carries the source
  to cite and a `link` for reading around the hit (`excerpt`).
  - `autoRetrieve: true` first has the server pick the relevant pages (search
    plus a walk over `[[links]]`) and searches only those. If it finds no page,
    the call returns `[]`; the search does not widen by itself. That page
    selection is not exposed on its own — `autoRetrieve` is the only way in.
  - With no `pages`, it searches everything the caller may read.
  - `pages` limits the search to the pages you name (ids or slugs) — one slug
    asks a single page's sources and body.
  - Rewriting the query and passing extra phrasings as `queries` is the caller's
    job. The skill's retrieval loop is: rewrite, then `autoRetrieve`, then the
    whole wiki, then a broader query.
- `lint()` reports broken links, orphans, contested and stale pages, thin
  provenance and tags outside the taxonomy; `archivePage` retires a page without
  turning what links to it into broken links, which `deletePage` does. Both
  `lint()` and `log()` take `wiki:update` — the log names restricted pages.

## Task board — a member's kanban, shared with Arion

Every member has exactly one board per workspace, and only two parties work on
it: the member and Arion, the copilot. Arion files what it produced as a task —
a markdown report, tags naming the analysis — and hands it back.

```ts
const member = (await app.session(initData)).client;   // a service account has no board
const board = await member.tasks.board();              // created on first call, with taskCounts

const task = await member.tasks.create({
  title: "Hàng chậm luân chuyển — tháng 8/2026",
  description: reportMarkdown,
  status: "review",
  priority: "high",
  dueDate: new Date("2026-09-20T17:00:00+07:00"),
  tags: ["inventory-analysis", { name: "kho", color: "#F59E0B" }],
});
await member.tasks.comment(task.id, "Đã đối chiếu với phiếu xuất kho.");
await member.tasks.setStatus(task.id, "done");
const { tasks } = await member.tasks.list({ status: "review", tag: "kho" });
```

- **Only a member reaches it** — a session or a personal key (`erp_uk_…`). A
  service account key throws `TaskBoardError` before the request, where the
  server would answer 403.
- **Every call is scoped to the caller's own board.** A task on someone else's
  board is `UnknownTaskError`; there is no admin override and no sharing.
- A card is `type: "task"` (default) or `type: "report"`, which carries a
  `TaskReportContent` — pattern, attribution, hypothesis, next steps and 1–10
  dashboard charts. Scouts file these; `list({ type: "report" })` finds them.
- `dueDate` is a `Date` or a full RFC 3339 timestamp and cannot be cleared;
  `metadata` on update replaces the whole object; `actor: { type: "agent", id }`
  signs a task or comment as an agent, unverified.
- The board has no dry run. Edits write for real in development mode;
  `delete` and `deleteComment`, which nothing restores, refuse.

## Permissions at runtime

```ts
await app.can("object:record", "delete");           // boolean, cached
await app.assertPermissions([{ resource: "workflow", action: "read" }]); // throws if missing
const granted = await app.myPermissions();          // raw effective permissions
```

Checks mirror the backend enforcer exactly: deny beats allow, `*` matches any
resource/action, and `manage` does **not** imply other actions. Note that even
with the RBAC gate passed, `object:record` reads are still narrowed by IAM row
scopes and restricted items stay hidden — server-side enforcement is always the
source of truth; the SDK check is a fast preflight.

## Errors

| Error | When |
| --- | --- |
| `MissingPermissionsError` | declared permissions not granted to the key (`.missing` lists them) |
| `ErpApiError` | any non-2xx response (`.status`, `.trace`, `.details`) |
| `SchemaMismatchError` | `assertSchema` found the workspace missing (or retyping) something `schema.json` declares (`.missing`, `.conflicts`; a gap with `archived: true` exists but is archived) |
| `UnknownObjectError` | `app.object(name)` doesn't match any object in the workspace |
| `UnknownFieldError` | a filter/sort/data key doesn't match any field (`.known` lists fields) |
| `RelationValueError` | a relation was written as something other than ≤ 100 record ids (`.field`, `.reason`) |
| `DryRunUnsupportedError` | a delete/restore/link call, `workflow.run()`, a trash purge, `wiki.deletePage()` or deleting a task or comment, while the client is in development mode (`.operation`) |
| `ObjectDefinitionError` | `updateDefinition` with no change, a blank name, or more than 10 groups (`.object`, `.reason`) |
| `FileUploadError` | the bytes never reached storage; the file row is stuck in `uploading` (`.file`, `.status`) |
| `UnknownWikiPageError` | no wiki page under that slug — pages are addressed by slug, not title (`.slug`) |
| `WikiPageError` | a page type or confidence outside the enum, a summary/body/tag list past the cap (`.field`, `.reason`) |
| `UnknownTaskError` | no task under that id on the caller's own board (`.taskId`) |
| `TaskBoardError` | a service account key on the task board, a bare-date `dueDate`, a value outside an enum or past a limit (`.field`, `.reason`) |
| `SqlQueryError` | SQL that is not a single read-only `SELECT` (`.reason`) |
| `UnknownWorkflowError` / `UnknownDashboardError` / `UnknownQueryError` | name or id doesn't match (`.known` lists what does) |
| `UnknownWorkflowVariableError` | no shared variable under that key, or this workflow was not granted it (`.key`) |
| `WorkflowDefinitionError` | unsupported trigger, cron missing its seconds field, code without `main()`, bad env name (`.field`, `.reason`) |
| `WorkflowRunFailedError` | a run ended in `ERROR` (`.run.error` is what the script threw, logs appended) |
| `WorkflowRunTimeoutError` | `waitForRun` gave up; the run itself keeps going (`.run`, `.timeoutMs`) |

## Issuing a key for a mini app

In the ERP, create a service account and key (`POST
/iam/service-accounts/:id/api-keys`), then attach IAM rules granting exactly
the permissions the app declares. The key's workspace membership defines its
tenant; row scopes on `object:record` further narrow what it can read.

Installing through the Mini App module does this for you: the app's service
account joins the workspace as `writer` — never `admin`, since schema changes go
through the `schema.json` review instead.

## Development

```bash
npm install
npm test          # vitest
npm run typecheck
npm run build     # tsup → dist/ (ESM + CJS + d.ts)
```

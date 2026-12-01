# User identity — initData and sessions

A mini app runs on its own API key but still needs to know **who is clicking**. The
app is served at its own subdomain (its own origin) and the ERP shows it in an
iframe pointing there; the ERP host hands it a signed string and the app's server trades it for a verified identity.
User JWTs never reach a mini app.

## Contents

- [Flow](#flow)
- [Frontend](#frontend)
- [Server](#server)
- [Authority models](#authority-models)
- [Feature permissions](#feature-permissions)
- [Host side](#host-side)
- [Local development](#local-development)
- [Security checklist](#security-checklist)

## Flow

```
Host app (logged-in user)
  │ POST /auth/miniapp/init-data { serviceAccountId }   ← the target app's service account
  ▼
initData = "user=%7B…%7D&workspace_id=…&service_account_id=…&auth_date=…&hash=…"
  │ iframe src <app url>/#erpInitData=…, later postMessage replies
  ▼
Mini app frontend → every request to its server with header X-Init-Data
  ▼
Mini app server: app.session(initData)
  → backend checks the HMAC, the 5-minute expiry, that this app's key is asking,
    and that the user is still a workspace member
  → { user, client, expiresIn }
```

- initData grants nothing by itself: only the app holding the matching key can trade
  it, and it expires in 5 minutes.
- Each string names exactly one service account, so other apps reject it.
- There is no refresh token; when a session ends, the frontend asks the host again.

## Frontend

The browser helpers need no API key. The `erp-miniapp init` template has its own
copy in `src/lib/client/init-data.ts` (`readInitDataFromLocation`,
`requestInitData`); elsewhere use the SDK's:

```ts
import { readInitDataFromLocation, receiveInitData, parseInitData } from "erp-sdk";

// A: the host put it in the URL — <app url>/#erpInitData=<encoded> (or ?erpInitData=)
// B: ask the host — it only answers { type: "erp-miniapp:request-init-data" }
//    with { type: "erp-miniapp:init-data", initData }, never pushes unprompted
async function initDataFromHost() {
  if (window.parent === window) throw new Error("Open this app from the ERP"); // no host to ask
  // Listen first, then ask, so the reply can't be missed.
  const reply = receiveInitData({ allowedOrigins: ["https://erp.example.com"], timeoutMs: 10_000 }); // "*" is rejected
  window.parent.postMessage({ type: "erp-miniapp:request-init-data" }, "*"); // no secret in the request
  return reply;
}
const initData = readInitDataFromLocation() ?? (await initDataFromHost());

parseInitData(initData).user?.displayName;   // UNVERIFIED — display only

await fetch("/api/leaves", { headers: { "X-Init-Data": initData } });
```

On a 401, ask the host for a fresh string and retry. The app runs in the host's
iframe, so it asks its parent; the ERP host answers only the iframe it created,
from that app's origin, with `{ type: "erp-miniapp:init-data", initData }`:

```ts
if (window.parent === window) throw new Error("Open this app from the ERP");
const fresh = receiveInitData({ allowedOrigins: ["https://erp.example.com"], timeoutMs: 10_000 });
window.parent.postMessage({ type: "erp-miniapp:request-init-data" }, "*");
const initData = await fresh;
```

Start listening before posting so a fast reply is not missed. Outside the ERP
(`window.parent === window`) there is nobody to ask — fail with a clear message.

## Server

In the Next.js template this is done for you: `withErp` (`src/lib/api/route.ts`)
reads `X-Init-Data`, resolves the user through `src/lib/erp/session.ts` and returns
JSON errors (401 → the frontend fetches fresh initData). The same in Express:

```ts
const sessions = new Map();

async function identify(initData) {
  const cached = sessions.get(initData);
  if (cached && cached.expiresAt > Date.now()) return cached;
  const { user, client, expiresIn } = await app.session(initData);
  const entry = { user, client, expiresAt: Date.now() + Math.max(expiresIn - 60, 60) * 1000 };
  sessions.set(initData, entry);
  return entry;
}

server.use("/api", async (req, res, next) => {
  const initData = req.header("x-init-data");
  if (!initData) return res.status(401).json({ error: "Missing X-Init-Data" });
  try {
    req.erp = await identify(initData);
    next();
  } catch (e) {
    res.status(401).json({ error: e.message });   // the frontend fetches fresh initData
  }
});
```

An expired string makes `session()` throw `ErpApiError` 401; pass it on as a 401. An
in-memory cache per container is fine, including with several instances.

## Authority models

**App authority** (default). Data calls run on the app's client; `session()` only says
who is acting, and the app writes that id into a field:

```ts
const { user } = req.erp;
await leaves.create({ Requester: user.id, Reason: req.body.reason, Status: "pending" });
const mine = await leaves.records().where("Requester", "equals", user.id).fetchAll();
```

Everyone who can open the app gets every feature, whatever their role — like a
Telegram bot. Separating users' data is the app's job: one forgotten `where` leaks it.

**User authority** (opt-in). Every call is bound by that user's IAM and row scope, and
`createdBy` is the real user:

```ts
const { client } = req.erp;
const leavesAsUser = await client.object("Leave Request");
await leavesAsUser.create({ Reason: req.body.reason });   // 403 if the user cannot write
```

Outside the initData flow, `app.asUser(accessToken)` does the same. The two can mix
per endpoint — read as `client` to see only permitted rows, write as `app`.

## Feature permissions

Authority decides *whose data* a call may touch; feature permissions decide *which
screens and actions* a user gets. The verified `user.id` from `session()` is the key
for both options below. **Before implementing, ask the user** which features are
gated, who should hold each, and which option fits — the answer changes the schema,
so it comes before `schema.json` is written.

**A. ERP roles and custom groups.** `app.member(id)` (`GET
/workspaces/current/members/:id`, membership or user id; the app's `writer` key holds
`workspace:member:read`) returns the member with:

- `roles` — the workspace role (`owner`, `admin`, `maintainer`, `writer`, …) followed
  by the active custom IAM groups the user is in directly;
- `permissions` — every `resource:action` that applies, `*` expanded, anything a
  deny covers removed. Object-scoped grants are left out. A non-active member has
  `roles = [role]` and no permissions.

```ts
const memberCache = new Map<string, { at: number; member: WorkspaceMemberDto }>();

async function memberOf(userId: string) {
  const hit = memberCache.get(userId);
  if (hit && Date.now() - hit.at < 60_000) return hit.member;
  const member = await app.member(userId);
  memberCache.set(userId, { at: Date.now(), member });
  return member;
}

function requireGroup(group: string) {
  return async (req, res, next) => {
    const member = await memberOf(req.erp.user.id);
    if (!member.roles.includes(group)) return res.status(403).json({ error: "forbidden" });
    next();
  };
}

app.post("/api/leaves/:id/approve", requireGroup("Trưởng phòng"), approve);
```

Admins manage membership in the ERP; the app just reads it. Group names are display
names — agree them with the user, and keep them in config rather than scattered.

**B. The app's own role table.** Declare an object in `schema.json` — e.g. `App Role`
with `User` (`single_select`, `source: "workspace_users"`) and `Role` (static
options) — and look the caller up in it. Use this when the roles only mean something
inside this app. Decide with the user who may edit the table (an in-app admin screen
gated by itself, or editing the object in the ERP), and seed the first admin.

```ts
const roles = await app.object("App Role");
const row = await roles.records().where("User", "equals", req.erp.user.id).first();
const role = row?.data.Role ?? "viewer";
```

Either way: check on the **server** after `session()`, never trust a role the
frontend sent, and return what the user may do to the frontend only to hide buttons.

## Host side

Only when you also build the page that opens the app — the ERP frontend already
does this. It embeds an iframe whose src is the app's own origin with initData in
the fragment, then answers refresh requests from that frame only:

```ts
import { sendInitDataToFrame } from "erp-sdk";

const { initData } = await hostClient.issueInitData(app.serviceAccountId);
const src = new URL(app.url);
src.hash = "erpInitData=" + encodeURIComponent(initData);
iframe.src = src.toString();

const origin = new URL(app.url).origin;
window.addEventListener("message", async (event) => {
  if (event.source !== iframe.contentWindow || event.origin !== origin) return;
  if (event.data?.type !== "erp-miniapp:request-init-data") return;
  const { initData } = await hostClient.issueInitData(app.serviceAccountId);
  sendInitDataToFrame(iframe.contentWindow!, initData, origin);
});
```

## Local development

Nothing is injected locally, so supply it:

```bash
ERP_BASE_URL=http://localhost:8000 ERP_API_KEY=erp_sk_... PORT=4567 npm start
# POST /auth/miniapp/init-data with the app's serviceAccountId, using a real user token
# open http://localhost:4567/#erpInitData=<urlencoded>
```

## Security checklist

- [ ] No user JWT is received or stored — initData only.
- [ ] The host's reply (`sendInitDataToFrame`) and `receiveInitData` name exact origins;
      the frame's `request-init-data` message carries no secret, so `"*"` is fine there.
      (The template's `requestInitData` deliberately accepts a reply from any origin:
      the string is only a claim until `session()` verifies it on the server.)
- [ ] initData is never logged or sent to analytics.
- [ ] Every authorization decision happens on the server after `session()`.
- [ ] Feature permissions follow the model the user chose (ERP groups or the app's
      role table), with no hard-coded user ids.
- [ ] Under app authority, per-user queries filter on the verified user id.
- [ ] The API key never reaches the browser, output files or logs.

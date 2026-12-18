---
title: "Authorizing AI Agents, Part 2: Wiring It Up"
description: "Part 2 of 2. Securing an MCP server so an AI agent acts as the signed-in user: sign-in with Microsoft Entra, the token checks, the on-behalf-of exchange, and what the backend verifies on every call."
date: 2026-12-18
tags:
  - mcp
  - ai-agents
  - identity
  - oauth
  - entra-id
draft: false
---

In [part 1](blog/authorizing-ai-agents-part-1-the-borrowed-badge) I argued for one rule: an AI agent should never have an identity of its own. It borrows the badge of whoever is working with it, and the backend decides what that person may do.

That post had no code. This one is the plumbing, and the plumbing is where the security actually lives: a rule the backend doesn't enforce is only a suggestion. It follows the same five hops as the "Following the badge" list over there, adds a sixth for the record that gets written at the end, and for each one shows what I actually had to build.

The running example is the same one: an HR team's employee records, Maya, who may only edit her own department, and one request, updating the home address on record 1042.

I'll use Microsoft Entra as the login system, because that's the one I've done this with. The shape is the same with any OAuth provider.

> A quick heads-up before we start. Login systems and the MCP specification are both moving fast. Everything here about how they behave was last checked on 18 December 2026, and some of it will be out of date by the time you read it. The code is written for this post to show the idea. It isn't a library, so read it, don't paste it.

## Words used in this post

A few terms come up again and again. Here they are once, in plain words.

| Word | What it means here |
|---|---|
| **Access token** | A signed note the login system hands out. Ours are JWTs: anyone can read one, and nobody can change one without breaking the signature. |
| **Claim** | One field inside a token, such as `aud` or `oid`. |
| `aud` (audience) | Who the token is addressed to. |
| `iss` (issuer) | Who signed it. |
| `scp` (scope) | What the signed-in person allowed this app to do. |
| `oid` and `tid` | The person's permanent ID, and the organisation (the tenant) they belong to. |
| `azp` | Which app the token was issued to. |
| **Client ID** | The login system's name for an app. |
| **PKCE** | A way for an app that holds no secret to prove that whoever finishes a sign-in is the one who started it. |

## The cast

Here is the whole system in one picture. Clients on the left never touch the backend. Everything they do goes through the MCP server, and the MCP server can't touch the database.

![Three kinds of client call the MCP server with token A; the MCP server talks to the login system for sign-in and the token swap, and calls the backend API with token B; the backend is the only writer to the database](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/01-architecture.svg)

Three things need to exist before any token moves.

- **The MCP server** gets its own app registration in the login system. It exposes one permission, which I'll call `Records.Edit`.
- **The backend API** gets a second, separate registration, with its own `Records.Edit`.
- **The first registration is allowed to ask for the second one's permission.** That is what makes the token swap possible later.

Both permissions are **delegated**, the "only for the signed-in person" kind from part 1. Neither registration defines an application permission. If one existed, some future shortcut would find it.

![An agent app calls the MCP server, which calls the backend API; the MCP server and the backend each have their own registration in the login system, each exposing one delegated permission and no app roles](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/02-the-cast.svg)

## The whole trip on one page

Before the details, here is every step from "no token at all" to "one change saved", in order. It is a sequence diagram: each column is one participant, time runs downwards, solid arrows are requests and dashed arrows are answers. (Part 1 has a gentler one, if these are new to you.)

![A sequence diagram of the full request lifecycle in 21 steps across the MCP client, the MCP server, Microsoft Entra and the backend API, in five phases: discover, register, sign in, token, and call a tool](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/03-request-lifecycle.svg)

It looks like a lot, so here is how it breaks down:

- **Steps 1 to 12 happen once**, when Maya connects. They end with the client holding token A.
- **Steps 13 to 21 happen on every tool call.** This is the part that matters most, and it's where token A becomes token B.

The rest of this post walks down the diagram. Each section says which steps it covers.

## Hop 1: signing in, and where it got stuck

*Steps 1 to 12.*

An MCP client signs a user in by following a fixed routine. It calls the server with no token, gets a `401` that points at a metadata document, and takes it from there.

When I first wired this up, the routine got stuck in four ways, at three of its steps.

![The five steps an MCP client follows to sign in, with notes on the three steps where the login system did not do what the client expected](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/04-where-it-got-stuck.svg)

| The client expected | The login system | What I saw |
|---|---|---|
| To register itself on the fly | Had no endpoint for that | The client never got a client ID |
| To send a `resource` parameter naming the MCP server | Rejected it, because it didn't match the scope | Error `AADSTS9010010` |
| To send a short scope name | Wanted the long form, `api://<app-id>/Records.Edit` | The request was refused |
| To be a public client with no secret | Treated my registration as confidential and wanted a secret | The token exchange was refused |

### Check this first: it may already be solved for you

A lot has changed since then, so before you build anything, look at what exists today.

- **The MCP specification moved.** The [current version](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) (28 July 2026) deprecates on-the-fly registration. Clients now identify themselves with a small document they host at a URL, called a Client ID Metadata Document.
- **Entra now accepts those documents**, in [public preview](https://learn.microsoft.com/en-us/entra/agent-id/client-id-metadata-documents). Microsoft's page lists the clients it has tested, and says the preview isn't recommended for production yet.
- **The `resource` problem has a configuration answer.** Microsoft's [guide](https://learn.microsoft.com/en-us/entra/agent-id/secure-mcp-server-with-entra-id) has you set the registration's ID to the MCP server's own URL, so the parameter the client sends matches what Entra expects.

If that route works for your clients, take it and skip the next section. I haven't run it in production myself. What follows is what you build when your login system and your clients don't agree yet, and that situation will keep coming back with other providers and other protocol versions.

## The bridge

The idea is small. **The MCP server pretends to be the login system**, just enough for the client's routine to work. It publishes a metadata document that names itself, and offers three endpoints that pass everything on to Microsoft. Microsoft still shows the sign-in page and still issues every token.

![The MCP client talks to a bridge on the MCP server; the bridge answers register itself with the one client ID, forwards authorize to Microsoft after dropping resource and fixing the scope, and forwards token after adding the secret](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/05-the-bridge.svg)

First, the metadata document:

```js
// Served at /.well-known/oauth-authorization-server
const metadata = {
  issuer: PUBLIC_ORIGIN, // this server, not Microsoft
  registration_endpoint: `${PUBLIC_ORIGIN}/register`,
  authorization_endpoint: `${PUBLIC_ORIGIN}/authorize`,
  token_endpoint: `${PUBLIC_ORIGIN}/token`,
  jwks_uri: MICROSOFT_KEYS_URL, // the tokens are still Microsoft's
  response_types_supported: ["code"],
  code_challenge_methods_supported: ["S256"],
  token_endpoint_auth_methods_supported: ["none"],
};
```

That first line cost me the most time. I had put Microsoft there, which felt honest, since Microsoft issues the tokens. But clients read `issuer` as "this is who you talk to". They went straight to Microsoft to register, found nothing, and never touched my bridge. It took me four commits with the same message, over two days, to see it.

**`/register`** gives every caller the one client ID I registered by hand:

```js
app.post("/register", express.json(), (req, res) => {
  const uris = req.body?.redirect_uris;
  const known = Array.isArray(uris) && uris.length > 0 && uris.every((u) => ALLOWED_REDIRECTS.has(u));
  if (!known) return res.status(400).json({ error: "invalid_redirect_uri" });

  res.status(201).json({
    client_id: CLIENT_ID,
    token_endpoint_auth_method: "none",
    redirect_uris: uris,
  });
});
```

**`/authorize`** fixes the two parameters Microsoft didn't like and sends the browser on:

```js
app.get("/authorize", (req, res) => {
  const params = new URL(req.url, PUBLIC_ORIGIN).searchParams; // the raw query, so a repeated parameter stays visible
  if (!acceptable(params, "authorize")) return res.status(400).json({ error: "invalid_request" });

  params.delete("resource");
  params.set("scope", longForm(params.get("scope"))); // Records.Edit -> api://<app-id>/Records.Edit
  res.redirect(`${MICROSOFT_AUTHORIZE_URL}?${params}`);
});
```

**`/token`** does the same clean-up, adds the secret, and hands Microsoft's answer back untouched:

```js
app.post("/token", express.text({ type: "application/x-www-form-urlencoded" }), async (req, res) => {
  const body = new URLSearchParams(typeof req.body === "string" ? req.body : ""); // the raw body, for the same reason
  if (!acceptable(body, "token")) return res.status(400).json({ error: "invalid_request" });

  body.delete("resource");
  if (body.has("scope")) body.set("scope", longForm(body.get("scope")));
  body.set("client_secret", CLIENT_SECRET); // added here, never taken from the caller

  const answer = await fetch(MICROSOFT_TOKEN_URL, {
    method: "POST",
    body,
    redirect: "error",
    signal: AbortSignal.timeout(15_000),
  });
  res.status(answer.status).type("application/json").send(await answer.text());
});
```

### What the bridge refuses

A registration endpoint that hands the same client ID to anyone who asks sounds alarming, and it would be, without the `acceptable` check above. That check is where the safety lives:

- **Redirects must be on an exact list.** Not a pattern, not "any localhost port". A sign-in can only ever finish at a URL I typed in myself.
- **PKCE with `S256`, or nothing.** That is what protects a client that holds no secret.
- **One permission only**, plus the standard sign-in scopes. Nobody gets to ask for more.
- **No unknown parameters and no repeated ones.** Anything I didn't expect is a refusal, not something to pass along.
- **A secret sent by the caller is refused.** The only secret in the conversation is the one the server adds itself.

## Hop 2: the MCP server checks the token

*Steps 13 and 14.*

Now a call arrives with **token A**. Before doing anything, the MCP server asks four questions of it.

![Token A shown as a card with its fields, and the four checks the MCP server makes: is it addressed to me, is it from our login system, is it for a signed-in person, and which person](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/06-checking-token-a.svg)

```js
const claims = await verifyJwt(token, {
  algorithms: ["RS256"],
  audience: CLIENT_ID, // addressed to this server
  issuer: TENANT_ISSUER, // from our login system
});

const scopes = typeof claims.scp === "string" ? claims.scp.split(" ") : [];
if (!scopes.includes("Records.Edit")) throw new Unauthorized(); // roles don't count
if (!claims.oid || claims.tid !== TENANT_ID) throw new Unauthorized();
```

The line worth slowing down for is the one about `scp`. In Entra's tokens, a permission granted **for a signed-in person** shows up in a field called `scp`. A permission granted **to an app on its own** shows up in a different field, `roles`. An early version of mine merged the two lists and checked the result, which quietly meant "a person, or just an app, either is fine".

That is the master key from part 1, let back in through one line of code. Check `scp`, and only `scp`.

## Hop 3: the swap

*Steps 15 and 16.*

The MCP server now trades token A for **token B**. It is one HTTP request:

```js
async function tokenForBackend(tokenA) {
  const answer = await fetch(MICROSOFT_TOKEN_URL, {
    method: "POST",
    body: new URLSearchParams({
      grant_type: "urn:ietf:params:oauth:grant-type:jwt-bearer",
      requested_token_use: "on_behalf_of",
      client_id: CLIENT_ID,
      client_secret: CLIENT_SECRET,
      assertion: tokenA,
      scope: BACKEND_SCOPE, // api://<backend-app-id>/Records.Edit
    }),
    redirect: "error",
    signal: AbortSignal.timeout(15_000),
  });
  if (!answer.ok) throw new Error("Sign-in needed again");
  return (await answer.json()).access_token; // token B
}
```

![The MCP server sends token A and its own secret to Microsoft Entra and gets back token B, which is addressed to the backend, still names Maya, and records that it was issued to the MCP server](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/07-the-swap-up-close.svg)

Token B is addressed to the backend, still carries Maya's permanent ID, and has one more useful field: it records **which app asked for it**. The backend will use that in a moment.

Two practical notes:

- **Someone has to approve this once.** The login system won't let the MCP server ask for the backend's permission until an administrator has consented. My first attempt was rejected because the account I used didn't have the rights to give that consent, and the error wasn't obvious about it.
- **I do the swap on every call.** It costs a round trip. Keeping token B per user until it expires is the obvious improvement if that round trip starts to matter.

## Hop 4: the backend checks again

*Steps 17 and 18.*

The backend behaves as if the MCP server had checked nothing. It validates the signature, the issuer, the audience and the expiry in the usual way, and then asks its own four questions:

```csharp
options.MapInboundClaims = false; // keep the short claim names
options.Events = new JwtBearerEvents
{
    OnTokenValidated = context =>
    {
        var p = context.Principal!;
        var ok =
            p.FindFirst("tid")?.Value == tenantId                // our tenant
            && !string.IsNullOrEmpty(p.FindFirst("oid")?.Value)  // a real person
            && p.FindFirst("azp")?.Value == mcpServerAppId       // came through our MCP server
            && (p.FindFirst("scp")?.Value.Split(' ').Contains("Records.Edit") ?? false);

        if (!ok) context.Fail("Delegated token required");
        return Task.CompletedTask;
    },
};
```

These are the first three rungs of the ladder in part 1: is the token real, did it come through our MCP server, is it a person and not just an app.

Every failure gives the same answer and the same message. Someone poking at the API learns that their token wasn't accepted, and nothing about which check it failed.

## Hop 5: from a token to a person

*Still step 18.*

The last hop turns a valid token into one of *your* users.

There is one small table. Each row links a permanent ID from the login system to a user in your own system, and says whether their access is on. The lookup uses the tenant ID and the person's ID together, and nothing else:

```csharp
var row = await db.AgentUsers
    .SingleOrDefaultAsync(u => u.TenantId == tid && u.ObjectId == oid);

if (row is null || !row.Enabled) return Forbid(); // a valid token, and still no
```

Three things about this table matter more than the code:

- **Nothing on this path ever adds a row.** A valid token from someone with no row gets a refusal, every time. Rows are added by a person, on an admin screen.
- **E-mail is used exactly once.** When an administrator gives someone access, the server looks up that person's permanent ID from their e-mail and stores the ID. After that, e-mail is never consulted again.
- **`401` and `403` mean different things, so keep them apart.** `401` says "I don't accept this token". `403` says "I know exactly who you are, and the answer is no".

![A decision flow: a token that is not valid or not meant for us gets a 401, a valid token whose ID has no access gets a 403, and a valid token with access goes on to the record checks](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/08-401-or-403.svg)

After this come the checks that depend on your own system: may this user touch this record, right now. Those are yours to write, and they run on every call too.

## Hop 6: leaving a trail

*Step 21.*

Part 1 said to write one line per call. Here is what goes in that line, and what is deliberately kept out.

For every call, the backend writes one **activity row**:

- **Who:** the user's ID in your own system, and how they signed in.
- **What:** the action, and the IDs of the records it touched.
- **How it ended:** the status code, and a plain outcome such as ok, refused, denied or error. For a refusal, which check said no.
- **Which fields:** the *names* of the fields that were changed or refused.
- **How long it took.**

The MCP server helps by sending three labels with each call:

```js
const labels = {
  "X-Agent-Client": clientName, // which app, from the MCP handshake
  "X-Agent-Session": sha256(sessionId).slice(0, 16), // a short hash, never the ID itself
  "X-Agent-Tool-Call": toolCallId, // the client's own ID for this call
};
```

![The MCP server adds three labels to each call and the backend knows who, what and how it ended; together they become one activity row, which answers three questions: who changed this, why did it stop, and was it the agent or a person](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/09-activity-row.svg)

Three rules make this table safe to keep and useful to read:

- **Names, never values.** The row says the address on record 1042 was changed. It doesn't say what to. No request bodies, no responses, no tokens. A log that many people can read shouldn't turn into a second copy of your data.
- **Write it after the reply has gone out.** The caller never waits for the log, and a failed write to the log never fails the call.
- **Labels are labels.** The backend stores those three headers only if they have the expected shape, and never uses them to decide access. They come from a client, so they can be wrong.

With that one table you can answer the questions people actually ask: who changed this, why the agent stopped (count the refusals by check), and whether a change was made by the agent alone or for a person.

One thing it can't tell you is cost. MCP carries no usage numbers, so what a session cost has to come from the client's own telemetry, matched to these rows by that tool-call ID where the client provides one.

## What if the badge changes halfway through?

A reader asked this after part 1, and it deserved a better answer than the post gave: if the person signs out, or their access changes, in the middle of a task, what happens to the badge the agent is still holding?

There are two cases, and the design handles them differently.

- **Their access changes.** The backend catches it on the next call, because hops 4 and 5 run on every call and not once at sign-in. A task is a series of calls, so it stops there.
- **They sign out.** This one is weaker. Signing out doesn't cancel tokens that were already issued. The badge stays valid until it expires, and a client that also holds a refresh token can use it to fetch a new badge. In Entra, an ordinary sign-out [leaves those refresh tokens alive](https://learn.microsoft.com/en-us/entra/identity-platform/refresh-tokens). They end when the person's sessions are revoked.

That leaves two gaps, and the second has two halves. I haven't built either fix, so take these as what I'd add, not as something tested.

**The call already in flight.** A call checks access and then writes, a moment later. If access changes in between, that one write still lands. Every system that checks before it acts has this window, with or without an agent. To close it, do the permission check inside the same database transaction as the write, or put the condition in the write itself, so the update only succeeds if the person still has access at that instant. It goes in the one place where changes are saved, not in every function.

**The token that outlives a sign-out.** Add a revocation check at the start of every call, before any change is made. A small store such as Redis holds one entry per person with the time they signed out, and the backend refuses any token issued before it:

```csharp
var signedOutAt = await redis.StringGetAsync($"signed-out:{tid}:{oid}");

if (signedOutAt.HasValue && tokenIssuedAt <= (long)signedOutAt)
    return Unauthorized(); // issued before the sign-out, so no longer good
```

Something has to write that entry: your own sign-out endpoint, the login system's logout notice, or an administrator switching the person off. Give each entry the same lifetime as a token and the list cleans itself.

That list only stops badges that already exist. A badge fetched with a refresh token *after* the sign-out is newer than the entry, so it passes. To stop those, the session itself has to be revoked at the login system, which is an administrator's action in Entra. The other route covers both halves: the login system's own **continuous access evaluation**, where it tells your API about revocations so you don't keep the list yourself.

## Two bugs worth stealing

Later on, the backend had to accept tokens from two different issuers. Both bugs came from that, and I'd rather you read about them than find them.

**Both handlers ran on every call.** I had listed two token handlers on the API, so the framework tried each token with both. Every token is wrong for one of them, and that one failed loudly: 72 stack traces in the log in 20 minutes, all for calls that had worked.

The fix was to peek at the token's issuer *before* verifying anything, only to choose which handler gets it. The chosen handler then verifies everything, and a token that fails is never offered to the other one.

![Before: every token went to both handlers and one always failed loudly. After: a peek at the issuer chooses one handler, and that handler checks everything](blog/diagrams/authorizing-ai-agents-part-2-wiring-it-up/10-one-handler-not-two.svg)

**The chooser crashed on garbage.** That peek has to parse a token nobody has verified yet. One malformed token made the parser throw, the framework didn't catch it, and an anonymous request with a junk header got a `500` when it should have got a `401`.

The fix was to catch everything in the chooser and fall back to the default handler, which refuses the token properly. The lesson I took from it: test your sign-in with rubbish, not only with tokens that are wrong in tidy ways.

## What I'd check before copying this

- **Every client shares one registration.** The login system's own logs can't tell one MCP client from another. The newer metadata-document route fixes that.
- **The server holds a secret.** It needs one for the bridge's token call and for the swap. Guard it like any other credential, and keep it out of the repository.
- **Access by e-mail domain is only checked when access is given.** If you allow guests from certain domains, removing a domain later doesn't remove the people already let in.
- **A sign-out doesn't cancel a token.** A badge already issued works until it expires, and a client holding a refresh token can fetch another, until you add a revocation check and revoke the session.
- **Vendor behaviour has a date on it.** The preview status and the specification version above were last checked in December 2026. The error codes are from when I built this.

## The short version

- **Two registrations, one delegated permission each, no app permissions.**
- **Look for the native sign-in route first.** Build a bridge only if your clients and your login system still disagree.
- **If you build the bridge, the refusals are the design.** Exact redirects, PKCE only, one permission, no caller-supplied secret.
- **Check `scp`, never `roles`**, at the MCP server and again at the backend.
- **Swap the token, and let the backend check which app asked.**
- **Map people by permanent ID, add nobody automatically, and keep `401` and `403` apart.**
- **Write one row per call, after the reply, with names and never values.**

---

This post has a lot of moving parts, and some of them will age badly. If something here is wrong or out of date, if you'd have built it differently, or if a step didn't make sense, tell me in the comments, or through the links at the bottom of the page. Corrections are welcome, and so are better ideas.

## Further reading

- [Part 1: The Borrowed Badge](blog/authorizing-ai-agents-part-1-the-borrowed-badge). The idea behind all of this, with no code.
- [MCP authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization). The sign-in routine an MCP client follows, and what a server must check.
- [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices). Token passthrough and the confused deputy problem.
- [The on-behalf-of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow) (Microsoft identity platform). The swap, parameter by parameter.
- [Access token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference) (Microsoft identity platform). What `scp`, `roles`, `azp`, `oid` and `tid` mean.
- [Secure an MCP server with Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/agent-id/secure-mcp-server-with-entra-id). Microsoft's current guide, and the route to try before building a bridge.
- [Client ID Metadata Documents in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/agent-id/client-id-metadata-documents). The preview that replaces on-the-fly registration.

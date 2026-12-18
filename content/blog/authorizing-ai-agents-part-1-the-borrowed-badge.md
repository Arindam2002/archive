---
title: "Authorizing AI Agents, Part 1: The Borrowed Badge"
description: "Part 1 of 2. A security pattern for AI agents: how to let an agent change things in a real system through MCP without giving it an identity of its own, so every change still has a person's name on it."
date: 2026-11-27
tags:
  - mcp
  - ai-agents
  - identity
  - oauth
  - security
draft: false
---

Here is the problem. A company keeps its employee records in one HR system: addresses, bank details, job titles, who reports to whom. A few hundred of those records need a small correction every week, and each one is a request that somebody on the HR team opens, checks and fixes by hand. You'd like an AI agent to take that work off their hands.

Three things make it harder than it sounds:

- **A wrong change costs something real.** A bank detail decides where a salary lands.
- **Not everyone on the team may edit everything.** Maya looks after the engineering department. She can't edit records in finance.
- **Somebody will always ask who did it.** When a bank detail changes, "the system changed it" isn't an answer.

> [!example] The one request we'll follow all the way through
> An engineer has moved house. Maya asks the agent to **update the home address on record 1042**, that engineer's record.
>
> Every section below comes back to this request, so keep it in mind.

Giving an agent tools is the easy part now. With the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) you wrap a few operations as tools, and any agent can call them. The hard question turns up the next morning, the first time a value looks wrong: **who did that?**

That sounds like a question for an audit. It is a security question first. If you can't say who an agent was acting for, you also can't limit what it does to what that person is allowed to do.

This post is about one rule that keeps that question answerable. The agent is free in *how* it works. It is never free in *whose name* it works.

> A quick heads-up before we start. This is part 1 of 2: the idea, without the plumbing. There's no code here, only pictures. [Part 2](blog/authorizing-ai-agents-part-2-wiring-it-up) goes through the build itself, with code, for anyone who wants to wire this up.

## The tempting shortcut: a master key

The quickest way to connect an agent to a system is to give it a **service account**. One username, one password, stored on the server that runs the tools. Every tool call goes to the backend with that one login.

The first thing I built in this space was close to that: a handful of generic query tools over a database, all on one shared connection. It worked on day one, which is exactly why it's tempting.

![Three people ask the same agent for changes, the agent uses one service account, and the backend's log shows every change made by the same service account](blog/diagrams/authorizing-ai-agents-part-1-the-borrowed-badge/01-master-key.svg)

Shared like this, one login standing in for everybody, a service account is a master key. And a master key has three problems:

- **Every change is signed by the same nobody.** The log says "agent-service" a thousand times. It can't tell you who asked.
- **The agent can do whatever the key can do, whoever is asking.** A new joiner and an admin get the same power, because the backend only ever sees the key.
- **You can't take it away from one person.** Access is all or nothing. The only switch you have turns the agent off for everyone.

## The rule: the agent wears your badge

So here is the rule. **The agent never has an identity of its own.** Whoever is working with it signs in first, and from then on the agent acts as that person, with that person's rights and nothing more.

Think of a visitor badge with your name printed on it. The agent wears your badge while it works for you. Doors that open for you open for it. Doors that don't, don't. And every door it walks through writes your name in the logbook.

![Maya signs in and the agent carries her badge, so the backend's log shows the change was made by Maya through the agent](blog/diagrams/authorizing-ai-agents-part-1-the-borrowed-badge/02-borrowed-badge.svg)

Identity systems have names for these two ideas, and they are worth knowing:

- An **application permission** says "this app may do this, to everything, with nobody signed in." That's the master key.
- A **delegated permission** says "this app may do this, but only for the person who is signed in, and only what that person could do anyway." That's the badge.

With a delegated permission, what the agent can do is the overlap of two things: what the app was granted, and what the person is allowed.

![Two overlapping circles, one for what the app may do and one for what Maya may do, with the overlap labelled as what the agent can do for Maya](blog/diagrams/authorizing-ai-agents-part-1-the-borrowed-badge/03-overlap.svg)

Maya can't edit finance's records herself, so the agent working for Maya can't either. Nobody has to write that rule for the agent. It falls out of the badge.

## Following the badge, hop by hop

A badge is only useful if it reaches the place that checks it. Here is the trip, start to finish.

1. **Maya signs in** from her agent app, using the company's normal login. She gets back a **token**, a signed note that says "this is Maya", addressed to the MCP server. Call it token A.
2. **The agent calls a tool**: "update the address on record 1042". Maya's token goes along with the call.
3. **The MCP server checks the token.** Is it signed by the login system? Is it addressed to me? Does it name a real person?
4. **The MCP server swaps it.** It goes back to the login system and trades token A for a second one, token B. The new token still says "this is Maya", but it's addressed to the backend. This step is called an **on-behalf-of** exchange.
5. **The backend gets a token that was made for it**, with Maya's name on it, and decides what Maya may do.

![Maya's agent sends a token addressed to the MCP server, the MCP server swaps it at the login system for a token addressed to the backend, and both tokens name Maya](blog/diagrams/authorizing-ai-agents-part-1-the-borrowed-badge/04-token-swap.svg)

### The same trip, the way engineers draw it

That picture shows who talks to whom. It doesn't show the *order*, and with tokens the order is the whole story. For that, engineers use a **sequence diagram**. They look busy, but there are only three things to read:

- **Each column is one participant.** The dotted line under it is that participant's time, running downwards.
- **A solid arrow is a request. A dashed arrow is the answer coming back.**
- **The numbers on the left are the order.** A box sitting on a line is work that participant does by itself.

![A sequence diagram with four columns, Maya's agent app, the MCP server, the login system and the backend: Maya signs in and gets token A, the app calls a tool with token A, the MCP server checks it and swaps it for token B, calls the backend with token B, the backend runs its checks and writes one log line, and the result travels back](blog/diagrams/authorizing-ai-agents-part-1-the-borrowed-badge/05-the-trip-in-sequence.svg)

Read it from top to bottom and two things stand out that the simpler picture can't show. No arrow ever carries token A to the backend. And the backend's checks (step 8) happen before any result starts its way back.

Why swap the token instead of passing the first one along? A token is like a ticket that is valid at one counter only. If the MCP server forwarded Maya's ticket, the backend would have to accept tickets that were never issued for it, and it could no longer tell which app in the middle it was dealing with. The MCP specification is blunt about this: a server [must not pass through](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices#token-passthrough) the token it received.

Two things follow from this setup, and I like both:

- **The MCP server holds no database password.** It has nothing to act with on its own. It can only carry somebody's badge to the backend.
- **A confused agent is a limited agent.** If the model gets tricked by something it read, the most it can do is what Maya could do, through the handful of operations the backend offers.

## Meet the bouncer: five questions on every call

Engineers split this topic into two words that sound alike. **Authentication** is working out who is calling. **Authorization** is deciding what that caller may do. The token swap was authentication. This section is authorization, and it belongs to the backend, which plays the bouncer at the door.

The backend is where the rule is actually enforced, because the backend is the only part that can't be talked out of it. A model can skip an instruction. It can't skip a check that runs on the server.

For every single call, the backend asks the same questions in the same order. The first "no" ends the call.

![A ladder of five checks the backend runs on every call: is the token real, did it come through our MCP server, is it a person and not an app, has this person been given access, may this person change this record now, ending in doing the change and writing one line in the log](blog/diagrams/authorizing-ai-agents-part-1-the-borrowed-badge/06-backend-checks.svg)

A few details here took me longer to get right than the picture suggests:

- **Match people on an ID that never changes, not on e-mail.** E-mail addresses get reused and renamed. The login system gives every person a permanent ID. Look up that.
- **Never create a user from a token.** A valid token from your company's login proves someone works there. It doesn't mean they should be using the agent. Access is something another person gives them, on purpose.
- **Check again on every call.** Don't decide once at sign-in and remember it. If someone's access is removed at 10:02, their agent should stop at 10:02.
- **Write one line per call.** Who, through which app, which record, what happened. Write it for refusals too, because the "no" answers are how you learn what the agent keeps trying. [Part 2](blog/authorizing-ai-agents-part-2-wiring-it-up) shows what goes in that line, and what is kept out of it.

## The agent on the night shift

Sooner or later you'll want the agent to work alone. A nightly check finds forty records with a postcode in the wrong format, and it would be nice if the fix didn't wait for a person to ask.

Now there is no badge to borrow, and the master key starts looking attractive again. Don't reach for it. **Give the agent its own named login, the way you'd set up a new colleague.**

![A scheduled agent with its own named login goes through the same backend checks as a person, with three rules of its own: its own name in the log, it can never undo a change, and it steps back when a person takes over](blog/diagrams/authorizing-ai-agents-part-1-the-borrowed-badge/07-agent-alone.svg)

Yes, that is a service account again. The difference is that it's one named identity for one job, with narrow rights, and nobody else acts through it.

That login goes through the same sign-in and the same checks as everyone else. It shows up in the log under its own name, so you can always tell "the agent did this alone" from "the agent did this for Maya". Its access can be removed like any other user's.

And it should get *less* than a person, not more. In the system I worked on, the lone agent can never undo a change, because undoing is a judgement call and that stays with people. If a person picks up the same record, the agent steps back and leaves a note about what it didn't finish.

## Plot twist: this is just IAM

None of this is new. Cloud platforms have worked this way for years, under the name IAM (identity and access management). The only new part is that the caller is an agent.

| In this post | In cloud IAM |
|---|---|
| Maya, or the lone agent's own login | A **principal**: a user, or a service identity for a workload |
| Giving someone access on purpose | A **role assignment** |
| The token swap | Trading one credential for a **short-lived** one that only works at one target |
| The backend's questions on every call | **Policy evaluation** on every request |
| One line per call | The **audit log** |
| The master key | A shared, long-lived key with admin rights, the thing every cloud security guide tells you to get rid of |

One difference is worth keeping in mind. In the cloud, a workload that takes on a role usually gets everything that role allows. Here the agent gets less: only the overlap between what the app was granted and what the person may do.

So if your team already knows how to think about IAM, you don't need a new way to think about agents. Treat the agent as one more caller, and hold it to the rules you already hold your services to.

## What a badge can't do

It would be easy to oversell this, so here are the limits.

- **It records who asked. It doesn't prove they looked.** Maya's name on a change means the agent was working for Maya. It doesn't mean Maya read every value before it was saved.
- **It doesn't make the agent right.** Identity decides who may change a record. Whether the change is *correct* is a separate problem with its own checks, and a post of its own.
- **It's more work up front.** Login systems and MCP clients don't agree on everything out of the box, and you end up building a small bridge between them. That bridge is what [part 2](blog/authorizing-ai-agents-part-2-wiring-it-up) is about.

## The whole thing in five lines

- **Don't give an agent a master key.** A shared service account makes every change anonymous and every user an admin.
- **Let it borrow a badge.** The agent acts as the signed-in person, with the overlap of what the app may do and what that person may do.
- **Swap tokens, don't forward them.** Each hop gets a token addressed to it, and every token still names the person.
- **Enforce it in the backend, on every call.** Instructions to a model make it efficient. Only server checks make it safe.
- **An agent that works alone is a user too.** Give it a name, the same checks, and fewer rights than a person.

---

So, who changed the address on record 1042? Maya did, through the agent, and the log says so. That one answer is what the whole design is for.

If I got something wrong here, if there's more that should be said, or if any part of this left you confused, tell me in the comments, or through the links at the bottom of the page. I'd rather be corrected than stay wrong.

## Further reading

- [Part 2: Wiring It Up](blog/authorizing-ai-agents-part-2-wiring-it-up). The build itself, with code: sign-in, the token checks, the swap, and what the backend verifies.
- [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices). Token passthrough, the confused deputy problem, and why each server should only accept tokens issued for it.
- [MCP authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization). How MCP clients find the login system and get a token.
- [Permissions and consent overview](https://learn.microsoft.com/en-us/entra/identity-platform/permissions-consent-overview) (Microsoft identity platform). Delegated and application permissions, explained by one login system.
- [The on-behalf-of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow) (Microsoft identity platform). The token swap from this post, step by step.
- [OAuth 2.0 Token Exchange, RFC 8693](https://www.rfc-editor.org/rfc/rfc8693). The vendor-neutral standard for trading one token for another.

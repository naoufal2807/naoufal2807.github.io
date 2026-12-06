---
title: "Why I design agents around per-user permissions first"
---

Most agent demos skip a question that becomes unavoidable the moment the system touches real data: what is *this* agent, acting on behalf of *this* user, actually allowed to see?

It's easy to miss in a prototype. A single service account connects the agent to the database, the API, the warehouse — and everything works, because everything is visible. The problem only shows up in production, when two users with different access levels start asking the same agent to do work on their behalf.

I ran into this directly on a multi-agent framework I built at Intelcia, using LangChain, a Neo4j knowledge graph, and BigQuery. Early versions queried BigQuery through one shared service identity. It worked for a demo. It would not have worked for anything real: a user without access to a given dataset could still get an agent to surface it, simply by asking.

The fix wasn't an LLM-side guardrail — asking the model to "please don't share data the user can't see" is not a control, it's a suggestion. The fix was structural: the agent authenticates and queries using *each user's own Google credentials*. If the user can't query a table directly, the agent can't either. The access boundary lives where it already lived before the agent existed, and the agent inherits it rather than bypassing it.

I carried the same principle into a later project at Effyis: an internal platform where LLM agents extract, map, and validate fields in financial and banking documents. There, I added a per-user agent authorization layer — each agent is restricted to the specific actions its user is permitted to take, and anything outside that scope is blocked before it executes, not after.

The pattern in both cases is the same: decide what the agent is allowed to touch by asking what *the person behind it* is allowed to touch, not by asking what's convenient to wire up. It's less exciting to build than the retrieval pipeline or the prompt chain. It's also the part that decides whether the system survives contact with a real client.

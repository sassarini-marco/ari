---
title: Manifesto
lang: en
permalink: /en/
alt: /
---

# ARI

<p class="name"><b>A</b>ttested, <b>R</b>evocable, <b>I</b>nvariant-bound</p>

<p class="lede">A small file that lets software agents reuse what already exists instead of writing it again.</p>

Building software has never been this cheap. You describe what you want and an agent writes it in an afternoon. What has not become cheaper is **knowing whether the result can be trusted**.

The parts that decide whether an application is safe are the ones an agent most often gets slightly wrong: who can sign in, who can read which record, where the keys live, how a payment is confirmed. They are also the parts the person asking for them is **least able to check**. A login that works in the demo and leaks in production looks exactly like one that holds.

## We keep rebuilding the same things

Generating code is now easier than looking for it. So every project gets its own session handling, its own permission checks, its own HTTP client with its own retry bug. **Thousands of near copies**, none of them maintained, none of them known to anyone else. When a flaw turns up in one of them, fixing it **fixes nothing else**. When an algorithm reaches the end of its safe life, nobody can say where it is still in use.

## And we pay for it every time

A stronger model comes out every few weeks, and each one invites us to generate the same code again and to prove once more that it is correct. That proof is paid for in tokens, and tokens are paid for in **electricity, water and chips**. They feel free to the person spending them. Somebody else pays.

Abundance has always had to answer to the resources behind it. Spending them to rebuild what already exists, and to check it again project after project, is **the easiest kind of waste to stop**.

## What ARI is

ARI is a manifest that sits next to a component and describes it for the agents that might use it. It says what the component does, **where it may be extended**, **what must never be touched**, which guarantees have to keep holding after it is integrated, and which tests show that they do. It names who maintains it, until when, and who to contact when something breaks.

With that file an agent can **search before it generates**. If something suitable exists, the agent uses it under a clear contract and only has to verify the code it wrote around it. The expensive work of checking a component is **done once** and shared by everyone who reuses it.

## Three properties

**Attested.** Publishers describe their components and never vouch for them. Trust comes from registries that test a component and sign what they found, bound to the exact bytes of its manifest.

**Revocable.** Every component has an owner, a support period and a contact. When it has to be withdrawn, everyone who uses it can be told at once and pointed to the fix.

**Invariant-bound.** Integration is a contract. The agent customises only at the declared edges and leaves the core alone, and the tests show whether it did.

## "But my requirements are different"

Often they are settings, and the component takes configuration. Sometimes they sit at the edges, and the component offers a hook or an adapter for exactly that. Sometimes the core really is different, and then the answer is another component for the same capability, or a new one that the next person can reuse. And sometimes the different requirement is a check someone would rather skip. ARI **puts that conflict in plain sight** instead of letting it slip through.

So the rule stays simple:

> Look first, then write only what is really missing.

## What we promise

The format, reading the registry and the verdicts themselves stay **free and open**, with logs anyone can reproduce. Anyone can run another registry. Nobody pays for a verdict, only for the work of reaching one, and **the people who certify are kept apart from the people who sell**. Once there is a community around it, the certification rules move to a neutral foundation. The licence **will not change** after people depend on it.

We will not claim to be saving the climate. If we ever publish figures on computation avoided, we will also publish **how we counted**.

## Where we are

This is draft 0.1 and everything in it is open for discussion. Read the [specification](SPEC.md), look at the [JSON Schema](schema/ari.schema.json) and an [example manifest](examples/session-core.ari.yaml), or join in on [GitHub](https://github.com/sassarini-marco/ari).

# ARI — Attested, Revocable, Invariant-bound

A machine-readable manifest for the software components AI agents build on: any library, module or component an agent incorporates into a project. Critical components (authentication, authorization, secrets, cryptography, data access control, payments, audit, or anything handling sensitive data) are held to stricter rules.

## Why

AI agents have made building software cheap, not dependable. The parts that decide whether an application is safe are the ones agents most often get subtly wrong and their users can least check. ARI tackles five problems:

- **Weak foundations.** Agents wire core functions in ways that work in a demo and leak in production. ARI makes every integration a contract (**Invariant-bound**): extension points, guarantees that must keep holding, parts that must not be touched, and tests that prove it.
- **No basis for trust.** Agents cannot judge reputation and can be manipulated by what they read. In ARI publishers only declare; registries attest with signed evidence (**Attested**), everything is pinned by digest, and no field holds instructions for agents.
- **Code without a lifecycle.** Generated code has no maintainer, no support period and no record of where it runs. ARI components name all of these, so they can be withdrawn and replaced for everyone at once (**Revocable**), including when cryptographic algorithms reach end of life.
- **Fragmentation.** Every project regenerates the same critical functions. A shared capability vocabulary lets agents find what already exists, and a component that is attested, revocable and invariant-bound is cheaper to reuse than to rewrite.
- **Waste.** A more capable model arrives every few weeks, and each one tempts teams to generate the same code again and prove it correct again. Every token has an energy and climate cost. With ARI a component is built and verified once, its evidence is shared, and every reuse verifies only the new code around it: the safe path is also the one that spends the least computation.

Human-computer interaction made computers usable by people. ARI aims to make software dependable for agents to build on. The full rationale is in section 1 of the [specification](SPEC.md).

**Status:** draft 0.1, open for comments.

## Contents

- [Manifesto](MANIFESTO.md): why ARI exists, in plain words.
- [Specification](SPEC.md) (`SPEC.md`).
- [JSON Schema](schema/ari.schema.json) (`schema/ari.schema.json`, draft 2020-12) for validating manifests.
- [Example manifest](examples/session-core.ari.yaml) (`examples/session-core.ari.yaml`) for a fictional session component. Its digests and URIs are placeholders.

## Validate a manifest

```sh
pip install check-jsonschema
check-jsonschema --schemafile schema/ari.schema.json examples/session-core.ari.yaml
```

## Principles in one line each

- The manifest declares; the registry attests. Publishers never certify themselves.
- Structured fields, no instructions in prose: agents read this file.
- Everything is pinned by digest.
- Signatures are crypto-agile: classical and post-quantum side by side.
- No dependency on any single code host.

## Contributing

Changes to the specification go through public proposals (issues labelled `rfc`). New capability identifiers use the `x-` prefix until accepted.

## Licence

Specification text: CC BY 4.0. Schema and tooling: Apache-2.0.

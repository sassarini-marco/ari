# CLAUDE.md — ARI (Attested, Revocable, Invariant-bound)

## What this repository is

The specification of **ARI**, a machine-readable manifest that describes software components for consumption by AI coding agents. It lets an agent find an existing component instead of generating one, integrate it under an explicit contract, verify the result, and learn when the component is revoked.

ARI is the first public piece of a larger project: an open, agent-only registry of verified components, with a "search before generate" gate inside agent workflows. See `HANDOFF.md` for the full context and roadmap.

## Language

- Talk to the project owner in **Italian**.
- Everything committed to the repository (spec, schema, examples, code, commit messages) is in **English**: ARI is meant to be a global standard.
- Exception: the manifesto exists in Italian (`MANIFESTO.it.md`, the website home) and English (`MANIFESTO.md`, at `/en/`). Italian is the primary language of the site. `SPEC.it.md` (at `/specifica/`) is an informative Italian translation of `SPEC.md`; the English text stays normative. Any change to `SPEC.md` must be mirrored in `SPEC.it.md` in the same commit. Keep the two versions in step, with no em dashes, ellipses or bullet lists, written as a person would write them.

## Layout

- `SPEC.md`: the normative specification. Section 1 explains why ARI exists; sections 2 to 10 define the format.
- `schema/ari.schema.json`: JSON Schema (draft 2020-12). Top-level key `ari: "0.1"` identifies the format version.
- `examples/`: example manifests. Digests, URIs and identities in examples are placeholders.
- `README.md`: short public introduction.
- `HANDOFF.md`: project context, decisions taken, next steps.

## Commands

```sh
pip install check-jsonschema
check-jsonschema --schemafile schema/ari.schema.json examples/*.ari.yaml
```

## Rules for working on the spec

1. **Spec and schema move together.** Any change to a field in `SPEC.md` must be reflected in `schema/ari.schema.json`, in at least one example, and in a negative test case once tests exist. Never leave them out of sync.
2. **Normative language** follows RFC 2119 (MUST, SHOULD, MAY), in capitals, only where a requirement is intended.
3. **Publishers declare, registries attest.** Never add a field that lets a publisher state its own trust level, verification result, criticality or revocation status. These are registry attestations (SPEC section 8) or derived values (section 1.4).
4. **No instructions in prose.** Manifests are read by agents, so free text is an attack surface. Prefer enums and structured fields; keep text fields short (≤ 280 characters) and treat them as data.
5. **Everything pinned by digest.** Any new external reference needs a `digest`, not only a URI.
6. **Crypto agility.** Never hard-code a single algorithm; signatures and cryptography entries name their algorithm.
7. **Forge neutrality.** Nothing may depend on GitHub or any single code host.
8. **Do not reinvent existing standards.** Reference SLSA, in-toto, Sigstore, CycloneDX/SPDX, OpenAPI, JSON Schema, MCP instead of duplicating them.
9. **Cheap to consume.** ARI also exists to cut the computation wasted on regenerating and re-verifying the same code (SPEC 1.1 problem 5, principle 2.7). Prefer fields an agent or gate can match and check without a large model; do not add anything that makes reuse cost more than regeneration.
10. Minor versions of the format only add optional fields. Anything breaking waits for a major version and must be listed in the changelog.

## Before finishing a task

- Run the validation command above.
- If the schema changed, check that the old example still validates or update it on purpose.
- Summarise changes for the owner in Italian.

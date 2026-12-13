# ARI

Attested, Revocable, Invariant-bound.

ARI is a manifest format for the software components AI agents build on. A small file next to the code tells an agent what the component does, where it can be extended, what must not be touched and how to check that the integration worked. With it, an agent can look for something that already exists before writing it again.

The full argument is in the [manifesto](MANIFESTO.md), also [in Italian](MANIFESTO.it.md), which is the home of the [website](https://sassarini-marco.github.io/ari/). The short version: agents have made writing code cheap, not trustworthy. Every project now regenerates the same login, the same permission checks, the same HTTP client, each with its own bugs and nobody looking after it. Every regeneration and every new round of checks costs tokens, and tokens cost energy. ARI lets the expensive work of verifying a component happen once and be shared by everyone who reuses it.

## How it works

Publishers describe, registries attest. A manifest never says how trustworthy its component is. Trust levels, test results and revocations come from registries as signed attestations bound to the manifest's digest.

Everything that matters is a structured field. Agents read these files, so free text is kept short and treated as data, never as instructions. Every external reference is pinned by digest. Signatures name their algorithm, and critical components carry a classical and a post-quantum one side by side. Nothing depends on a particular code host.

Components that handle authentication, secrets, cryptography, payments or personal data count as critical and must meet stricter rules. Criticality is derived from what the manifest declares, so a publisher cannot lower its own risk class.

## What is here

The [specification](SPEC.md) defines the format, and an [Italian translation](SPEC.it.md) is available. [`schema/ari.schema.json`](schema/ari.schema.json) is the JSON Schema (draft 2020-12) that manifests are validated against, and [`examples/session-core.ari.yaml`](examples/session-core.ari.yaml) shows a fictional session component. Its digests and URIs are placeholders.

To validate a manifest:

```sh
pip install check-jsonschema
check-jsonschema --schemafile schema/ari.schema.json examples/session-core.ari.yaml
```

## Status

Draft 0.1. Fields and semantics can still change, and comments are welcome. Changes to the specification go through public proposals, opened as issues labelled `rfc`. New capability identifiers use the `x-` prefix until they are accepted.

## Licence

The specification text is under CC BY 4.0, the schema and tooling under Apache-2.0.

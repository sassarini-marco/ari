# ARI Specification

<p class="name"><b>A</b>ttested, <b>R</b>evocable, <b>I</b>nvariant-bound</p>

Version 0.1, draft. This is a request for comments, and fields and their meaning can still change before 1.0. The text is meant to be published under CC BY 4.0, the schema and tooling under Apache-2.0.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be read as described in RFC 2119.

An [Italian translation](SPEC.it.md) is available. This English text is the normative one.

## 1. Why ARI exists

### 1.1 The problem

AI agents have made building software cheap. They have not made it dependable. Anyone can now get a working application out of an afternoon, but the parts that decide whether it is safe are the ones an agent is most likely to get subtly wrong: who can sign in, who can see which data, how secrets and keys are handled, how payments are verified. They are also the parts its user is **least able to check**. Five problems follow.

**Weak foundations.** When an agent writes or wires core functions itself, the result often works in a demo and fails in the real world. Data is left readable by anyone, a secret ends up in the code, a permission check is skipped on one path. People without security experience cannot see these flaws, and experienced developers cannot review everything their agents produce. The defect is rarely in a well-known library. It is in how the agent put the pieces together.

**No basis for trust.** An agent cannot judge reputation. Package ecosystems keep excellent, abandoned and malicious code side by side, and nothing in a typical package tells an agent which is which. On top of that, anything an agent reads can carry hidden instructions meant to steer it, and scanning alone does not reliably catch them. Today an agent either trusts blindly or regenerates everything.

**Code without a lifecycle.** Generated code has no maintainer, no support period and no record of where it runs. When a vulnerability is found, or a cryptographic algorithm reaches the end of its safe life, as quantum-vulnerable public-key algorithms now are scheduled to, nobody knows which applications are affected. Each project deals with it alone, late or never. An application that is safe today can also become unsafe after the next prompt, and nothing notices.

**Fragmentation.** Generating is easier than finding and evaluating, so every project ends up with its own version of the same critical function. Thousands of slightly different implementations, each with its own bugs. Fixing one fixes nothing else.

**Waste.** Every regeneration is paid for in computation. More capable models arrive every few weeks, and each one invites teams to generate the same functions again and to prove once more, project by project, that they are correct. Abundance has to stay proportionate to the resources behind it. Tokens are cheap for the person spending them, but the energy, water and hardware behind large models have a real climate and material cost, and rebuilding and re-verifying what already exists is **the most avoidable part of that cost**.

These problems are sharpest in critical functions, where a mistake exposes data or money, but they do not stop there. Any component an agent brings into a project can be fragile, of unknown origin, unmaintained or regenerated for the thousandth time: an HTTP client, a date library, a PDF exporter, a user-interface widget.

Two more burdens sit on top. Product-security regulation asks makers to know their dependencies, keep a vulnerability contact and support their products for a stated period, which few small makers can manage alone. And the people who maintain the components everyone depends on are rarely rewarded for it.

### 1.2 What ARI does about it

ARI is a manifest format. It does not run code and does not host packages. It gives every component a machine-readable description that turns these problems into **properties that can be checked**. The name lists the three of them.

| Problem | ARI property | How the manifest delivers it |
|---|---|---|
| No basis for trust | **Attested** | The publisher only declares. Trust levels, verification evidence and revocation status are issued by a registry as signed attestations bound to the manifest's digest. Everything is pinned by digest, signatures are crypto-agile, and no field holds instructions for agents to follow. |
| Code without a lifecycle | **Revocable** | Every component names its maintainers, support period, vulnerability contact, dependencies (SBOM) and the cryptography it uses. A registry can therefore withdraw it, tell every user and point to the fix or the replacement. |
| Weak foundations | **Invariant-bound** | Integration is a contract. Declared extension points are the only place to customise, invariants state guarantees that must keep holding, forbidden modifications protect the core, and verification tests prove the result. An agent does not need to understand the component, only to honour the contract. |
| Fragmentation and waste | consequence | A shared capability vocabulary lets an agent ask whether something already exists before generating it. A component that is attested, revocable and invariant-bound is cheaper and safer to reuse than to rewrite, so reuse follows. It is built and verified once, its evidence is shared as attestations, and every project that reuses it verifies only the new code around it. |

The other burdens shrink along the way. The information regulators ask for is already there in a standard form, and because integrations can be traced, the most used components can be found and their maintainers rewarded.

Reuse is also a matter of proportion. Making a component dependable through analysis, adversarial testing and audit is expensive. Under ARI that cost is **paid once** and spread over every project that reuses the component, while generating and re-checking the same code in each project multiplies it. The point of use stays cheap as well. Capabilities come from a fixed vocabulary and manifests are structured, so finding a candidate is a lookup rather than a long model conversation, and a verified component does not need verifying again when a newer model arrives. The aim is that **the safest path for an agent is also the one that spends the least computation**.

### 1.3 What a manifest describes

An ARI manifest describes a reusable **software component**: a library, a module, a client for an external service, a user-interface component, or any other unit of code an agent might bring into a project. It lets an **AI agent** do four things. Find the component when it needs that capability, instead of generating new code. Integrate it correctly without understanding it the way a human would. Check afterwards that the integration did not break the component's guarantees. Learn when the component has been revoked or superseded, and what to do next.

The manifest is written for machines. Humans read it to review it.

### 1.4 Every component, stricter rules for critical ones

ARI applies to any component. The format is the same for all of them. What changes is how much a registry asks for before trusting one.

A component is **critical** when at least one of its `capabilities` belongs to a critical domain (`auth`, `authz`, `secrets`, `crypto`, `payments`, `audit`, or the capabilities `data.access-control` and `data.encryption-at-rest`), or when its `security.dataCategories` include `credentials`, `personal`, `financial`, `health` or `biometric`.

Criticality is **derived** from these fields by registries and gates. The publisher never declares it, so a component cannot lower its own risk class. A publisher that understates its capabilities or data categories to escape the stricter rules MUST be treated as having published a false manifest.

For critical components, registries:

1. MUST require `provenance` with at least one classical and one post-quantum signature;
2. MUST require `integration.verification.requiredAfterIntegration` to be `true`;
3. MUST require at least one invariant with severity `must`;
4. SHOULD require a `threatModel`;
5. SHOULD let users set a minimum trust level for critical components separately from the rest.

For other components these stay recommendations. Every component, critical or not, still needs **at least one invariant**. Even a simple utility can state a guarantee, such as "performs no network or file access".

ARI starts from critical components because that is where mistakes cost most and where trust matters first. The format itself is not limited to them.

### 1.5 Non-goals

ARI is not a package manager. Installation goes through existing ecosystems such as npm, PyPI and Maven. It is not a protocol for agents to talk to each other or to call tools at run time either: it describes code an agent *incorporates*, not services it *invokes*.

A manifest does not make a component trustworthy. Only verification and attestation do. ARI also says nothing about how a component is built inside, only what it declares and guarantees at its boundary.

ARI does not certify environmental claims. If a registry publishes estimates of computation or emissions avoided through reuse, those are registry data and MUST state their method.

### 1.6 The name

ARI stands for Attested, Revocable, Invariant-bound. Human-computer interaction made computers usable by people. ARI aims to make software dependable for agents to build on.

## 2. Design principles

### 2.1 Publishers declare, registries attest

A manifest says what a component is and what it needs. It never says how far the component can be trusted. Trust levels, verification results, penetration-test evidence and revocation status are issued by the registry as separate signed **attestations** bound to the manifest's digest (section 8). A publisher cannot certify itself.

### 2.2 Structure over prose

Agents read this file, so free text is an attack surface for prompt injection. Every behaviour that matters is expressed as a **structured field**. Text fields are short and are data only. Consumers, agents and tools alike, MUST NOT follow instructions contained in any text field. Registries SHOULD reject manifests whose text fields contain imperative instructions aimed at agents.

### 2.3 Everything pinned by content

Source revisions, artifacts, specifications, SBOMs and attestations are referenced by **cryptographic digest**, not only by URL. A URL can move. A digest cannot lie.

### 2.4 Cryptographic agility

Signatures are a list, and each one names its algorithm. A manifest can carry **classical and post-quantum signatures side by side**, and algorithms can be replaced without changing the format. The cryptography a component *uses* is declared too (section 5.8).

### 2.5 Forge neutrality

Nothing in the format depends on a particular code host. Repositories are plain URIs, and identities are verifiable from any provider, for example through Sigstore OIDC.

### 2.6 Locked core, open edges

A component declares what an agent may change, its **extension points**, and what it must never change, its **invariants** and **forbidden modifications**. Customisation happens only at the edges.

### 2.7 Proportionate computation

Finding, checking and integrating a component SHOULD cost far less computation than generating it. Fields are structured, short and drawn from controlled vocabularies, so that registries and gates can match and check them without a large model, and so that **verification done once can be reused** rather than repeated.

## 3. File

The file is called `ari.yaml`, or `ari.json`, and sits at the root of the component's source tree, or at the root of each package in a monorepo. It is encoded in UTF-8. YAML MUST stay within the JSON-compatible subset, with no anchors, tags or custom types.

The file MUST validate against `schema/ari.schema.json` for the version declared in `ari`. Top-level keys that begin with `x-` are extensions, and consumers that do not understand them MUST ignore them.

## 4. Top-level structure

| Field | Required | Purpose |
|---|---|---|
| `ari` | yes | Version of this specification (`"0.1"`). |
| `id` | yes | Global identifier `namespace/name`. The namespace is a DNS name the publisher proves control of. |
| `version` | yes | Semantic version of the component. |
| `summary` | yes | One-line description, at most 280 characters. Data only. |
| `capabilities` | yes | What the component provides, from the capability vocabulary (section 6). |
| `source` | yes | Where the code comes from, pinned by revision and digest. |
| `provenance` | no* | Build attestations and signatures. |
| `runtime` | yes | Languages, versions and platforms supported. |
| `interface` | yes | What the component exposes and how it is configured. |
| `integration` | yes | How an agent must install, extend and verify it. |
| `security` | yes | Permissions, data handled, cryptography used, disclosure contact. |
| `dependencies` | yes | SBOM and direct dependencies. |
| `maintenance` | yes | Maintainers, support period, compatibility policy, deprecation. |

\* Registries require `provenance` for any trust level above 0.

## 5. Field reference

### 5.1 `id` and `version`

`id` MUST match `namespace/name` in lowercase, for example `example.dev/session-core`. `version` MUST be a valid SemVer 2.0 string. A published `id@version` is **immutable**: any change needs a new version.

### 5.2 `capabilities`

A list of entries `{ id, coverage }`.

| Field | Meaning |
|---|---|
| `id` | A capability from the vocabulary in section 6, or one starting with `x-` for experimental capabilities. |
| `coverage` | `full` if the component provides the whole capability, otherwise `partial`. |

Registries use capabilities to answer the agent's question **"does something already exist for this?"** before any code is generated.

### 5.3 `source`

| Field | Meaning |
|---|---|
| `repository` | URI of the source repository, on any host. |
| `revision` | Full commit hash, 40 or 64 hex characters. |
| `artifacts` | Distributable artifacts, each with `name`, `uri`, `digest` and `mediaType`. |
| `license` | SPDX licence expression. |

### 5.4 `provenance`

| Field | Meaning |
|---|---|
| `slsaBuildLevel` | SLSA build level claimed, from 0 to 3. The registry verifies it, and the claim alone grants nothing. |
| `attestations` | List of `{ type, uri, digest }`, for example SLSA provenance or in-toto. |
| `signatures` | List of `{ algorithm, family, uri, identity }`, where `family` is `classical` or `post-quantum`. |

Publishers SHOULD provide at least one post-quantum signature, such as ML-DSA or SLH-DSA, alongside a classical one.

### 5.5 `runtime`

| Field | Meaning |
|---|---|
| `languages` | List of `{ name, versions }` with version ranges. |
| `platforms` | For example `linux`, `macos`, `windows`, `browser`, `edge`. |

### 5.6 `interface`

| Field | Meaning |
|---|---|
| `exports` | What the component exposes, as `{ name, kind }`. `kind` is `function`, `class`, `module`, `http-endpoint`, `cli` or `event`. |
| `specs` | Machine-readable interface definitions `{ format, uri, digest }`: OpenAPI, JSON Schema, TypeScript declarations, Protobuf, WIT. |
| `configuration.schema` | URI and digest of a JSON Schema for the configuration. |
| `configuration.secrets` | List of `{ name, rotation }`. `rotation: true` means the secret can be rotated without downtime. |

Secrets MUST be supplied through the environment or a secret store, **never written in code**.

### 5.7 `integration`

This section is **the contract** between the component and the agent integrating it.

| Field | Meaning |
|---|---|
| `install` | Entries `{ ecosystem, package, version }` for npm, PyPI, Maven, Cargo, Go, NuGet or OCI. |
| `extensionPoints` | The only places where behaviour may be customised, as `{ name, kind, contract }`. `kind` is `hook`, `adapter`, `policy` or `config`, and `contract` points to the interface definition the extension must satisfy. |
| `invariants` | Guarantees that MUST hold after integration, as `{ id, rule, severity, check }`. `rule` is a short statement of at most 200 characters, treated as data. `severity` is `must` or `should`. `check` says how the invariant is verified, as `{ kind, ref }` with `kind` set to `test`, `static` or `runtime`. |
| `forbiddenModifications` | Paths or symbols the integrating project MUST NOT modify, wrap or monkey-patch. |
| `verification.tests` | Integration tests the **consuming project** must pass, as `{ id, command, timeoutSeconds }`. |
| `verification.requiredAfterIntegration` | If `true`, an integration is not complete until all tests pass. |

**Agent obligations.** An agent integrating a component that declares this section:

1. MUST install the exact version and verify artifact digests;
2. MUST customise behaviour only through the declared `extensionPoints`;
3. MUST NOT modify anything listed in `forbiddenModifications`;
4. MUST run `verification.tests` and report the outcome to the registry when the user has enabled outcome reporting;
5. MUST treat a failing `must` invariant as a failed integration, and roll back or stop.

### 5.8 `security`

| Field | Meaning |
|---|---|
| `permissions.network.egress` | Hostnames the component contacts. |
| `permissions.filesystem` | Entries `{ path, access }`. |
| `permissions.environment` | Names of the environment variables it reads. |
| `permissions.spawnsProcesses` | Boolean. |
| `dataCategories` | Data the component processes: `credentials`, `personal`, `financial`, `health`, `biometric`, `telemetry` or `none`. |
| `cryptography` | Cryptographic inventory, one entry per use, as `{ purpose, algorithm, quantumSafe, agile }`. |
| `threatModel` | Optional `{ uri, digest }`. |
| `vulnerabilityDisclosure` | `{ contact, policy }`. |

Anything not declared under `permissions` is assumed **not to be needed**, and sandboxes and gates MAY enforce this.

In `cryptography`, `quantumSafe` says whether the algorithm is considered resistant to known quantum attacks, and `agile` whether it can be replaced by configuration without code changes. Gates use this inventory to flag algorithms scheduled for deprecation.

`vulnerabilityDisclosure` is required, because a component nobody can reach **cannot be revoked responsibly**.

### 5.9 `dependencies`

| Field | Meaning |
|---|---|
| `sbom` | `{ format, uri, digest }`, with `format` set to `cyclonedx` or `spdx`. |
| `direct` | Direct dependencies, as `{ ecosystem, name, version, digest }`. |

### 5.10 `maintenance`

| Field | Meaning |
|---|---|
| `maintainers` | `{ name, contact, identity }`, where `identity` is a verifiable signing identity. |
| `supportUntil` | Date until which security fixes are guaranteed. |
| `compatibility` | `semver-strict`, `semver` or `none`. |
| `deprecated` | Optional `{ since, replacement, reason }`. |

The disclosure contact, the support period and the SBOM are information that product-security regulation, such as the EU Cyber Resilience Act, asks manufacturers to keep. Declaring them here **helps users document compliance**. It does not by itself make anyone compliant.

## 6. Capability vocabulary (v0.1)

Capability identifiers have the form `domain.capability`. The vocabulary is open: it covers any kind of component and grows through the public RFC process. Version 0.1 defines the critical domains in full and a first set of general ones.

### 6.1 Critical domains

Components with any of these capabilities are **critical** (section 1.4).

| Capability | Meaning |
|---|---|
| `auth.identity` | User sign-up, sign-in, credential storage |
| `auth.session` | Session creation, validation, expiry, revocation |
| `auth.mfa` | Multi-factor authentication |
| `auth.oauth-client` | Delegated login with external identity providers |
| `authz.policy` | Authorization decisions (roles, attributes, relations) |
| `secrets.store` | Storage and retrieval of application secrets |
| `crypto.aead` | Authenticated symmetric encryption |
| `crypto.signature` | Digital signatures |
| `crypto.kem` | Key establishment and key encapsulation |
| `crypto.hash` | Hashing and password hashing |
| `data.access-control` | Row-level and record-level access rules on stored data |
| `data.encryption-at-rest` | Encryption of stored data |
| `payments.checkout` | Payment collection flows |
| `payments.webhook-verification` | Verification of payment provider callbacks |
| `audit.log` | Tamper-evident audit logging |

### 6.2 General domains (initial set)

| Capability | Meaning |
|---|---|
| `net.http-client` | Outgoing HTTP requests, retries, timeouts |
| `data.validation` | Validation of input against schemas or rules |
| `data.serialization` | Encoding and decoding (JSON, CSV, Protobuf and others) |
| `storage.files` | Reading and writing files or object storage |
| `messaging.email` | Sending email |
| `messaging.queue` | Producing and consuming queue messages |
| `observability.logging` | Structured application logging |
| `time.datetime` | Dates, times, time zones and calendars |
| `docs.pdf` | Generating or reading PDF documents |
| `ui.component` | Reusable user-interface components |

New entries are added through the public RFC process, and until they are accepted they use the `x-` prefix. A new domain is classified as critical or general when it is accepted.

## 7. Example

See [`examples/session-core.ari.yaml`](examples/session-core.ari.yaml).

## 8. What the manifest does not contain

Some information is issued **by registries, never by publishers**, as signed attestations whose subject is the SHA-256 digest of the canonical JSON form of the manifest.

| Attestation | Content |
|---|---|
| Trust level | 0 published and signed, 1 automated analysis passed, 2 adversarial testing passed with no reproducible exploit, 3 independent audit and guaranteed maintenance. |
| Verification evidence | Analysis reports, exploit reproductions, audit reports. |
| Revocation status | Whether the component is revoked, and why. |
| Integration outcomes | Statistics on how integrations went. |

The attestation format will be defined in a companion specification.

## 9. Versioning of this specification

`ari` follows `MAJOR.MINOR`. Minor versions only add optional fields, while major versions may break compatibility. Consumers MUST reject manifests with an unknown major version.

## 10. Open questions

1. Namespace verification: DNS only, or code-host identities as well?
2. Should `capabilities` allow declaring explicit *non*-capabilities, so that agents do not assume more than is provided?
3. Canonical JSON form for digests. JCS (RFC 8785) is the current candidate.
4. How should invariants be expressed so that their checks are portable across languages?
5. The minimum signature policy for each trust level, and when to require post-quantum signatures only.

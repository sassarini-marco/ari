# ARI — Attested, Revocable, Invariant-bound: Specification

**Version:** 0.1 (draft)
**Status:** Request for comments. Fields and semantics may change before 1.0.
**Suggested licence:** text under CC BY 4.0, schema and tooling under Apache-2.0.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be read as described in RFC 2119.

---

## 1. Why ARI exists

### 1.1 The problem

AI agents have made building software cheap. They have not made it dependable. Anyone can now produce a working application in an afternoon, but the parts that decide whether it is safe (who can sign in, who can see which data, how secrets and keys are handled, how payments are verified) are exactly the parts an agent is most likely to get subtly wrong, and the parts its user is least able to check. Five problems follow.

**1. Weak foundations.**
When an agent writes or wires core functions itself, the result often works in a demo and fails in the real world: data left readable by anyone, secrets committed to the code, a permission check skipped on one path. People without security expertise cannot see these flaws. Experienced developers cannot review everything their agents produce. The defect is rarely in a well-known library; it is in how the agent assembled and configured it.

**2. No basis for trust.**
An agent cannot judge reputation. Package ecosystems mix excellent, abandoned and malicious code side by side, and nothing in a typical package tells an agent which is which. Worse, anything an agent reads can carry hidden instructions meant to manipulate it, and scanning alone does not reliably catch them. Today an agent either trusts blindly or regenerates everything.

**3. Code without a lifecycle.**
Generated code has no maintainer, no support period and no record of where it is used. When a vulnerability is found, or a cryptographic algorithm reaches the end of its safe life (as quantum-vulnerable public-key algorithms are now scheduled to), nobody knows which applications are affected. Each project fixes the problem alone, late, or never. An application that is safe today can also become unsafe after the next prompt, and nothing notices.

**4. Fragmentation.**
Because generating is easier than finding and evaluating, every project ends up with its own version of the same critical function. Thousands of slightly different implementations, each with its own bugs. Fixing one fixes nothing else.

**5. Waste.**
Every regeneration is paid for in computation. More capable models now arrive every few weeks, and each one invites teams to generate the same functions again and to prove, once more and project by project, that they are correct. Abundance has to stay proportionate to the resources behind it: tokens are cheap for the person spending them, but the energy, water and hardware behind large models have a real climate and material cost. Spending them to rebuild and re-verify what already exists is the most avoidable part of that cost.

These problems are sharpest in critical functions, where a mistake exposes data or money, but they are not limited to them. Any component an agent incorporates (an HTTP client, a date library, a PDF exporter, a user-interface widget) can be fragile, of unknown origin, left without a maintainer, or regenerated for the thousandth time.

Two further burdens grow on top of these: product-security regulation asks makers to know their dependencies, keep a vulnerability contact and support their products for a stated period, which few small makers can do alone; and the people who maintain the components everyone depends on are rarely rewarded for that work.

### 1.2 What ARI does about it

ARI is a manifest format. It does not run code or host packages. It gives every component a machine-readable description that turns these problems into checkable properties. The name lists the three properties:

| Problem | ARI property | How the manifest delivers it |
|---|---|---|
| No basis for trust | **Attested** | The publisher only *declares*. Trust levels, verification evidence and revocation status are issued by a registry as signed attestations bound to the manifest's digest. Everything is pinned by digest, signatures are crypto-agile, and no field contains instructions for agents to follow. |
| Code without a lifecycle | **Revocable** | Every component names its maintainers, support period, vulnerability contact, dependencies (SBOM) and the cryptography it uses. A registry can therefore withdraw it, tell every user, and point to the fix or the replacement. |
| Weak foundations | **Invariant-bound** | Integration is a contract: declared extension points are the only place to customise, invariants state guarantees that must keep holding, forbidden modifications protect the core, and verification tests prove the result. An agent does not need to understand the component; it needs to honour the contract. |
| Fragmentation and waste | *consequence* | A shared capability vocabulary lets an agent ask "does this already exist?" before generating. A component that is attested, revocable and invariant-bound is cheaper and safer to reuse than to rewrite, so reuse follows. It is built and verified once, its evidence is shared as attestations, and every project that reuses it verifies only the new code around it. |

The regulatory and sustainability burdens shrink as a side effect: the information regulators ask for is already in a standard form, and because integrations are traceable, the most-used components can be identified and their maintainers rewarded.

Reuse is also a matter of proportion. Making a component dependable (analysis, adversarial testing, audit) is expensive, but under ARI that cost is paid once and spread over every project that reuses the component, while generating and re-checking the same code in each project multiplies it. The format keeps the point of use cheap too: capabilities come from a fixed vocabulary and manifests are structured, so finding a candidate is a lookup rather than a long model conversation, and a verified component does not need to be verified again when a newer model arrives. The aim is that the safest path for an agent is also the one that spends the least computation.

### 1.3 What a manifest describes

An ARI manifest describes a reusable **software component** (a library, a module, a client for an external service, a user-interface component, or any other unit of code an agent might incorporate into a project) so that an **AI agent** can:

1. find it when it needs that capability, instead of generating new code;
2. integrate it correctly without understanding it the way a human would;
3. verify, after integrating it, that it did not break the component's guarantees;
4. learn when it has been revoked or superseded, and what to do next.

The manifest is written for machines. Humans read it only to review it.

### 1.4 Every component, stricter rules for critical ones

ARI applies to any component. The format is the same for all of them; what changes is how much a registry demands before trusting one.

A component is **critical** when either of these holds:

- at least one of its `capabilities` belongs to a critical domain: `auth`, `authz`, `secrets`, `crypto`, `payments`, `audit`, or the capabilities `data.access-control` and `data.encryption-at-rest`;
- its `security.dataCategories` include `credentials`, `personal`, `financial`, `health` or `biometric`.

Criticality is **derived** from these fields by registries and gates. It is never declared by the publisher, so a component cannot lower its own risk class. A publisher that understates its capabilities or data categories to avoid the stricter rules MUST be treated as having published a false manifest.

For critical components, registries:

- MUST require `provenance` with at least one classical and one post-quantum signature;
- MUST require `integration.verification.requiredAfterIntegration` to be `true`;
- MUST require at least one invariant with severity `must`;
- SHOULD require a `threatModel`;
- SHOULD let users set a minimum trust level for critical components separately from the rest.

For other components these remain recommended, not required. Every component, critical or not, still needs at least one invariant: even a simple utility can state a guarantee, such as "performs no network or file access".

ARI starts from critical components because that is where mistakes cost most and where trust matters first, not because the format is limited to them.

### 1.5 Non-goals

- ARI is not a package manager. Installation goes through existing ecosystems (npm, PyPI, Maven and others).
- ARI is not a protocol for agents to talk to each other or to call tools at run time. It describes code that an agent *incorporates*, not services it *invokes*.
- A manifest does not make a component trustworthy. Only verification and attestation do.
- ARI does not prescribe how a component is built internally, only what it declares and guarantees at its boundary.
- ARI does not certify environmental claims. If a registry publishes estimates of computation or emissions avoided through reuse, those are registry data and MUST state their method.

### 1.6 The name

ARI stands for **Attested, Revocable, Invariant-bound**. Human-computer interaction made computers usable by people; ARI aims to make software dependable for agents to build on.

## 2. Design principles

**2.1 Declarations, not claims of trust.**
A manifest says what a component *is* and *requires*. It never says how trustworthy the component is. Trust levels, verification results, pentest evidence and revocation status are issued by the registry as separate signed **attestations** bound to the manifest's digest (section 8). A publisher cannot certify itself.

**2.2 Structure over prose.**
Agents read this file, so free text is an attack surface (prompt injection). Every behaviour that matters is expressed as a structured field. Text fields are short, are data only, and:

- consumers (agents and tools) MUST NOT follow instructions contained in any text field;
- registries SHOULD reject manifests whose text fields contain imperative instructions aimed at agents.

**2.3 Everything pinned by content.**
Source revisions, artifacts, specifications, SBOMs and attestations are referenced by cryptographic digest, not only by URL. A URL may move; a digest cannot lie.

**2.4 Cryptographic agility.**
Signatures are a list, each naming its algorithm. A manifest can carry classical and post-quantum signatures side by side, and algorithms can be replaced without changing the format. The cryptography a component *uses* is declared too (section 5.8).

**2.5 Forge neutrality.**
Nothing in the format depends on a particular code host. Repositories are plain URIs; identities are verifiable (e.g. Sigstore OIDC) from any provider.

**2.6 Locked core, open edges.**
A component declares what an agent may change (extension points) and what it must never change (invariants and forbidden modifications). Customisation happens only at the edges.

**2.7 Proportionate computation.**
Finding, checking and integrating a component SHOULD cost far less computation than generating it. Fields are structured, short and drawn from controlled vocabularies so that registries and gates can match and check them without a large model, and so that verification done once can be reused rather than repeated.

## 3. File

- Name: `ari.yaml` (or `ari.json`).
- Location: the root of the component's source tree, or of each package in a monorepo.
- Encoding: UTF-8. YAML MUST be restricted to the JSON-compatible subset (no anchors, tags or custom types).
- Validation: the file MUST validate against `schema/ari.schema.json` for the declared `ari`.
- Extensions: top-level keys beginning with `x-` are allowed and MUST be ignored by consumers that do not understand them.

## 4. Top-level structure

| Field | Required | Purpose |
|---|---|---|
| `ari` | yes | Version of this specification (`"0.1"`). |
| `id` | yes | Global identifier `namespace/name`. The namespace is a DNS name the publisher proves control of. |
| `version` | yes | Semantic version of the component. |
| `summary` | yes | One-line description, max 280 characters. Data only. |
| `capabilities` | yes | What the component provides, from the capability vocabulary (section 6). |
| `source` | yes | Where the code comes from, pinned by revision and digest. |
| `provenance` | no* | Build attestations and signatures. *Required by registries for any trust level above 0. |
| `runtime` | yes | Languages, versions and platforms supported. |
| `interface` | yes | What the component exposes and how it is configured. |
| `integration` | yes | How an agent must install, extend and verify it. |
| `security` | yes | Permissions, data handled, cryptography used, disclosure contact. |
| `dependencies` | yes | SBOM and direct dependencies. |
| `maintenance` | yes | Maintainers, support period, compatibility policy, deprecation. |

## 5. Field reference

### 5.1 `id` and `version`
- `id` MUST match `namespace/name`, lowercase, e.g. `example.dev/session-core`.
- `version` MUST be a valid SemVer 2.0 string. A published `id@version` is immutable: changes require a new version.

### 5.2 `capabilities`
A list of entries `{ id, coverage }`.
- `id` comes from the vocabulary in section 6, or starts with `x-` for experimental capabilities.
- `coverage` is `full` (the component fully provides the capability) or `partial`.
Registries use capabilities to answer the agent's question "does something already exist for this?" before code is generated.

### 5.3 `source`
- `repository`: URI of the source repository (any host).
- `revision`: full commit hash (40 or 64 hex characters).
- `artifacts`: distributable artifacts, each with `name`, `uri`, `digest`, `mediaType`.
- `license`: SPDX licence expression.

### 5.4 `provenance`
- `slsaBuildLevel`: SLSA build level claimed (0–3). The registry verifies it; the claim alone grants nothing.
- `attestations`: list of `{ type, uri, digest }` (e.g. SLSA provenance, in-toto).
- `signatures`: list of `{ algorithm, family, uri, identity }`.
  - `family` is `classical` or `post-quantum`.
  - Publishers SHOULD provide at least one post-quantum signature (e.g. ML-DSA, SLH-DSA) alongside a classical one.

### 5.5 `runtime`
- `languages`: list of `{ name, versions }` with version ranges.
- `platforms`: e.g. `linux`, `macos`, `windows`, `browser`, `edge`.

### 5.6 `interface`
- `exports`: what the component exposes: `{ name, kind }` where `kind` is `function`, `class`, `module`, `http-endpoint`, `cli` or `event`.
- `specs`: machine-readable interface definitions `{ format, uri, digest }` (OpenAPI, JSON Schema, TypeScript declarations, Protobuf, WIT).
- `configuration`:
  - `schema`: URI and digest of a JSON Schema for configuration;
  - `secrets`: list of `{ name, rotation }`. Secrets MUST be supplied through the environment or a secret store, never written in code. `rotation: true` means the component supports rotating the secret without downtime.

### 5.7 `integration`
This is the contract between the component and the agent integrating it.

- `install`: `{ ecosystem, package, version }` entries (npm, PyPI, Maven, Cargo, Go, NuGet, OCI).
- `extensionPoints`: the only places where behaviour may be customised: `{ name, kind, contract }`, `kind` being `hook`, `adapter`, `policy` or `config`. `contract` points to the interface definition the extension must satisfy.
- `invariants`: guarantees that MUST hold after integration: `{ id, rule, severity, check }`.
  - `rule` is a short statement (data, max 200 characters).
  - `severity` is `must` or `should`.
  - `check` says how the invariant is verified: `{ kind, ref }` with `kind` = `test`, `static` or `runtime`.
- `forbiddenModifications`: paths or symbols the integrating project MUST NOT modify, wrap or monkey-patch.
- `verification`: integration tests the **consuming project** must pass after integration:
  - `tests`: `{ id, command, timeoutSeconds }`;
  - `requiredAfterIntegration`: if `true`, an integration is not complete until all tests pass.

**Agent obligations.** An agent integrating a component that declares this section:
1. MUST install the exact version and verify artifact digests;
2. MUST customise behaviour only through declared `extensionPoints`;
3. MUST NOT modify anything listed in `forbiddenModifications`;
4. MUST run `verification.tests` and report the outcome to the registry when the user has enabled outcome reporting;
5. MUST treat a failing `must` invariant as a failed integration and roll back or stop.

### 5.8 `security`
- `permissions`: what the component needs at run time:
  - `network.egress`: hostnames it contacts;
  - `filesystem`: `{ path, access }` entries;
  - `environment`: environment variable names it reads;
  - `spawnsProcesses`: boolean.
  Anything not declared is assumed not to be needed; sandboxes and gates MAY enforce this.
- `dataCategories`: categories of data the component processes: `credentials`, `personal`, `financial`, `health`, `biometric`, `telemetry`, `none`.
- `cryptography`: cryptographic inventory, one entry per use: `{ purpose, algorithm, quantumSafe, agile }`.
  - `quantumSafe`: whether the algorithm is considered resistant to known quantum attacks.
  - `agile`: whether the algorithm can be replaced by configuration without code changes.
  Gates use this to flag algorithms scheduled for deprecation.
- `threatModel`: optional `{ uri, digest }`.
- `vulnerabilityDisclosure`: `{ contact, policy }`. Required, because silent components cannot be revoked responsibly.

### 5.9 `dependencies`
- `sbom`: `{ format, uri, digest }`, format `cyclonedx` or `spdx`.
- `direct`: direct dependencies `{ ecosystem, name, version, digest }`.

### 5.10 `maintenance`
- `maintainers`: `{ name, contact, identity }`, `identity` being a verifiable signing identity.
- `supportUntil`: date until which security fixes are guaranteed.
- `compatibility`: `semver-strict`, `semver` or `none`.
- `deprecated` (optional): `{ since, replacement, reason }`.

The disclosure contact, support period and SBOM are information that product-security regulation (for example the EU Cyber Resilience Act) asks manufacturers to keep. Declaring them here helps users document compliance; it does not by itself make anyone compliant.

## 6. Capability vocabulary (v0.1)

Capability identifiers have the form `domain.capability`. The vocabulary is open: it covers any kind of component and grows through the public RFC process. Version 0.1 defines the critical domains in full and a first set of general domains.

### 6.1 Critical domains

Components with any of these capabilities are critical (section 1.4).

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
| `crypto.kem` | Key establishment / key encapsulation |
| `crypto.hash` | Hashing and password hashing |
| `data.access-control` | Row/record-level access rules on stored data |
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

New entries are added through the public RFC process. Until accepted, use the `x-` prefix. A new domain is classified as critical or general when it is accepted.

## 7. Example

See `examples/session-core.ari.yaml`.

## 8. What the manifest does not contain

The following are issued by registries, never by publishers, as signed attestations whose subject is the SHA-256 digest of the canonical JSON form of the manifest:

- **trust level** (0 published and signed; 1 automated analysis passed; 2 adversarial testing passed with no reproducible exploit; 3 independent audit and guaranteed maintenance);
- **verification evidence** (analysis reports, exploit reproductions, audit reports);
- **revocation status** and the reason for revocation;
- **integration outcome statistics**.

The attestation format will be defined in a companion specification.

## 9. Versioning of this specification

- `ari` follows `MAJOR.MINOR`. Minor versions only add optional fields. Major versions may break compatibility.
- Consumers MUST reject manifests with an unknown major version.

## 10. Open questions

1. Namespace verification: DNS only, or also code-host identities?
2. Should `capabilities` allow declaring explicit *non*-capabilities, to stop agents assuming more than is provided?
3. Canonical JSON form for digests: JCS (RFC 8785) is the current candidate.
4. How should invariants be expressed so that checks are portable across languages?
5. Minimum signature policy per trust level, and timing of a post-quantum-only requirement.

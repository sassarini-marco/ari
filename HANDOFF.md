# HANDOFF — ARI and the agent component registry

Handoff date: 13 December 2026. This file summarises a design conversation so work can continue in Claude Code.

## 1. The vision

AI agents have made building software cheap but not dependable. Everyone can now build everything in-house, which leads to fragile foundations, no basis for trust, code without maintainers, and massive duplication.

It also leads to waste. More capable models are released every few weeks, and everyone is busy producing code and proving it correct, again and again, project by project. History teaches that abundance must stay proportionate to the resources behind it, and every token spent on large frontier models has a climate cost. ARI is also meant to put the token economy to good use: generate once, verify once, and produce things that can be reused.

The project aims to fix this with three pieces:

1. **ARI**, an open manifest format (this repository): components declare what they do, how they must be integrated and what must never be touched.
2. **An open registry for agents only.** Anyone can publish (like GitHub or an app store), the owner does not upload components. No human-facing UI: agents use it through an MCP server and an API.
3. **A gate in the agent workflow.** Before generating code, the agent searches the registry; if a suitable component exists, it reuses it and only the new code needs verifying. Gates also run in CI.

Target users: both non-technical makers building with agents (they get a locked, preconfigured core) and developers (they get sources, contracts and extension points, and can contribute).

## 2. Decisions taken

### Format
- Name: **ARI — Attested, Revocable, Invariant-bound**. Each letter maps to a problem: trust, lifecycle, solidity. Reuse follows from the three properties; it is also an explicit aim for resource proportionality (see below), not a letter of the name.
- Applies to **any** component. **Critical** components (auth, authz, secrets, crypto, payments, audit, data access control and encryption, or any component handling credentials, personal, financial, health or biometric data) face stricter rules. Criticality is **derived** by registries, never declared.
- **Publishers declare, registries attest.** Trust levels, evidence, revocation and outcome statistics live in signed attestations bound to the manifest digest.
- Every component has at least one invariant.
- Hybrid signatures (classical + post-quantum) required for critical components; cryptographic inventory in every manifest. RSA is not broken today, but quantum-vulnerable public-key algorithms are scheduled for deprecation, so agility is mandatory.
- Text fields are data only; no instructions for agents.

### Resource proportionality
- Waste is the fifth problem in SPEC 1.1: regenerating and re-verifying existing code in every project, with every new model, multiplies the energy and climate cost of tokens.
- The answer is amortisation: the expensive work (analysis, adversarial testing, audit) is done once per manifest digest and shared through attestations; each reuse verifies only the new code around the component.
- The point of use must stay cheap (SPEC principle 2.7): search before generate is a structured lookup on the capability vocabulary, not a long model conversation, and gates must not cost more than the generation they replace.
- A verified component does not need re-verification when a newer model arrives; only the integration is checked.
- No greenwashing: ARI does not certify environmental claims. Any registry estimate of computation or emissions avoided is registry data with a stated method (SPEC 1.5).

### Trust levels (registry side, not in the manifest)
- **0**: published, signed, valid manifest.
- **1**: automated analysis passed (code, dependencies, secrets, licences).
- **2**: adversarial testing in an isolated sandbox with no reproducible exploit. The owner suggested attacker agents based on abliterated (uncensored) models. Agreed constraints: a finding counts only with a reproducible exploit; use several attacker models plus fuzzing and dynamic analysis; sandboxes with no external network.
- **3**: independent audit and guaranteed maintenance.
- Users can require a minimum level, separately for critical components.

### Platform
- **GitHub** hosts what must be open: spec, schema, open-source tooling, discussions, component sources. A **dedicated platform** hosts what must be neutral and reliable: registry, verification pipeline, revocation, outcome data, MCP server and API. The platform must not depend on GitHub (content-addressed references, Sigstore identities from any provider, gate adapters for several CI systems).
- Distribution channels: MCP server; an instruction snippet for agents (AGENTS.md, Cursor rules, skills); CI gate (GitHub Action first, then GitLab CI and a CLI); public read API. Publish the MCP server on the official MCP Registry and the Docker MCP Catalog.

### Trust and business model
- Profit is acceptable; conflict of interest is not. Keep the trust layer structurally separate from the business.
- Free and open forever: protocols, registry reads, verdicts with public reproducible logs, the right to run alternative registries.
- Governance of certification rules moves to a neutral foundation once there is traction.
- Level 2 and 3 verdicts come from accredited independent auditors: users pay for the process, never the outcome. Avoid the rating-agency conflict.
- Revenue: team and enterprise subscriptions (policies, monitoring, revocation alerts, compliance and post-quantum readiness reports); private registry instances; certification process fees; a low commission on paid components; later, guarantees or insurance on level 3 components.
- Warning sign to avoid: licence changes after adoption (HashiCorp/Terraform → OpenTofu fork).

### Regulation
- EU Cyber Resilience Act: reporting obligations live since 11 September 2026, full application from 11 December 2027. It defines the "open-source software steward" role and mentions voluntary security attestations (Article 25). ARI fields (vulnerability contact, support period, SBOM) help document compliance but do not grant it.
- Position: infrastructure for compliance, not an enforcement arm. Revocation requests, including from governments, go into the public revocation log.

### Landscape (checked December 2026)
Partial overlaps, none combining everything: Docker MCP Catalog (pinning, signing, AI review in sandbox), Socket for skills.sh (install-time scanning), Solo.io agentregistry (curated registry), AIUC-1 (certifies agents, not components), Chainguard Libraries (rebuilt-from-source dependencies), official MCP Registry (metadata only), Snyk Agent Scan, Endor Labs MCP server, Context7. Trail of Bits (June 2026) showed that scanning alone does not reliably catch malicious skills, which supports adversarial testing with proof of exploit. To verify: recent GitHub changelog entries on agent plugins.

## 3. Current state

- `SPEC.md` draft 0.1: rationale (section 1), principles, file format, full field reference, capability vocabulary (critical domains + initial general domains), what stays out of the manifest, versioning, open questions.
- `schema/ari.schema.json`: complete, validated. Rejects self-declared trust levels, unpinned revisions, weak digests, unknown versions, invalid dates, overlong summaries; accepts `x-` extensions.
- `examples/session-core.ari.yaml`: a critical component that satisfies all critical rules.
- `README.md`, `CLAUDE.md`, this file.

## 4. Next steps, in order

1. **Publishing basics.** Choose the GitHub organisation (short names like `ari` are likely taken; e.g. `ari-spec`) and a domain; replace the placeholder `$id` (`https://example.org/ari/...`) in the schema. Add `LICENSE` files: CC BY 4.0 for the spec text, Apache-2.0 for schema and tooling.
2. **Second example**: a general, non-critical component (e.g. `time.datetime` or `net.http-client`) showing how light a low-risk manifest is.
3. **Tests and CI**: a `tests/` folder with valid and invalid fixtures, and a GitHub Action that validates examples and fixtures on every pull request.
4. **Reference linter `ari-lint`** (Python or TypeScript): schema validation plus rules JSON Schema cannot express well: criticality derivation (SPEC 1.4) and the critical-component requirements; detection of imperative text aimed at agents in text fields.
5. **Canonical digest**: implement manifest canonicalisation (JCS, RFC 8785 is the current candidate) and digest computation, then close open question 3 in SPEC section 10.
6. **Companion attestation spec**: format of registry attestations (trust level, evidence, revocation), probably on in-toto/DSSE envelopes.
7. **Governance files**: `CONTRIBUTING.md` with the public RFC process, issue templates, and one issue per open question in SPEC section 10 to start the community discussion.
8. **Prototype MCP server**: three tools (search by capability, fetch manifest, verify integration) over a local folder of manifests.
9. Later: verification pipeline sandbox, outcome reporting protocol, revocation feed.

## 5. Open questions

From SPEC section 10: namespace verification (DNS only or also code-host identities); explicit non-capabilities; canonical JSON form; portable invariant checks across languages; signature policy per trust level and timing of post-quantum-only signatures.

Resource proportionality: how to estimate computation avoided by a reuse credibly (the counterfactual generation is never observed); whether to report it at all, and how to avoid a rebound effect where cheaper components only lead to more generation elsewhere; the compute cost of level 2 adversarial testing versus the reuse it enables.

Platform-level: who the first paying customers are (teams with agent-driven development or individual makers); which vertical or community to start in; legal liability for certified components; how outcome data is collected while respecting privacy.

## 6. Suggested first prompt in Claude Code

> Leggi CLAUDE.md e HANDOFF.md. Poi esegui i passi 2 e 3 della sezione "Next steps": aggiungi un esempio di componente non critico e crea test con fixture valide e non valide, più una GitHub Action che le valida. Alla fine riassumimi le modifiche in italiano.

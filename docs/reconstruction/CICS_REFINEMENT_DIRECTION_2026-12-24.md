# CICS Refinement Direction — Conversation Note (2026-12-24)

**Status:** Proposed architectural direction captured for later review. This note records the direction discussed in conversation; it is not an approved final architecture, an implementation specification, or evidence that any capability exists in the repository.

## Purpose and sequencing

The immediate objective is to refine CICS into a rigorously evaluated foundation for the user's wider project ecosystem. The intended sequence is:

1. Complete the current historical reconciliation and establish an evidence-backed understanding of CICS.
2. Refine CICS's architecture and requirements, preserving proposals as proposals until the user approves them.
3. Have the independent AI Advisory Board evaluate and challenge the resulting CICS design using versioned evidence.
4. Let the user decide which recommendations to accept and record those decisions through the appropriate governance process.
5. Only then begin broad cleanup and restructuring of the user's other projects, using the improved continuity and evaluation capabilities.

The goal is to avoid premature project cleanup based on incomplete, conflated, or unverified historical understanding.

## Independent systems and boundaries

Three systems are intended to remain independently identifiable, with their own purposes, architecture, lifecycle, documentation, and versioning:

- **CICS — Conversation and Artifact Reconciliation System:** reconstructs project history and continuity from conversations and related evidence; distinguishes decisions, proposals, implementation reports, verified facts, contradictions, and unresolved states; maintains provenance and human-governed artifact lifecycle.
- **PCS — Portable Context System:** prepares project-agnostic, portable, versioned context packages for transfer to arbitrary AI systems. It should support structured reconciliation output as well as a future guided/native-ingestion path for information that has not already been reconciled. It must preserve source provenance, uncertainty, and disclosure restrictions.
- **AI Advisory Board:** independently evaluates versioned evidence/context packages, conducts independent initial assessments before cross-discussion, challenges and responds to other assessments, preserves original and revised positions, minority opinions, and unresolved disagreements, and produces advisory findings. It does not become a reconciliation authority or decision-maker.

These systems may interoperate through explicit, project-agnostic contracts, but none should be structurally subsumed under another or made dependent on another without an explicit design decision. The user retains final decision authority.

## Mandatory CICS pre-disclosure information protection

A significant additional capability identified in this conversation is a **mandatory pre-disclosure protection boundary**. Before source-derived information is exposed to any other AI or downstream external analysis system, CICS should assess what may safely and permissibly be disclosed.

This is intended as a security and disclosure-control capability, not merely optional text cleanup.

### Information to detect and assess

The protection process should consider, at minimum:

- Credentials and secrets: API keys, passwords, access tokens, private keys, session cookies, connection strings, and similar authentication material.
- Personal or identifying information.
- Proprietary intellectual property, trade secrets, confidential designs, and sensitive implementation details.
- Confidential business, operational, or architectural information.
- Internal infrastructure details, hostnames, paths, network topology, and environment-specific identifiers.
- Private conversation content that is not necessary for the receiving task.
- Offensive or foul language, where removal or transformation is appropriate to the task and does not erase material evidence.

Detection must not be treated as perfect. False negatives, ambiguous classifications, and uncertainty should be surfaced; high-risk cases should fail closed rather than silently pass through.

### Possible transformations

Depending on classification, policy, task relevance, and recipient authorization, CICS may:

- Fully redact or withhold information.
- Mask values while retaining useful structure.
- Pseudonymize identities using stable, scoped placeholders where appropriate.
- Generalize details, such as replacing a precise infrastructure identifier with a functional description.
- Produce a meaning-preserving summary that excludes protected specifics.
- Substitute a neutral placeholder for restricted content.

Redaction labels and metadata must not themselves reveal sensitive facts. For example, a placeholder should not disclose a secret's exact value, owner, location, or operational purpose unless that metadata is independently authorized.

Foul language should not be blindly removed in every case: it may be relevant evidence of intent, chronology, or conversational context. CICS should preserve the relevant meaning while applying the task's disclosure policy.

### Preserve originals; control derived disclosures

CICS should preserve the original source evidence under its original access controls. It should not destructively overwrite source conversations or artifacts during sanitization.

Instead, maintain distinct representations:

1. **Protected source record:** the original evidence, retained with its provenance and access restrictions.
2. **Disclosure derivative:** a transformed representation produced for a specific recipient, purpose, policy, and evidence-package version.

A disclosure derivative should be traceable to its source without exposing the protected source to the recipient. Transformation records should capture what was changed, the applicable rule/policy, the transformation version, and the derivative identity. The audit trail itself must be access-controlled and must not leak the protected content.

### Recipient-specific authorization and non-disclosure rules

CICS should not assume that one sanitized export is suitable for every AI. Disclosure should be evaluated against the intended recipient, purpose, project, artifact, and applicable policy.

The design should support explicit restrictions such as:

- Never disclose externally.
- Disclose only after redaction or generalization.
- Disclose only to specified trusted recipients or environments.
- Disclose only for a defined purpose.
- Require human approval before release.

Some information or artifacts may be designated **never share with external AI**, even if redaction appears technically possible. Redaction is not a substitute for authorization. A recipient that is not authorized to receive an artifact must not receive it merely because a sanitization pass was performed.

### Downstream obligations

- **PCS** must preserve and propagate disclosure restrictions and recipient/purpose scope. It must never reconstruct, infer, or restore information withheld by CICS.
- **AI Advisory Board** members may evaluate only the evidence each is authorized to receive. They should explicitly identify where redaction or withheld evidence limits confidence, prevents verification, or changes the scope of a conclusion.
- Any downstream export or handoff must identify the disclosure-derivative version and its restrictions, without exposing protected source details.

## Governance and epistemic discipline

The broader CICS refinement should preserve clear distinctions among:

- Historical source evidence.
- Current verified implementation or operational facts.
- User-approved decisions.
- Assistant/AI proposals and interpretations.
- Reported but unverified actions.
- Recommendations, predictions, and unknowns.

The Advisory Board's conclusions are advice, not automatic changes to project state. Initial independent assessments should be preserved before models see one another's positions. Later challenges, responses, revisions, dissent, and unresolved questions should remain part of the evidence trail. Model/vendor/version, prompt or evaluation protocol, evidence-package version, and evaluation date should be recorded where available; agreement or majority vote alone is not proof.

Accepted human decisions should become new governed records with provenance. They should not rewrite historical evidence or erase the fact that earlier positions differed.

## Questions reserved for design and Advisory Board review

This conversation establishes direction, not final answers. The following should be explored before implementation:

1. What sensitivity taxonomy, risk levels, and policy precedence rules are appropriate?
2. Which detection methods should be combined, and how should uncertainty and false negatives be handled?
3. Which high-risk classes require fail-closed behavior or mandatory human approval?
4. How should per-recipient, per-purpose, per-project, and per-artifact permissions compose?
5. How should stable pseudonyms work without enabling cross-project identity leakage?
6. How should protected originals, transformation mappings, and audit records be stored and access-controlled?
7. How can CICS verify that no raw content leaks through prompts, logs, embeddings, metadata, filenames, error messages, or tool traces before disclosure approval?
8. How should PCS represent and enforce restrictions across partial, progressive, and manually pasted handoffs?
9. How should the Advisory Board report evidence limitations caused by redaction without attempting to recover or infer withheld information?
10. What tests should demonstrate that unauthorized data cannot cross the disclosure boundary?

## Current status

This note is a record of architectural direction for future reconciliation, design, and independent Advisory Board review. It does not authorize implementation changes, establish final requirements, or claim that the described protection, PCS, or Advisory Board capabilities are currently implemented.

The user explicitly wants the CICS refinement and Advisory Board evaluation to precede broad cleanup of the wider project ecosystem.

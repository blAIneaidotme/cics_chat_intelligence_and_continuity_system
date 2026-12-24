# CICS Directional Notes — 2026-12-24

**Status:** Conversation-derived architectural direction for future review. These notes are not yet approved requirements, an implementation specification, or evidence that any capability exists. They are intended to be considered by the future AI Advisory Board and decided by the human project owner.

## Purpose of this note

This conversation adds a security and disclosure-control direction to the broader effort to refine CICS before undertaking large-scale cleanup and restructuring of the user's other projects. The goal is to develop CICS to a level of rigor that can be critically evaluated and improved by an independent AI Advisory Board. The Board's recommendations remain advisory; the human retains decision authority.

## 1. Pre-disclosure information protection in CICS

CICS should be evaluated for a mandatory information-protection boundary that operates before source information is disclosed to any other AI system or downstream recipient.

The boundary should not be treated as an optional export-cleanup step. Its purpose is to prevent unauthorized disclosure while still allowing receiving systems to reason about the project wherever safe, useful disclosure is possible.

### Candidate responsibilities

1. **Detection:** Identify potentially sensitive or restricted information in conversations, messages, code, logs, documents, artifacts, metadata, and other ingested sources.
2. **Classification:** Classify detected material by information type, sensitivity, ownership, applicable restrictions, and disclosure eligibility.
3. **Transformation:** Apply appropriate controls, including full redaction, masking, pseudonymization, generalization, safe summarization, selective withholding, or approved substitution.
4. **Authorization and disclosure control:** Determine what a particular recipient or AI system is permitted to receive. Produce recipient-specific disclosure views rather than assuming one sanitized export is appropriate for every recipient.
5. **Audit and provenance:** Preserve an internal, access-controlled record of the source, transformation, reason, policy, recipient, and exact disclosed version. Audit metadata and redaction labels must not themselves reveal protected information.
6. **Uncertainty handling:** When detection or classification is uncertain, apply a safe default or require human review rather than silently disclosing the questionable content.

### Candidate information classes

- Credentials and secrets: API keys, access tokens, passwords, private keys, cookies, certificates, and similar authentication material.
- Personal and identifying information.
- Proprietary intellectual property, source code, designs, algorithms, research, and trade secrets.
- Confidential business, operational, architectural, or security information.
- Internal infrastructure details, hostnames, network information, repository paths, and deployment details where disclosure is restricted.
- Private conversation content and information belonging to other people or organizations.
- Offensive or foul language, where removal is appropriate to the receiving task and does not distort relevant evidence.

These classes may require different treatments. Foul language, for example, should not automatically be removed when it is material to understanding intent, tone, a dispute, or historical context. CICS should preserve meaning and evidentiary value while applying the relevant disclosure policy.

### Preserve originals; control derived disclosures

Redaction must not destroy or overwrite original source evidence. CICS should maintain a strict distinction between:

- **Protected source record:** the original evidence, retained under its original access controls.
- **Controlled disclosure representation:** a transformed derivative containing only information authorized for a particular recipient and purpose.

A receiving AI should be able to understand relevant facts without receiving the protected value itself. Redaction placeholders should be minimally revealing; even identifying the exact secret type, owner, location, or system may disclose more than necessary.

### Non-disclosure is stronger than redaction

CICS should support explicit restrictions such as:

- Never disclose this project, artifact, or information class to external AI.
- Do not disclose this intellectual property, even in summarized or transformed form.
- Disclose only to specified recipients or under specified conditions.
- Require human approval before a particular class of information is released.

A never-share restriction must not be bypassed merely because CICS believes it can redact the material. Authorization determines whether disclosure is permitted; redaction is a transformation mechanism, not a substitute for permission.

## 2. Boundaries with PCS and the AI Advisory Board

CICS, the Portable Context System (PCS), and the AI Advisory Board are intended to remain three independent systems with distinct identities, responsibilities, and lifecycles. They may interoperate through defined interfaces but should not become subsystems owned by one another.

- **CICS — reconciliation and continuity:** Reconstructs project history and state from source evidence, distinguishes decisions from proposals and verified implementation, preserves provenance and uncertainty, and enforces the pre-disclosure protection boundary for information it releases.
- **PCS — portable context:** Packages authorized information into modular, versioned, AI-readable context and handoff materials. PCS must preserve disclosure restrictions and provenance supplied by its inputs; it must never restore, infer, or reconstruct information that CICS withheld.
- **AI Advisory Board — independent evaluation:** Evaluates evidence packages it is authorized to receive, challenges assumptions and conclusions, preserves independent assessments and minority views, and identifies where redaction or missing evidence limits confidence. It is advisory and does not become a reconciliation authority or decision-maker.

The Advisory Board should receive only the evidence and detail authorized for each participating AI. Its assessment should explicitly identify material limitations caused by redaction, withheld sources, or incomplete context rather than guessing at hidden content.

## 3. Broader ecosystem direction

The intended sequence is to refine CICS and establish a dependable evidence and reconciliation foundation; use compatible outputs with PCS to create portable context; and then have the independent AI Advisory Board evaluate the architecture, evidence, boundaries, risks, and proposed improvements. Cross-project ecosystem analysis may identify relationships, dependencies, duplication, conflicts, and shared capabilities, but should not collapse independent projects or systems into one authority.

The larger objective is to improve the quality and reliability of CICS before using it as part of a broader effort to understand, organize, and clean up the user's project ecosystem.

## 4. Questions for future Advisory Board review

The following are open design questions, not settled decisions:

1. What threat model, trust boundaries, and recipient classes should govern disclosure?
2. Which detection and classification methods are appropriate for secrets, personal data, intellectual property, confidential information, and contextual language?
3. How should false negatives, false positives, ambiguous classifications, and adversarially concealed secrets be handled?
4. Which restrictions are absolute, which permit controlled transformation, and which require explicit human approval?
5. How can recipient-specific disclosure be enforced end to end, including copied text, exported files, metadata, logs, caches, and downstream transformations?
6. What audit evidence should be retained, and how can it prove what was disclosed without retaining or exposing unnecessary sensitive values?
7. How should redaction impact be represented in PCS packages and Advisory Board evaluations?
8. What tests can demonstrate that protected information does not leak through content, filenames, metadata, summaries, placeholders, or inferred relationships?

## 5. Governance and status

This note records a direction raised in conversation on 2026-12-24. It does not authorize implementation, establish final policy, or imply that any security control has been built or verified.

Future work should preserve the distinction between:
- conversation-derived proposals;
- Advisory Board findings and recommendations;
- human-approved requirements;
- implemented controls; and
- independently verified protection behavior.

No broad project-cleanup effort should rely on assumed CICS capabilities. The intended future sequence is to refine and evaluate CICS first, make explicit human decisions about the resulting recommendations, and only then use the accepted capabilities and processes to support broader project cleanup.

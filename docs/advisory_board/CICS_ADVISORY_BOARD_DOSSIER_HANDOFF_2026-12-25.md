# CICS Advisory Board Dossier — Cross-Session Handoff

**Created:** 2026-12-25  
**Purpose:** Resume the Advisory Board distribution redesign in a fresh Codex session, potentially under a different ChatGPT/Codex account.

## Read this first

The immediate next project task is **not** to distribute the existing 178-file review package. Redesign it into a small number of comprehensive, self-contained reviewer documents that can be copied and pasted into AI systems that do not accept file uploads.

The user explicitly wants this handoff preserved in the repository so a new session can resume without relying on chat history. Start by reading this document, then inspect the actual local workspace and source package before doing any work.

## User's objective and constraints

The user is convening an independent AI Advisory Board to assess CICS. Reviewers must receive materially equivalent information and the same assignment. The user remains the final decision-maker.

Distribution constraints:
- Some AI platforms accept only selected file types (examples observed: PDF, XLSX, Python, CSV).
- Some platforms reject Markdown files.
- Some platforms do not accept file uploads at all.
- The user may need to copy and paste document contents manually.
- Sending hundreds of separate documents is impractical.
- The intended solution is a handful of substantial, carefully structured documents, with plain text as the universal fallback and PDF where upload is supported.

The target is approximately **four core documents**, with an optional technical appendix only if needed:

1. **Executive Brief** — purpose, vision, problem, objectives, intended capabilities, ecosystem context, intended workflows, and questions for the Board.
2. **Complete Project History and Architecture** — chronological development, requirements, architectural evolution, decisions and changes in direction, rationale, component responsibilities, and decision provenance.
3. **Current State, Evidence, and Unresolved Issues** — observed implementation, demonstrated versus proposed capabilities, source and revision discrepancies, evidence, historical test reports versus tests actually run, runtime status, Engineering RAG corpus acceptance, limitations, contradictions, risks, and open questions.
4. **Independent Advisory Board Review Assignment** — review goals, evaluation criteria, required questions, expected assessment structure, evidence discipline, uncertainty reporting, and user's final decision authority.
5. **Optional Technical Appendix** — only technical material that cannot be incorporated cleanly into the four core documents.

This is a target structure, not an instruction to force every source into exactly four documents. Recommend a different structure if evidence-based analysis shows it is materially better.

## Known source locations from the prior session

The previous session reported these locations:

- Existing distribution ZIP:  
  `/home/deck/Downloads/CICS_Advisory_Board_Review_Package_2026-12-25.zip`
- Integration workspace:  
  `/tmp/cics-assessment-integration-20261225`
- Prior handoff checkpoint:  
  `/tmp/cics-assessment-integration-20261225/docs/CICS_HANDOFF_CHECKPOINT_2026-12-25.md`
- Advisory Board documentation directory:  
  `/tmp/cics-assessment-integration-20261225/docs/advisory_board/`

The ZIP was previously reported as 622,401 bytes and containing 178 files (177 workspace documents plus a top-level `REVIEW_PACKAGE_README.md`). It was validated for archive integrity and extraction byte matches. The package intentionally excluded raw conversation exports, implementation repositories/code, external Phase 32D/R3/R4 contents, and external Codex sessions. Do not assume these paths or files still exist; verify them.

## Prior review-package findings that must remain explicit

The prior source-of-truth audit and subsequent correction/release-gate work established important boundaries. Re-check the latest local records rather than treating this handoff as primary evidence.

- A prior audit assessed 25 claims: 9 verified, 11 partially verified, 1 contradicted/stale, and 4 unverified.
- The prior reconciliation reported 150 conversation IDs, 150 Markdown exports, 150 raw JSON exports, 150 reconciliation records, and 450 evidence-manifest hashes validated.
- The prior audit observed a local implementation checkout at `c69561cdc45c4df8cd44f8b91e5f7a6a76b4c4ae` and a separately observed remote `main` at `d8faf9937517d16ff5443a8b6ed68688b20d9166`. They diverged; no authoritative revision was selected.
- R3 Control Layer source snapshots and an external R4 corpus tree were observed/referenced. Their presence does not establish successful tests, runtime operation, or full Engineering RAG corpus acceptance.
- Preserve the documented Control Layer v1 scope and restrictions, including the prohibition on chunking, embeddings, and vector ingestion within that defined scope. Do not imply that later Chat RAG work lifts the Engineering RAG gate.
- Distinguish carefully among source-code presence, historical test reports, tests actually executed, current runtime operation, and full-corpus acceptance.
- Do not present CICS as implementation-ready or operationally verified unless new evidence supports that conclusion.
- The prior release gate was **PASS WITH DISCLOSED LIMITATIONS** for packet consistency only. It was not implementation-readiness approval.
- The prior release gate identified a source-indexing gap: the evidence manifest did not list the R3 donor snapshot or R4 corpus even though other packet documents cited them.

## Prior documentation and reports to locate and inspect

The previous integration workspace included, or was reported to include, these key files:

- `PROJECT_STATUS.md`
- `README.md`
- `docs/CICS_PROJECT_RECORD.md`
- `docs/ARCHITECTURE_EVOLUTION.md`
- `docs/advisory_board/README.md`
- `docs/advisory_board/CICS_ADVISORY_BOARD_BRIEF.md`
- `docs/advisory_board/ARCHITECTURE_AND_DECISION_TIMELINE.md`
- `docs/advisory_board/IMPLEMENTATION_EVIDENCE_MATRIX.md`
- `docs/advisory_board/CICS_SOURCE_OF_TRUTH_VERIFICATION_AUDIT_2026-12-25.md`
- `docs/advisory_board/CICS_PACKET_CORRECTION_RECORD_2026-12-25.md`
- `docs/advisory_board/CICS_ADVISORY_BOARD_RELEASE_GATE_2026-12-25.md`
- `docs/CICS_HANDOFF_CHECKPOINT_2026-12-25.md`

These are locators from the prior session, not proof that every file is present in the current checkout or on the current branch. Verify each one. Also inspect the package README and inventory all ZIP members.

## Required next phase: assess consolidation before drafting

Do not immediately generate the four documents. First perform a bounded, evidence-based inventory and consolidation assessment.

1. Verify the ZIP exists, can be read, and inventory every member. Record file path, type, size, and apparent role.
2. Inspect the latest corrected project and Advisory Board documentation in the local integration workspace and compare it with the ZIP contents and current repository checkout.
3. Identify duplicates, superseded documents, unique information, supporting evidence, and source documents that conflict.
4. Map every source document's substantive information to a proposed destination document or explicitly explain why it is excluded.
5. Identify information that cannot safely be summarized and must be retained verbatim or with detailed references.
6. Preserve source provenance: important claims in the consolidated dossier must point back to source documents and, where available, primary evidence locators.
7. Identify gaps, contradictions, unverified claims, and material that the package does not actually contain.
8. Estimate word counts and token counts for each proposed document and for the complete dossier. Explain assumptions used for token estimates.
9. Recommend practical copy/paste sequencing and chunk sizes. Keep documents self-contained; do not split a source or destination document arbitrarily without clear continuation markers.
10. Recommend plain `.txt` as the universal copy/paste format, plus PDF versions for upload-capable platforms. Keep Markdown source documents in the repository as editable canonical sources. CSV/XLSX should be supplemental only for genuinely tabular evidence, not substitutes for the narrative dossier.
11. Produce a consolidation plan and complete machine-readable source-to-destination inventory.

### Assessment deliverables

Create:
- `docs/advisory_board/CICS_ADVISORY_BOARD_DOSSIER_CONSOLIDATION_PLAN_2026-12-25.md`
- A machine-readable inventory (CSV or JSON) under `docs/advisory_board/`, with every package member accounted for and its disposition/destination recorded.

The plan must include the proposed structure, source-to-destination mapping, exclusions and reasons, evidence/provenance strategy, gaps and contradictions, size estimates, format strategy, and decisions requiring user approval.

**Stop after the assessment.** Do not draft the consolidated dossier until the user has reviewed the plan and approved the approach.

## Safety and workflow constraints

- Work from verified current files, not assumptions or this handoff alone.
- Preserve all existing evidence and source documents. Do not delete or overwrite source material.
- Do not silently omit difficult or contradictory material.
- Do not invent facts, approvals, user decisions, tests, or implementation status.
- Do not confuse Codex's engineering work with an independent Advisory Board review. No independent reviewer assessments should be represented as received unless the user supplies them.
- Do not modify implementation code, run implementation/runtime tests, or make readiness claims as part of this documentation task.
- Do not commit, push, merge, or rewrite history without explicit user authorization.
- Before editing, inspect Git branch, HEAD, remote tracking state, staged/unstaged changes, and untracked files. The prior integration workspace had substantial uncommitted work; protect it.
- If the ZIP or integration workspace is missing, report that fact and stop to ask for the appropriate source location. Do not reconstruct the package from guesses.

## Cross-session completion report

At the end of the assessment, report:
- Exact source locations examined.
- Number of archive members inventoried and number successfully read.
- Files unreadable or unavailable.
- Consolidation plan and inventory paths.
- Proposed document count and estimated word/token counts.
- Material gaps or decisions requiring user input.
- Git branch, HEAD, and working-tree status.
- Confirmation that source documents and implementation code were not modified.

## Important user workflow

The user expects ChatGPT to direct Codex one step at a time. Codex should perform the requested bounded task and return its findings. The user will paste Codex's output into ChatGPT for analysis and the next instruction. Do not make the user design the process or choose among unnecessary technical alternatives.

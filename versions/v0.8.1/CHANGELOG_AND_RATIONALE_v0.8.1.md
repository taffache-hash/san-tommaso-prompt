# SAN TOMMASO v0.8.1 — Cumulative changelog and methodological rationale

**Author:** Paolo Taffache  
**Prepared:** 18 December 2026  
**Status:** Development version; experimental and not empirically validated.  
**Original public release:** v0.6 (5 November 2026), https://doi.org/10.5281/zenodo.23978473  
**Concept DOI:** https://doi.org/10.5281/zenodo.23978472  
**Separate validation-study protocol:** SAN TOMMASO–VAL v0.4.1, https://doi.org/10.5281/zenodo.23956411 (not amended by this release).

## 1. Scope, provenance and release history

This document records the cumulative method changes from the original public v0.6 prompt to the proposed v0.8.1 development release. It is based on the v0.6 master prompt retrieved from the tagged GitHub source (https://github.com/taffache-hash/san-tommaso-prompt/blob/v0.6/SAN_TOMMASO_Master_Prompt_v0.6.txt) associated with the original Zenodo record, and the internal v0.7.1, v0.8 and v0.8.1 prompt development history. The Zenodo record metadata was inspected; the archived ZIP itself was not independently byte-compared with the tagged repository. Intermediate versions are development milestones, not claims of separate public Zenodo releases.

| Milestone | Main change |
|---|---|
| v0.6 — 4 November 2026 prompt; public deposit 5 November 2026 | Read-only LLM-assisted audit across 17 domains, prospective scope gate, retrospective module register, claim/source/pair/adjudication ledger, explicit access limits and denominator reconciliation, staged delivery and final fidelity checklist. |
| v0.7/0.7.1 — internal extension documented 6 December 2026 | D16-G read-only experimental editorial detector workflow, authentic-output and manual-fallback requirements. |
| v0.8 — internal, 18 December 2026 | Meta-audit-driven theoretical revision; bidirectional evidence audit, additional coverage denominators, claim decision rules, module extent and provenance manifest. |
| v0.8.1 — internal, 18 December 2026 | Integrated validator (ST-IV) replacing the checklist-only self-check with a recorded post-audit re-review and correction/re-check procedure. |

The author-directed design revision followed ST-META-001, a single-LLM internal document review of v0.7.1. It identified conceptual risks and a formal state inconsistency. It was not a comparative study or independent performance evaluation.

## 2. Cumulative change log

| ID | Change and location in v0.8.1 | Methodological rationale and limits |
|---|---|---|
| CL-01 | Extended D16 with D16-G (Section 2A): default accessory read-only editorial signal, authentic outputs only, section-specific assessment, no fabricated scores, prior permission for external transmission, no rewriting or detector evasion, manual fallback or documented waiver. | Separate observable writing issues from uncertain detector flags; avoid implying authorship, misconduct, quality or journal compliance. Incremental utility is unknown; no scientific endpoint effect. |
| CL-02 | Retain three retrospective module states and add a separate extent field (Section 1); apply to D16-G as well. | Resolve the former contradiction whereby PARTIAL could be treated as a fourth state. Distinguish an examined subset from complete performance of the declared checklist. A favorable result is not implied by execution. |
| CL-03 | Specify claim atomicity, eligibility, repeated occurrences, segmentation, stable IDs, scope and uncited claims (Section 3). | Reduce variation in inventories and map equivalent propositions without losing occurrence context. Completeness still requires separate assessment. |
| CL-04 | Distinguish operational E from reference E_ref; record origin, matching, unmatched and split/merged claims. When an independent frozen reference exists, report inventory recall M/E_ref and assessed matched reference claims/E_ref (Section 3). | Address self-generated denominator bias; high A/E alone cannot establish inventory completeness. No reference-based estimate without an actual reference inventory. |
| CL-05 | Make I and I/A (or documented indeterminate) part of deliverables; distinguish appropriate-source access from original-primary-source access (Section 3). | Assessment counts include NV and DU; access coverage is not equivalent to support or correctness. No claim that primary evidence is the appropriate source for every proposition. |
| CL-06 | Introduce mandatory-by-default Bidirectional Evidence Audit (BEA, Section 3A): reference-driven census of the entire available bibliography, citation occurrences and claim links; claim-driven inventory including uncited claims; reconcile pathways. Extend D09/D10. | Bibliography and explicit citation structure provide an additional detection pathway, reducing exclusive reliance on the model's claim inventory. Neither direction alone establishes complete relevant literature or correct semantic judgments. |
| CL-07 | Add B1 Bibliography Inventory and B2 Citation–Claim Register; original references, duplicate/canonical source mappings, grouped tokens, ambiguous scope, orphan entries and unresolved links are retained; D1/D3 acquire linkage/pathway fields (Sections 3A and 7). | Trace the connection from each bibliographic entry to each occurrence and canonical claim–source pair without double counting. Keep original-citation and supplementary-search evidence separate. |
| CL-08 | Add B, B_attempt, B_checked, B_full and bibliography attempt/check/full-text ratios; T/T_mapped for explicit citation-reference tokens; L, L_selected, L_assessed, L_evidence for reconciled unique citation–claim pairs; report no mapped citation and ambiguity separately (Section 3A). | Distinguish attempt, bibliographic identity, full-text passage use, mapping, assessment and actual evidence access. Record unknown/zero denominators; full-text source use does not mean every article was read end-to-end. No composite correctness score. |
| CL-09 | Add ordered pair and aggregate decision rules, essential claim dimensions, synthetic borderline examples and conflict/provisional flags (Section 4A). | Clarify when to use direct, partial, unsupported, contradicted, not-verifiable or aggregate disputed verdicts; preserve uncertainty and relevance rather than citation counting. Rules are proposed, not calibrated; agreement remains to be tested. |
| CL-10 | Distinguish model self-check, independently executed structural check, separate evidence review and accountable human adjudication (Section 6A); make actual execution and limitations explicit. | Avoid treating the same model or any second model as an independent reference by default. Structural consistency does not prove semantic validity. |
| CL-11 | Expand the run manifest (Section 7A and D14/D15): exact model ID when exposed, time, run configuration, actual tools, context, document versions, hashes when computed, repeated runs, access tiers, permissions and reviewers. | Improve auditability and repeatability while acknowledging hidden platform parameters and nondeterminism. Unknown values are allowed; do not fabricate provenance. |
| CL-12 | Replace the previous ten-point fidelity checklist (Section 8 of v0.6) with mandatory ST-IV after substantive auditing (Section 8 of v0.8.1), still before final handoff. | Operationalize checking of the audit itself, rather than a generic assertion of compliance. This is self-review and may reproduce correlated errors. No external application or independent validation is presumed. |
| CL-13 | Add ten stable integrated-validator groups IV01–IV10 (scope, claim counts, BEA, linked-register integrity, evidence semantics, numerical fidelity, findings and closure, D16-G, provenance/confidentiality, cross-output handoff). | Require recorded actual actions, evidence and discrepancies for each applicable check. Structural census by default, prioritized and declared semantic re-review; a subset is not exhaustive. |
| CL-14 | Add V1 Check Register and V2 Correction and Re-check Log (Section 8.3): baseline/iteration IDs, row locators, check states, old/new values, reason, dependent recalculation, verification and outstanding items. | Preserve defects, audit-record amendments and unresolved uncertainty. Do not equate correction of the audit record with resolution of original manuscript findings. |
| CL-15 | Establish bounded ST-IV correction/re-check cycles (normally up to two), partial/unexecuted states, explicit cross-batch reconciliation, and final scoped self-review status rather than a scientific pass score (Sections 7/8). | Avoid endless rewriting, concealment of incomplete checks, and premature handoff. Stop with documented outstanding issues where re-check is unavailable or disagreement persists. The loop bound is a design convention, not a validated threshold. |

## 3. Retained architecture and safeguards

- D01–D17 are unchanged as a domain taxonomy; no D18 is introduced.
- D1–D4 remain the core linked evidence ledger; B1/B2 and V1/V2 are auxiliary records (eight registers in total).
- The original read-only, prospective-versus-retrospective scope, source access, nonfabrication, distinction between unsupported and contradicted, staged delivery, and human adjudication safeguards are retained.
- Scientific responsibility remains with qualified accountable humans. No LLM verdict, internal recheck, detector score or coverage ratio certifies scientific validity.

## 4. Examples of the methodological rationale

**Denominator:** If a model finds and assesses 60 of 100 independently defined eligible claims, it may report 60/60 operational assessment coverage while reference-based coverage is 60/100. Without a reference inventory the actual recall is unknown. The values illustrate a hypothetical case, not an observed study result.

**Evidence access:** If 100 selected claims are classified NV after a documented assessment, assessment coverage can still be 100% while relevant primary-source access can be 0%. The two measures must remain separate.

**Bidirectional pathway:** A paper cited at several locations can support one proposition directly, another indirectly, and provide no support for a third. Bibliographic identity and claim–source semantic support are distinct. A claim-driven sweep also identifies claims that lack a citation.

**Integrated validator:** A ledger can be arithmetically consistent and still omit an eligible claim or misinterpret evidence. ST-IV therefore records both structural checks and source-based re-review of a declared semantic subset. Self-consistency does not demonstrate accuracy.

## 5. Effect on future validation

This release proposes operational refinements; it supplies no new empirical performance data, no comparative effectiveness claims, and no validated decision thresholds. The consequences for completeness, accuracy, sensitivity, false positives, repeatability, time and resource use are hypotheses for future study.

A future comparison should freeze the exact prompt version and hash, the comparator, corpus, source access, model/configuration, independently constructed reference inventory, eligibility and matching rules, outcomes, statistical analysis, and treatment of failed/incomplete runs before the relevant activity begins. Agreement, repeated-execution stability and reference-based accuracy are distinct outcomes. ST-IV's incremental contribution could be evaluated by a prespecified comparison of the same audit with versus without ST-IV, including additional resource use. If the study protocol changes, register a separate prospective amendment to SAN TOMMASO–VAL and preserve the original protocol.

## 6. Release and versioning

The intended Zenodo action is a new version of the existing SAN TOMMASO operational-prompt record, not replacement of v0.6 and not a new unrelated concept record. Retain the original DOI and license (CC BY 4.0); cite the new version-specific DOI after it is actually assigned. This package was prepared for deposit; the existence or DOI of a new Zenodo version must be verified separately. No release to GitHub or change to the validation protocol is implied.



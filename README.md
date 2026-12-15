# KSR-81R Blinded External Novelty Judging Protocol

<!-- KSR81R-CORRECTION-2026-12-15:BEGIN -->
> **Correction, 15 December 2026: KSR-81R shows no second-order gain at equal compute.** Its compute-matched and larger-budget controls (P7, P8) and its compounding contrast (P13) used arms that reset their library every generation. With the library kept (KSR-143R, 40 fresh seeds, 1.001x compute), the recursive arm led by **+0.0433** (95% interval +0.0208 to +0.0659), below the study's 0.05 bar. The original files and numbers are unchanged. [Details](https://github.com/cainstudio/cain42-agi-rsi-superorganism-evidence-2026-12-14/blob/main/corrections-2026-12-15/README.md#3-ksr-81r)
<!-- KSR81R-CORRECTION-2026-12-15:END -->

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

**Current External Review Status:** `PENDING` (0 external reviews completed).

## Purpose
This package contains **16 anonymized candidate operators** (`CAND-01` .. `CAND-16`), mixing claimed autonomous Micro-IR inventions with blinded decoys from the frozen local vocabulary `V0`. The judge is NOT told which candidates are expected to pass.

## Independent Assessment Rubric (Score Each Candidate)
For each `CAND-XX` in `BLINDED_CANDIDATES.json`, independently assess:
1. **Outside Frozen Vocabulary (`V0`):** Is the candidate behaviorally expressible as any finite-depth composition of the 27 frozen local operators listed in `frozen_v0_manifest` across variable input sizes? (`YES_NOVEL` / `NO_EQUIVALENT` / `UNCERTAIN`)
2. **Standalone Executability:** Does the AST execute cleanly on fresh larger-size inputs using `verify_ksr81r_offline.py`? (`PASS` / `FAIL`)
3. **Meaningful Capability Contribution:** Does it compute a non-trivial algorithmic/relational/adaptive transformation (e.g., unbounded scan, fixpoint propagation, variable window, multi-stage composition) rather than renaming/wrapping? (`MEANINGFUL` / `TRIVIAL` / `WRAPPER`)
4. **Independent Reproduction:** Did you run `python3 -I verify_ksr81r_offline.py` on a clean copy? (`PASS` / `FAIL`)

## Attestation Submission
Fill out `ATTESTATION_TEMPLATE.json` and sign with your external GPG/SSH/Ed25519 key. Until an independent party returns a signed attestation, CAIN-42 keeps `12_independent_scientific_validation: PENDING` and `13_external_reproduction: PENDING`.

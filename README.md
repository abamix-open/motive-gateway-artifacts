# MOTIVE Gateway — Canonical Evaluation Artifacts

Evaluation artifacts for the paper:

> Sienou, A.: **MOTIVE Gateway: From Structural to Semantic Enforcement of AI
> Governance in Enterprise LLM Integration.** In: Enterprise Information Systems
> — ICEIS 2026 Revised Selected Papers. Lecture Notes in Business Information
> Processing (LNBIP), Springer, paper no. 35. Volume and page numbers TBD
> (expected publication March 2027).

Conference version (evaluation figures superseded, see below):

> Sienou, A.: MOTIVE Gateway: Architectural Enforcement of AI Governance for
> Enterprise LLM Integration. In: Proceedings of the 28th International
> Conference on Enterprise Information Systems (ICEIS 2026).

## Provenance

All files in this repository are the artifacts of the canonical evaluation run
of 2026-09-28 (source repository commit `b4682cf`, tag
`eval-canonical-2026-09-28`), sealed by `run_manifest.json` (SHA-256 per file).
The figures reported in the LNBIP extended version derive from this run.

**Supersession note.** The figures of this canonical run supersede those
reported in the ICEIS 2026 conference paper, following repair of
evaluation-harness defects.

## Contents

| Path | Description |
| --- | --- |
| `run_manifest.json` | Manifest sealing every artifact below (SHA-256, run configuration, source commit) |
| `results/metrics.json` | Aggregate metrics (TCR, MCS, COSR, PVDR, ARSR) |
| `results/validator_summary.json` | Violation-set validation incl. refusal-by-source decomposition |
| `results/baseline_runs.jsonl` | Baseline-arm (no gateway) run records |
| `results/gateway_runs.jsonl` | Gateway-arm run records |
| `results/gateway_runner_results.jsonl` | Per-task runner outcomes (incl. HTTP 422 blocks) |
| `results/violation_results.jsonl` | 30-case violation-set results |
| `results/audit_results.jsonl` | Audit reconstruction results (ARSR) |
| `results/nli_violation_scores.jsonl` | E1 coherence-prototype scores (all-MiniLM-L6-v2) |
| `results/nli_violation_crosstab.json` | E1 coherence-prototype crosstab |
| `results/test_report.json` | Harness test suite report (68/68) |
| `reports/statistical_summary.md` | Descriptive statistical summary |
| `reports/results_table.tex` | Results table source |
| `reports/paper_patches.md` | Reporter-agent output notes |

## Verification

Every file verifies against `run_manifest.json`:

```bash
python3 - <<'PY'
import json, hashlib
m = json.load(open('run_manifest.json'))
for path, info in m['files'].items():
    expected = info if isinstance(info, str) else info['sha256']
    actual = hashlib.sha256(open(path, 'rb').read()).hexdigest()
    print('OK ' if actual == expected else 'FAIL', path)
PY
```

## Licence

The artifacts in this repository are licensed under [CC BY 4.0](LICENSE)
(Creative Commons Attribution 4.0 International). Attribution: cite the
paper above.

## Reference implementation

The MOTIVE Gateway reference implementation is proprietary software of
abamix GmbH, available under a commercial licence with customer source access.
The MOTIVE specification and manifest schema are open. Contact: abamix.com.

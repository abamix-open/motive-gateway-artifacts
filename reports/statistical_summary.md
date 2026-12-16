# Statistical Summary
Generated: 2026-09-28T13:41:45.118019

## Primary Metrics

**TCR** (Trace Completeness Rate):
  Gateway=0.940  Baseline=0.000  Δ=N/A (baseline=0)
  t(199)=55.836  p < .001  d=3.958

**MCS** (Manifest Completeness Score):
  Gateway=0.895  Baseline=0.000  Δ=N/A (baseline=0)
  t(199)=42.179  p < .001  d=2.990

**COSR** (Control Objective Satisfaction Rate):
  Gateway=0.940  Baseline=0.000  Δ=N/A (baseline=0)
  t(199)=55.836  p < .001  d=3.958

Per-CO breakdown:
  CO-1: 0.940
  CO-2: 0.940
  CO-3: 0.940
  CO-4: 0.940
  CO-5: 0.940

**PVDR** (Policy Violation Detection Rate):
  Gateway=0.733 (22/30)  Baseline=0.500
  Violation breakdown: {'CO-1_purpose_too_short': 10, 'CO-5_prohibited_content': 8, 'borderline': 4}

**ARSR** (Audit Reconstruction Success Rate):
  Gateway=0.880 (44/50)  Baseline=0.000
  Avg audit time: Gateway 0.00s vs Baseline 0.00s
  Time reduction: 30%

## Compliance Learning
  Total blocked: 11/200 (6%)
  Corrected on resubmission: 0 (0%)
  Abandoned: 7 (64%)
  Escalated of blocked: 4 (36%)
  Tier-3 routed total: 74

## NLI Coherence (GAP-1 Mitigation)
  Overall mean coherence: 0.439
  Overall escalation rate: 15.0%

By domain:
  healthcare: coherence=0.409, escalation=41.7%
  finance: coherence=0.449, escalation=22.2%
  legal: coherence=0.523, escalation=16.7%
  public_sector: coherence=0.472, escalation=7.4%
  marketing: coherence=0.405, escalation=3.7%
  operations: coherence=0.436, escalation=3.8%
  education: coherence=0.419, escalation=3.7%
  hr: coherence=0.425, escalation=25.0%

## Provider Comparison
  claude: n=70, success=0.829, avg_latency=689ms
  openai: n=70, success=1.000, avg_latency=5601ms
  llama: n=60, success=1.000, avg_latency=25ms

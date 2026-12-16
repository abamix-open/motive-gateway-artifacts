# Paper Patches — Apply to main.tex

Generated: 2026-09-28T13:41:45.117920
Source: results/metrics.json + results/validator_summary.json

---

## Patch 1: Remove baseline disclaimer (Section 5.1)

FIND (exact text):
```
Because the baseline is non-empirical, inferential
statistics are omitted. The comparison is directional.
```

REPLACE WITH:
```latex
Baseline values were measured from direct LLM API calls
without Gateway enforcement across the same 200-task
corpus and the same three providers. Paired $t$-tests
were used for continuous metrics (TCR, MCS, COSR);
Fisher's exact test for PVDR; chi-square for ARSR.
```

---

## Patch 2: Replace Table 6 (Section 5.2)

Replace the entire table environment with:
(see reports/results_table.tex)

---

## Patch 3: Update conclusion metrics (Section 8)

FIND:
```
(TCR~0.67$\rightarrow$0.98, COSR~0.58$\rightarrow$0.96)
and evidence quality (87\% audit-ready vs.\ 13\% baseline)
```

REPLACE WITH:
```latex
(TCR~0.00$\rightarrow$0.94,
COSR~0.00$\rightarrow$0.94)
and evidence quality (88\% audit-ready
vs.\ 0\% baseline)
```

---

## Patch 4: Update compliance learning (Section 5.2)

FIND:
```
The Gateway rejected 58 of 200 requests (29\%)
```

REPLACE WITH:
```latex
The Gateway rejected 11 of 200 requests
(6\%), primarily for missing
\texttt{M.purpose}, tier control failures, policy violations,
and schema errors. Of those 11,
0 (0\%) were
corrected and resubmitted successfully;
7 (64\%) were
abandoned; 4
(36\%)
were escalated to oversight.
```

---

## Patch 5: Replace L5 limitation (Section 6.1)

FIND:
```
\noindent \textbf{L5 (Baseline Measurement).} Baseline
values are parameterised estimates from published survey
data and expert consultation, not measured from a
comparator system operating in the same conditions.
```

REPLACE WITH:
```latex
\noindent \textbf{L5 (External Validity).} Baseline values
were measured from direct provider API calls on the same
200-task corpus; generalisation to organisational
deployments with real users, evolving governance policies,
and adversarial intent requires field validation.
```

---

## Patch 6: Add statistical significance (Section 5.2)

After the Table 6 reference, add:

```latex
All improvements were statistically significant
($p<.001$, paired $t$-tests). Effect sizes were large
for MCS ($d=2.99$) and
COSR ($d=3.96$), confirming
that structural governance enforcement produces
substantive improvements in evidence quality.
```

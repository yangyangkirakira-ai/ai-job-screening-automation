# Quality Review: 79 Job Assessments

This case study checks whether saved assessments follow the stated scoring rules and retain supporting evidence. It does not measure job-matching accuracy.

## 1. Scope

The review covers 79 initial assessments from a China-line search on 16 November 2026.

| Scan stage | Count |
|---|---:|
| Raw listings | 14,139 |
| Excluded by title | 12,628 |
| Excluded by posting date | 1,391 |
| Previously seen or tracked duplicates | 37 |
| New listings | 83 |
| Excluded following a user scope change | 4 |
| Entered job-description screening | 79 |

The counts reconcile:

```text
14,139 = 12,628 + 1,391 + 37 + 83
83 = 4 scope exclusions + 79 assessments
```

Raw listings are scanner inputs, not jobs individually reviewed by me.

## 2. Evidence Retained

The private project retained:

| Record | Purpose |
|---|---|
| Saved job descriptions | Preserve the information available during assessment |
| triage-scores.json | Store scoring inputs, limits, reasons and final categories |
| jd-capture-qa.json | Summarise job-description capture checks |
| triage-qa.json | Summarise calculation, category and link checks |
| structured-scan-success-summary.json | Record the successful scan counts |

Personal application records and individual assessments are not included in this public documentation.

## 3. Checks Performed

On 10 December 2026, I used Codex to separately check the saved records:

1. Count assessment records and unique job URLs.
2. Recalculate weighted scores from the saved inputs.
3. Apply the recorded essential-qualification limits.
4. Check rounding and PASS/MARGINAL/FAIL categories.
5. Check that associated job-description files exist and contain substantive text.
6. Compare the results with the historical review summary.

## 4. Findings

| Check | Result |
|---|---|
| Assessment records | 79 |
| Unique job URLs | 79 |
| PASS | 32 |
| MARGINAL | 19 |
| FAIL | 28 |
| Associated job-description files | 79 |
| Saved job status | All recorded as active when captured |
| Calculation, score-limit or category discrepancies found | 0 |

These findings establish internal consistency. They do not prove that the underlying matching judgements are correct or that the jobs remain open.

## 5. Illustrative Rule Checks

The examples below are synthetic. They explain the rules without exposing actual job assessments.

### Example A: Strong overall match, partly met qualification

| Dimension | Score | Weight |
|---|---:|---:|
| Experience match | 5 | 45% |
| Career direction | 4 | 30% |
| Location and work permission | 4 | 15% |
| Compensation | 3 | 10% |

```text
Weighted score = 5×0.45 + 4×0.30 + 4×0.15 + 3×0.10
               = 4.35

Essential qualification partly met: maximum 3.9
Final score: 3.9
Category: PASS
```

The strong overall score does not override the qualification limit.

### Example B: One essential qualification missing

```text
Weighted score: 3.95
One essential qualification missing: maximum 3.4
Final score: 3.4
Category: MARGINAL
```

### Example C: Original page unavailable

```text
Observation: The original job page cannot be accessed.
Status: Unverified.
Action: Seek another employer source or retain for later checking.
```

Page failure alone is insufficient evidence to mark a role as closed.

## 6. Errors and Corrections

The historical project includes two useful examples:

- Two listings initially marked as expired were restored to unverified status because only their original pages were known to be unavailable.
- The first scan attempt failed because of network access. The successful retry was recorded separately, preventing a failed run reporting zero jobs from being interpreted as no available opportunities.

## 7. Limitations

- Arithmetic checks do not validate every interpretation of a job description.
- Saved active status is historical, not a current availability check.
- Some scoring exceptions were specific to this batch.
- Rule changes can affect results, so different rounds are not automatically comparable.
- No claims are made about interview rates, offer rates or time saved.

For the rules used in this workflow, see [Screening Rules](screening-rules.md).

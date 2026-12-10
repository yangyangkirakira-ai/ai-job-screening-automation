# ai-job-screening-automation
# AI-Assisted Job Screening: Workflow Customisation and Quality Review

A personal project based on the open-source [Career Ops](https://github.com/career-ops-hq/career-ops) tool.

I adapted Career Ops for my own job search by defining screening rules, separating China and overseas workflows, adding recruitment sources, and checking AI-generated assessments.

Separate records make it easier to review results by market and adjust search criteria and application priorities. This case study describes the workflows I used; the approach could also be adapted for other markets.

**Focus:** Requirements analysis · Workflow automation · Screening rules · AI output review

## 1. The Problem

Collecting more job listings did not always produce more relevant opportunities. During use, I encountered:

- Duplicate listings across countries and recruitment aggregators.
- Relevant-sounding job titles with unsuitable responsibilities.
- Inconsistent scores between initial screening and detailed assessment.
- High scores despite missing essential qualifications.
- Different market requirements becoming mixed in records and statistics.
- Unavailable pages being mistaken for confirmed job closures.

My goal was to make screening more consistent and traceable, while keeping application decisions with the user.

## 2. What I Contributed

### Turning preferences into screening rules

I translated search preferences into criteria covering role type, experience, location, work permission, salary and responsibilities.

| Criterion | Treatment |
|---|---|
| Clear exclusion | Remove from further assessment and record the reason |
| Relevant strength or gap | Include in scoring and explain the judgement |
| Unconfirmed information | Flag for verification rather than assume a favourable answer |

I distinguished essential qualifications from preferred experience, so optional requirements would not become automatic barriers.

### Separating China and overseas workflows

The two workflows use different recruitment sources, keywords, search windows and filters, with separate job inboxes, application trackers and scan statistics.

- A China-specific command wrapper, `local/cn.sh`, selects the appropriate files and separates scan statistics.
- A command check, `local/guard-cn.mjs`, catches some common mistakes that could write China-line updates into overseas records.
- Shared scan history helps identify duplicates across both workflows.

These controls address common mistakes in a personal workflow. They do not provide complete isolation or protection against simultaneous runs.

### Adding recruitment sources

With AI coding assistance, I implemented local parsing scripts for five recruitment sites:

| Source | Approach |
|---|---|
| TikTok | Public recruitment API, filtered by target cities |
| SHEIN | Public job-listing API |
| Booking.com | Paginated public recruitment data |
| Zalando | Job links and locations extracted from recruitment pages |
| Revolut | Browser-based page reading, with a link-extraction fallback |

The scripts return listings in the format expected by Career Ops, allowing its existing filters and duplicate checks to process them. Website changes may require these scripts to be updated.

### Making scoring explicit

I defined weights and score limits to reduce differences between initial screening and detailed assessment.

| Dimension | Initial screening | Detailed assessment |
|---|---:|---:|
| Experience and qualification match | 45% | 40% |
| Career direction | 30% | 25% |
| Location, work permission and contract | 15% | 15% |
| Compensation | 10% | 10% |
| Company and culture | — | 10% |

Each dimension is scored from 1 to 5. Essential qualifications then limit the final score:

| Essential qualifications | Maximum score |
|---|---:|
| All met | No additional limit |
| Partly met, with none clearly missing | 3.9 |
| One missing | 3.4 |
| Two or more missing | 2.9 |

**The final score is the lower of the weighted score and the applicable limit, rounded to one decimal place.**

This prevents a desirable location or strong career interest from outweighing a missing essential qualification. Unknown information is not automatically treated as favourable.

Initial screening categories are:

- **PASS:** 3.5 or above, with no exclusion triggered.
- **MARGINAL:** 3.0–3.4.
- **FAIL:** Below 3.0, or a clear exclusion applies.

A PASS means a role may warrant further assessment—not that the user should apply.

## 3. Workflow

A common workflow is adapted into separate search tracks. Each track has its own recruitment sources, search criteria, job inbox and application records.

The China and overseas tracks can be progressed independently. Results are reviewed by track before the user selects roles for detailed assessment.

```mermaid
flowchart TD
    A["Define search goals<br/>Markets, roles and requirements"]

    subgraph CN["China track"]
        C1["Configure China sources<br/>Keywords and eligibility rules"]
        C2["Find and filter listings<br/>Remove duplicates and verify details"]
        C3["Assess relevant roles<br/>Produce a China shortlist"]
        C1 --> C2 --> C3
    end

    subgraph OS["Overseas track"]
        O1["Configure overseas sources<br/>Keywords and eligibility rules"]
        O2["Find and filter listings<br/>Remove duplicates and verify details"]
        O3["Assess relevant roles<br/>Produce an overseas shortlist"]
        O1 --> O2 --> O3
    end

    A --> C1
    A --> O1

    C3 --> H["User selects roles<br/>for detailed assessment"]
    O3 --> H

    H --> D["Review full assessments<br/>Decide whether to apply"]
    D --> R["Track applications separately<br/>Review results and refine each track"]

    classDef step fill:#EEEAFF,stroke:#9270DB,color:#24292F,stroke-width:1px;
    class A,C1,C2,C3,O1,O2,O3,H,D,R step;
```

Within each track, background scanning and web discovery can run alongside each other. Results are combined after scanning finishes, with duplicate and verification checks.

The two branches represent separate workflows. In the current local implementation, scans are run sequentially to keep shared statistics correctly attributed.

AI assists with assessment; the user selects roles for further review and decides whether to apply.
## 4. Review Case: 79 Job Assessments

A China-line scan on 16 November 2026 recorded:

| Stage | Count |
|---|---:|
| Raw listings before title filtering | 14,139 |
| Excluded by title | 12,628 |
| Excluded by posting date | 1,391 |
| Previously seen or tracked duplicates | 37 |
| New listings | 83 |
| Excluded following a user scope change | 4 |
| Entered job-description screening | 79 |

The raw listing count represents data processed by the scanner, not jobs individually reviewed by me.

### Evidence retained

The round saved job descriptions, scoring inputs, reasons for score limits, final categories and review summaries:

- `jd-capture-qa.json`: job-description capture checks.
- `triage-scores.json`: individual scoring inputs and results.
- `triage-qa.json`: calculation, score-limit, category and link checks.
- `structured-scan-success-summary.json`: successful scan counts.

These records remain private. This case study presents aggregate findings without publishing personal application data or individual assessments.

### Review findings

| Check | Result |
|---|---|
| Assessment records | 79 |
| Unique job URLs | 79 |
| PASS / MARGINAL / FAIL | 32 / 19 / 28 |
| Saved job descriptions | 79, recorded as active when captured |
| Calculation, score-limit or category discrepancies found during recalculation | 0 |

On 10 December 2026, while preparing this case study, I used Codex to separately recalculate all 79 saved assessments and check their associated job-description files. The results agreed with the historical review summary.

**This confirms calculation and record consistency—not matching accuracy.** It does not establish that every judgement was manually verified or that the jobs remain open.

## 5. Handling Errors and Uncertainty

### Unavailable pages are not confirmed closures

Two listings were incorrectly classified as expired after their original pages failed. The classifications were withdrawn and changed to “unverified,” because page failure alone did not establish closure.

The workflow distinguishes confirmed closure, an unavailable original page, and information that could not be verified.

### Failed scans do not mean there are no jobs

The first scan attempt in the 79-job case failed because of network access. The successful retry was recorded separately, so a failed run reporting zero jobs would not be interpreted as a lack of opportunities.

### Rule changes need a history

Rule snapshots and a change log preserve the criteria used for each round. Results produced under different rules should not automatically be treated as evidence of market changes.

## 6. Tools and Limitations

| Tool or format | Use |
|---|---|
| YAML | Recruitment sources, keywords and search filters |
| Shell / Zsh | Workflow selection and scan-statistics separation |
| JavaScript / Node.js | Local parsing scripts, scoring calculations and reporting |
| Playwright | Browser-based page reading |
| JSON / Markdown | Evidence records, assessment results and documentation |
| Claude Code / Codex | Assisted implementation, troubleshooting and verification |

I set the requirements, made decisions about screening criteria, and reviewed results. AI coding tools assisted with implementation, troubleshooting, documentation and verification.

Current limitations include:

- Matching judgements still require interpretation of job descriptions and candidate experience.
- Keyword and location filters can exclude relevant roles.
- Some scripts contain batch-specific exceptions and are not general-purpose components.
- Recruitment websites may change their interfaces or access requirements.
- Interview rates, offer rates and time savings were not measured.

Personal profiles, application records, CVs and full job-level assessments remain private.

## 7. Upstream Project and Attribution

Career Ops was created by Santiago Fernández de Valderrama and is available under the [MIT License](https://github.com/career-ops-hq/career-ops/blob/main/LICENSE).

The upstream project provides the core scanning, assessment and application-management capabilities. My contributions described here are the personal configurations, workflow customisations, local source extensions, scoring rules and quality-review practices. Upstream features and automatic updates are not claimed as my original work.

Required copyright and licence notices must be retained when redistributing substantial upstream material. This is an independent personal project with no official affiliation or endorsement.
````

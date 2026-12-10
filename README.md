# ai-job-screening-automation
# AI-Assisted Job Screening: Independent Search Workflows

A personal project based on the open-source [Career Ops](https://github.com/career-ops-hq/career-ops) tool.

## My Contribution

I customised an existing job-search tool to support separate China and overseas workflows. My work focused on:

- **Search configuration:** translating job-search preferences into market-specific sources, keywords, location rules and eligibility checks.
- **Separate workflows and records:** maintaining independent job inboxes, application trackers and scan statistics for China and overseas searches.
- **Recruitment-source extensions:** implementing five local parsing scripts with AI coding assistance.
- **Process checks:** adding checks for common cross-track writing mistakes, clarifying screening rules, and correcting unsupported job-status classifications.

I defined the requirements and made decisions about the rules and workflow. Claude Code and Codex assisted with implementation, troubleshooting and verification.

The core scanning and assessment framework comes from Career Ops.

## 1. Why I Customised the Workflow

Different markets require different recruitment sources, search terms and eligibility checks. Keeping everything in one undifferentiated workflow made it harder to review relevant opportunities and maintain clear records.

During use, I also encountered:

- Duplicate listings across countries and recruitment aggregators.
- Relevant-sounding titles with unsuitable responsibilities.
- Inconsistent assessments of essential and preferred qualifications.
- Unavailable pages being mistaken for confirmed job closures.

The aim was to make the search easier to manage and its decisions easier to trace.

## 2. Independent China and Overseas Workflows

The two tracks follow a common process but use separate configurations and working records.

**China and overseas results are not merged into a combined inbox or application tracker.** Each track is assessed, tracked and reviewed separately.

```mermaid
flowchart TD
    A["Define search goals<br/>Create track-specific configurations"]

    subgraph CN["China track"]
        C1["Search China-track sources"]
        C2["Filter and verify listings"]
        C3["China job inbox"]
        C4["Assess fit and review evidence"]
        C5["User selects roles<br/>for further assessment or application"]
        C6["China application tracker"]
        C7["Review China-track results"]

        C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7
        C7 -.-> C1
    end

    subgraph OS["Overseas track"]
        O1["Search overseas sources"]
        O2["Filter and verify listings"]
        O3["Overseas job inbox"]
        O4["Assess fit and review evidence"]
        O5["User selects roles<br/>for further assessment or application"]
        O6["Overseas application tracker"]
        O7["Review overseas-track results"]

        O1 --> O2 --> O3 --> O4 --> O5 --> O6 --> O7
        O7 -.-> O1
    end

    A --> C1
    A --> O1

    classDef step fill:#EEEAFF,stroke:#9270DB,color:#24292F,stroke-width:1px;
    class A,C1,C2,C3,C4,C5,C6,C7,O1,O2,O3,O4,O5,O6,O7 step;
```

### How the records are separated

| Purpose | China track | Overseas track |
|---|---|---|
| Search configuration | `data/portals-cn.yml` | `portals.yml` |
| Job inbox | `data/pipeline-cn.md` | `data/pipeline.md` |
| Application tracker | `data/applications-cn.md` | `data/applications.md` |
| Scan statistics | `data/scan-runs-cn.tsv` | `data/scan-runs.tsv` |

Candidate facts and common assessment rules can be reused. Scan history is shared for duplicate detection, while each track retains its own results and application progress.

### Controls used

- `local/cn.sh` selects the China-specific files and separates its scan statistics.
- `local/guard-cn.mjs` catches some common commands that could write China updates into overseas records.
- Rule snapshots and a change log preserve the criteria used for each round.

The branches represent independent workflows. The current local setup runs scans sequentially because overlapping runs could mix shared scan statistics.

The same configuration pattern could be adapted to additional markets or career directions.

## 3. Recruitment-Source Extensions

With AI coding assistance, I implemented local parsing scripts and connected their output to the existing Career Ops scanner.

| Source | Approach |
|---|---|
| TikTok | Public recruitment API, filtered by target cities |
| SHEIN | Public job-listing API |
| Booking.com | Paginated public recruitment data |
| Zalando | Job links and locations extracted from recruitment pages |
| Revolut | Browser-based page reading, with a link-extraction fallback |

The scripts return listings in the format expected by Career Ops, allowing its existing filters and duplicate checks to process them.

These implementations reflect the websites at the time of use. Changes to recruitment interfaces may require maintenance.

## 4. Screening and Review Rules

The main purpose of the rules is to make decisions consistent and explainable.

| Check | Treatment |
|---|---|
| Outside the track’s scope | Exclude and record the reason |
| Essential qualification | Identify whether it is met, partly met or missing |
| Preferred experience | Record as a strength or gap, not an automatic barrier |
| Unclear information | Keep labelled as unverified |
| Unavailable original page | Do not assume the job is closed |

Initial screening uses weighted scores for experience match, career direction, location/work permission and compensation.

Essential-qualification limits prevent a high score in other dimensions from hiding a critical gap. A screening PASS identifies a role for further consideration; it is not an instruction to apply.

For configuration details and scoring rules, see [Search Configuration and Screening Rules](docs/screening-rules.md).

## 5. Examples of Checks and Corrections

### Correcting unsupported closure decisions

Two listings were initially classified as expired after their original pages became unavailable. The classifications were withdrawn and changed to “unverified,” because page failure alone did not establish that recruitment had ended.

### Separating failed scans from successful retries

In one China-track round, the first scan attempt failed because of network access. The successful retry was recorded separately, preventing a failed run reporting zero jobs from being interpreted as no available opportunities.

### Checking saved assessment records

That China round produced 79 initial assessments:

- 32 PASS.
- 19 MARGINAL.
- 28 FAIL.

The private project retained job descriptions, scoring inputs and assessment reasons. During case-study preparation on 10 December 2026, a separate check with Codex found no discrepancies in the saved calculations, score limits or categories.

This verifies record consistency, not job-matching accuracy. It does not establish that every judgement was manually confirmed or that the jobs remain open.

## 6. Tools and Repository Scope

| Tool or format | Use |
|---|---|
| YAML | Recruitment sources, keywords and search filters |
| Shell / Zsh | Track selection and scan-statistics separation |
| JavaScript / Node.js | Local parsing scripts, calculations and reporting |
| Playwright | Browser-based page reading |
| JSON / Markdown | Evidence records, assessment results and documentation |
| Claude Code / Codex | Assisted implementation, troubleshooting and verification |

This repository documents the workflow and selected configuration principles. It is not a complete installation package.

Personal profiles, CVs, application records and individual job assessments remain private.

Current limitations include subjective matching judgements, possible false exclusions from filters, batch-specific scripts and changing recruitment websites. Interview rates, offer rates and time savings were not measured.

## 7. Upstream Project and Attribution

Career Ops was created by Santiago Fernández de Valderrama and is available under the [MIT License](https://github.com/career-ops-hq/career-ops/blob/main/LICENSE).

The upstream project provides the core scanning, assessment and application-management capabilities. This case study describes my configurations, workflow customisations, local source extensions and review practices. Upstream features and automatic updates are not claimed as my original work.

Required copyright and licence notices must be retained when redistributing substantial upstream material. This is an independent personal project with no official affiliation or endorsement.

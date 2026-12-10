# AI-Assisted Job Screening: Search Configuration and Workflow Improvements

A personal case study based on the open-source [Career Ops](https://github.com/career-ops-hq/career-ops) tool.

## What Comes from Career Ops, and What I Changed

Career Ops provides job scanning, configurable search lanes, structured assessments, CV generation and application tracking.

I used these existing capabilities to organise my China and overseas searches, then adapted the configuration and supporting workflow to my requirements.

Career Ops provides job scanning, configurable search lanes, structured assessments, CV generation and application tracking.

**This case study focuses on configuring separate search tracks:** defining what each track searches for, directing results to the appropriate inbox and application tracker, and identifying which records remain shared.

Search tracks can be organised by country or region, role type, or career direction. Each can use different employers, keywords and screening criteria, making it easier to manage distinct searches and review their results separately.

I applied this approach to China and overseas searches, adapting the configuration and supporting workflow to my requirements. These two tracks serve as a practical example of the broader approach. Local recruitment-source parsers support the workflow but are not the main focus of this case study.

| Area | Upstream capability | My configuration or improvement |
|---|---|---|
| Search | Recruitment-source scanning and configurable filters | Market-specific employers, keywords, locations and eligibility rules |
| Multiple search lanes | Configurable paths for different search configurations and records | Separate China and overseas inboxes and application trackers |
| Recruitment sources | Provider framework and support for local parsers | Five local parsing scripts implemented with AI coding assistance |
| Record handling | Application tracking and reporting tools | A China-specific command wrapper, scan-statistics separation and checks for common cross-track writing mistakes |
| Assessment | Structured job evaluation | Explicit screening weights, essential-qualification limits and uncertainty rules |
| Review | Saved assessments and reports | Rule snapshots, batch-level evidence and corrections to unsupported job-status decisions |

I defined the requirements and made decisions about the configuration and workflow. Claude Code and Codex assisted with implementation, troubleshooting and verification.

**Focus:** Requirements analysis · Workflow configuration · Source integration · AI output review

## 1. Why I Customised the Workflow

Different markets require different recruitment sources, search terms and eligibility checks. Separate records made it easier to manage opportunities and review progress by market.

During use, I also encountered:

- Duplicate listings across countries and recruitment aggregators.
- Relevant-sounding titles with unsuitable responsibilities.
- Inconsistent treatment of essential and preferred qualifications.
- Unavailable pages being mistaken for confirmed job closures.

The aim was to make the search easier to manage and its decisions easier to trace.

## 2. China and Overseas Search Tracks

The two tracks follow a common process but use different search configurations, job inboxes and application trackers.

Their inboxes and application records are not merged. Each track is reviewed against its own search scope.

```mermaid
flowchart TD
    A["Shared candidate facts<br/>and common assessment rules"]

    subgraph CN["China track"]
        C1["Configure China sources<br/>and search criteria"]
        C2["Find and verify listings"]
        C3["China job inbox"]
        C4["Screen roles and assess fit"]
        C5["User selects roles for further<br/>assessment or application"]
        C6["China application tracker"]
        C7["Review China-track results"]

        C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7
        C7 -.-> C1
    end

    subgraph OS["Overseas track"]
        O1["Configure overseas sources<br/>and search criteria"]
        O2["Find and verify listings"]
        O3["Overseas job inbox"]
        O4["Screen roles and assess fit"]
        O5["User selects roles for further<br/>assessment or application"]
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

The branches represent separate workstreams, not complete data isolation or a guarantee of safe simultaneous execution.

### Separate records

| Purpose | China track | Overseas track |
|---|---|---|
| Main search configuration | `data/portals-cn.yml` | `portals.yml` |
| Job inbox | `data/pipeline-cn.md` | `data/pipeline.md` |
| Application tracker | `data/applications-cn.md` | `data/applications.md` |
| Scan statistics after separation | `data/scan-runs-cn.tsv` | `data/scan-runs.tsv` |

These are the main working files, not the complete storage layout.

Job descriptions, scoring records and configuration snapshots are also retained in folders for individual search rounds. Examples include:

- `data/scan-rounds/china-round2-2026-11-16/`
- `data/stage3/china-round2-2026-11-17/`
- `data/overseas-run-2026-11-12/`
- `data/scan-rounds/overseas-round3-2026-12-01/`

### Shared records and practical limits

The verified setup still shares scan history, report numbering, the reports directory, follow-up records and the status log.

Shared scan history supports duplicate detection, but it can also prevent a listing already found in one track from appearing in the other. The upstream documentation recommends separate scan histories when independent discovery is required.

The China wrapper separates statistics by checking rows added to a shared file during a command. Scans should therefore run sequentially with this implementation to avoid mixing their statistics.

## 3. Recruitment-Source Extensions

Using AI coding assistance, I implemented local parsers and connected their output to the existing scanner.

| Source | Approach |
|---|---|
| TikTok | Public recruitment API, filtered by target cities |
| SHEIN | Public job-listing API |
| Booking.com | Paginated public recruitment data |
| Zalando | Job links and locations extracted from recruitment pages |
| Revolut | Browser-based page reading, with a link-extraction fallback |

The scripts return listings in the format expected by Career Ops, allowing its existing filters and duplicate checks to process them.

These implementations reflect the websites at the time of use. Changes to recruitment interfaces may require maintenance.

## 4. Screening and Review

The rules distinguish:

- Clear exclusions from factors that affect suitability.
- Essential qualifications from preferred experience.
- Confirmed information from unresolved questions.

Weighted scoring helps prioritise roles. Essential-qualification limits prevent strengths in other areas from hiding a critical gap.

A screening PASS identifies a role for further consideration. The user decides whether to continue or apply.

For the configuration example and screening rules, see [Search Configuration and Screening Rules](docs/Search%20Configuration%20and%20Screening%20Rules.md).

## 5. Examples of Checks and Corrections

### Correcting unsupported closure decisions

Two listings were initially classified as expired after their original pages became unavailable. The classifications were withdrawn and changed to “unverified,” because page failure alone did not establish that recruitment had ended.

### Distinguishing failed scans from successful retries

In one China-track round, the first scan attempt failed because of network access. The successful retry was recorded separately, so a failed run reporting zero jobs would not be interpreted as no available opportunities.

### Checking saved assessment records

That round produced 79 initial assessments: 32 PASS, 19 MARGINAL and 28 FAIL.

During case-study preparation on 10 December 2026, a separate check with Codex found no discrepancies in the saved calculations, score limits or categories.

This verifies record consistency, not matching accuracy. It does not establish that every judgement was manually confirmed or that the jobs remain open.

## 6. Tools and Repository Scope

| Tool or format | Use |
|---|---|
| YAML | Recruitment sources, keywords and search filters |
| Shell / Zsh | Track selection and scan-statistics separation |
| JavaScript / Node.js | Local parsing scripts, calculations and reporting |
| Playwright | Browser-based page reading |
| JSON / Markdown | Evidence records, assessment results and documentation |
| Claude Code / Codex | Assisted implementation, troubleshooting and verification |

This repository documents the configuration and workflow. It is not a complete installation package.

Personal profiles, CVs, application records and individual job assessments remain private.

Current limitations include subjective matching judgements, possible false exclusions from filters, shared records, batch-specific scripts and changing recruitment websites. Interview rates, offer rates and time savings were not measured.

## 7. Upstream Project and Attribution

Career Ops was created by Santiago Fernández de Valderrama and is available under the [MIT License](https://github.com/career-ops-hq/career-ops/blob/main/LICENSE).

Multiple search lanes and the core scanning, assessment and application-management functions are upstream capabilities. My work described here concerns their configuration, local extensions and supporting workflow improvements.

Required copyright and licence notices must be retained when redistributing substantial upstream material. This is an independent personal project with no official affiliation or endorsement.

### References

- [Career Ops](https://github.com/career-ops-hq/career-ops)
- [Scripts Reference — including parallel search lanes](https://github.com/career-ops-hq/career-ops/blob/main/docs/SCRIPTS.md)
- [Data Contract — including external data-directory configuration](https://github.com/career-ops-hq/career-ops/blob/main/DATA_CONTRACT.md)

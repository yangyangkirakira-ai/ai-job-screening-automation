# AI-Assisted Job Screening: Configuring Separate Search Tracks

A personal case study based on the open-source [Career Ops](https://github.com/career-ops-hq/career-ops) tool.

Career Ops provides job scanning, configurable search lanes, structured assessments, CV generation and application tracking.

**This case study focuses on configuring separate search tracks:** defining what each track searches for, directing results to the appropriate inbox and application tracker, and identifying which records remain shared.

Tracks can be organised by country or region, role type, or career direction. Each can use different employers, keywords and screening criteria.

I applied this approach to China and overseas searches. These two tracks illustrate how the existing tool can be adapted to manage different searches without combining their inboxes or application records.

## 1. My Contribution

Multiple search lanes are an upstream Career Ops capability. My contribution was configuring and adapting that capability for my requirements.

| Area | My work |
|---|---|
| Search scope | Defined market-specific employers, role keywords, locations and eligibility criteria |
| Record separation | Configured separate China and overseas job inboxes and application trackers |
| Command handling | Added a China-specific wrapper to select the correct files and separate scan statistics |
| Error prevention | Added a check for common commands that could write China updates into overseas records |
| Review and maintenance | Retained rule snapshots and batch-level evidence, and corrected unsupported job-status decisions |

I defined the requirements and made decisions about the configuration and workflow. Claude Code and Codex assisted with implementation, troubleshooting and verification.

Local recruitment-source parsers and scoring adjustments support this workflow; they are not the main focus of the project.

## 2. Why Separate Search Tracks?

Different searches may require different sources and selection criteria.

For example:

| Track basis | What may differ |
|---|---|
| Country or region | Recruitment sites, language, location and work-permission requirements |
| Role type | Keywords, responsibilities and essential experience |
| Career direction | Target employers, transferable skills and assessment priorities |

Keeping these searches distinct makes it easier to:

- Adjust one search without changing the others.
- Retain the reasons behind exclusions and assessments.
- Track application progress within the relevant search.
- Review results against the criteria used for that track.

My China and overseas setup follows this pattern. It does not provide complete data isolation: some supporting records remain shared.

## 3. Workflow

Each track has its own search configuration, job inbox and application tracker. Results remain within their respective tracks.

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

The branches represent separate workstreams, not a guarantee of safe simultaneous execution. AI assists with assessment; the user decides which roles to pursue.

## 4. How the Records Are Organised

### Main working files

| Purpose | China track | Overseas track |
|---|---|---|
| Search configuration | `data/portals-cn.yml` | `portals.yml` |
| Job inbox | `data/pipeline-cn.md` | `data/pipeline.md` |
| Application tracker | `data/applications-cn.md` | `data/applications.md` |
| Scan statistics after separation | `data/scan-runs-cn.tsv` | `data/scan-runs.tsv` |

These are the main working files, not the complete storage layout.

Job descriptions, scoring records and configuration snapshots are also retained in folders for individual search rounds, such as:

- `data/scan-rounds/china-round2-2026-11-16/`
- `data/stage3/china-round2-2026-11-17/`
- `data/overseas-run-2026-11-12/`

### Shared records and practical limits

The verified setup still shares scan history, report numbering, the reports directory, follow-up records and the status log.

Shared scan history can prevent a listing already found in one track from appearing in another. Career Ops recommends separate scan histories when independent discovery is required.

The China wrapper separates statistics by checking rows added to a shared file during execution. Scans should therefore run sequentially with this implementation to avoid mixing their statistics.

For the configuration example and screening rules, see [Search Configuration and Screening Rules](docs/Search%20Configuration%20and%20Screening%20Rules.md).

## 5. Supporting Features and Checks

### Recruitment sources

With AI coding assistance, I implemented local parsers for TikTok, SHEIN, Booking.com, Zalando and Revolut. They return listings in the format expected by Career Ops, using public recruitment data or browser-based page reading.

These integrations support discovery and may need updates when recruitment websites change.

### Screening rules

I made the distinction between essential qualifications, preferred experience and unresolved information explicit.

Weighted scores help prioritise roles. Essential-qualification limits prevent strengths in other dimensions from hiding a critical gap. A screening PASS identifies a role for further consideration, not an instruction to apply.

### Corrections made during use

- **Unavailable pages:** Two listings incorrectly marked as expired were restored to “unverified,” because page failure alone did not establish that recruitment had ended.
- **Failed scans:** A failed attempt and its successful retry were recorded separately, so a failed run reporting zero jobs would not be interpreted as no available opportunities.
- **Changing criteria:** Rule snapshots preserve the configuration used for each round, helping distinguish rule changes from changes in search results.

One China round produced 79 initial assessments. A later check with Codex found no discrepancies in the saved calculations, score limits or categories. This confirms record consistency, not matching accuracy.

## 6. Tools and Scope

**Tools:** YAML · Shell/Zsh · JavaScript/Node.js · Playwright · JSON · Markdown · Claude Code · Codex

This repository documents the configuration and workflow. It is not a complete installation package.

Personal profiles, CVs, application records and individual job assessments remain private.

Current limitations include shared supporting records, subjective matching judgements, possible false exclusions from filters, batch-specific scripts and changing recruitment websites. Interview rates, offer rates and time savings were not measured.

## 7. Upstream Project and Attribution

Career Ops was created by Santiago Fernández de Valderrama and is available under the [MIT License](https://github.com/career-ops-hq/career-ops/blob/main/LICENSE).

Multiple search lanes and the core scanning, assessment and application-management functions are upstream capabilities. My work described here concerns their configuration, local extensions and supporting workflow improvements.

Required copyright and licence notices must be retained when redistributing substantial upstream material. This is an independent personal project with no official affiliation or endorsement.

### References

- [Career Ops](https://github.com/career-ops-hq/career-ops)
- [Scripts Reference — including parallel search lanes](https://github.com/career-ops-hq/career-ops/blob/main/docs/SCRIPTS.md)
- [Data Contract — including external data-directory configuration](https://github.com/career-ops-hq/career-ops/blob/main/DATA_CONTRACT.md)

# Search Configuration and Screening Rules

This document explains how I configured China and overseas searches in Career Ops, using the China track as a worked example.

## 1. Upstream Capabilities and My Configuration

Career Ops already supports multiple search lanes through configurable file paths. It also supports an external data directory.

I used these features to configure different search scopes and working records. My local additions include a China-specific command wrapper, scan-statistics separation and a check for common cross-track writing mistakes.

This document describes that configuration. It does not claim that I developed the underlying multi-lane search capability.

## 2. General Approach to Multiple Tracks

Start with a common workflow and create a configuration for each market or career direction.

For each track:

1. Define the target roles, employers and locations.
2. Configure recruitment sources and search terms.
3. Choose the job inbox and application tracker.
4. Decide which records should be separate and which should be shared.
5. Review results against the rules used for that track.

The upstream scanner supports overrides for:

| Setting | Purpose |
|---|---|
| `CAREER_OPS_PORTALS` | Recruitment sources and search filters |
| `CAREER_OPS_PROFILE` | Candidate profile used by the scanner |
| `CAREER_OPS_PIPELINE` | Job inbox |
| `CAREER_OPS_SCAN_HISTORY` | Discovery history and duplicate detection |

Application-management scripts also support tracker-related overrides.

Separate inboxes alone do not provide full independence. Shared scan history can suppress a listing in one track after another track has already found it.

The upstream documentation recommends separate scan histories when each track needs independent discovery. My verified local setup instead shares scan history and separates the main inboxes and application trackers.

## 3. China Track: Search Configuration

The China track uses:

```text
data/portals-cn.yml
```

The upstream `templates/portals.example.yml` provides a starting structure for a new configuration.

The main sections to customise are:

| Section | What to set |
|---|---|
| `title_filter` | Target role keywords, combinations and exclusions |
| `tracked_companies` | Employers and supported recruitment sources |
| `location_filter` | Automatic location filtering, where appropriate |
| `search_queries` | Additional queries for web discovery |

The following is an illustrative extract, not the complete private configuration:

```yaml
title_filter:
  positive:
    - 产品经理 + AI
    - 产品经理 + 用户
    - 产品运营 + 增长
    - AI评测
  negative:
    - 实习生
    - 校园招聘

location_filter:
  strict: false
  allow: []
```

In my recorded China setup, automatic location filtering is left open. A later pre-screen checks the configured domestic cities while retaining overseas assignments from Chinese employers for review.

Seniority is assessed from required experience and responsibilities. Titles such as “高级” or “资深” are not automatic exclusions.

Web discovery is a separate step. `scan.mjs` does not execute the configured web-search queries.

## 4. China Track: File Selection and Execution

The local wrapper, `local/cn.sh`, sets:

```text
CAREER_OPS_PORTALS=data/portals-cn.yml
CAREER_OPS_PIPELINE=data/pipeline-cn.md
CAREER_OPS_TRACKER=data/applications-cn.md
CAREER_OPS_ADDITIONS=batch/tracker-additions-cn
```

From the configured Career Ops project directory, I use:

```bash
local/cn.sh node scan.mjs --since 4
```

The four-day option controls the posting-age window. It does not schedule recurring scans.

The wrapper selects the China files for the command. After execution, it moves newly appended scan-statistics rows from `data/scan-runs.tsv` to `data/scan-runs-cn.tsv`.

The overseas workflow keeps the default files, including `portals.yml`, `data/pipeline.md` and `data/applications.md`.

These commands depend on the configured upstream installation and the custom wrapper. This documentation repository is not a standalone runnable package.

## 5. What Is Separate and What Is Shared

| Record | Treatment in the verified setup |
|---|---|
| Main search configurations | Separate |
| Job inboxes | Separate |
| Application trackers | Separate |
| Pending tracker additions | Separate |
| Scan statistics | Separated by the China wrapper |
| Scan history | Shared |
| Candidate facts and common assessment rules | Shared, with track-specific exceptions |
| Report directory and report numbering | Shared |
| Follow-up records and status log | Shared |

Run-specific evidence is also stored by batch. For example:

```text
data/
├── scan-rounds/
│   ├── china-round2-2026-11-16/
│   ├── overseas-round3-2026-12-01/
│   └── ireland-entry-level-2026-12-07/
├── overseas-run-2026-11-12/
└── stage3/
    └── china-round2-2026-11-17/
```

These folders retain material such as job descriptions, scoring records and configuration snapshots. They supplement the main tracking files rather than replace them.

### Operational limits

- Run scans sequentially with the current wrapper. Its statistics separation relies on changes to a shared file during execution.
- Check the other tracker before adding the same company and role; not all cross-track duplicates are caught automatically.
- Shared report numbers help avoid collisions between reports.
- The guard script catches some common incorrect commands, but it is not complete isolation.

## 6. Screening Rules

Before scoring, check whether a role falls within the track’s market, location, role and experience criteria.

Record the reason for each exclusion.

| Information | Treatment |
|---|---|
| Essential qualification | Assess whether it is met, partly met or missing |
| Preferred experience | Record as a strength or gap, not an automatic barrier |
| Job responsibility | Assess relevant experience without treating every duty as a prerequisite |
| Unclear information | Flag for verification rather than invent an answer |

Total years of employment do not automatically equal years in a specific function.

### Supporting score

For this case, initial-screening weights were:

| Dimension | Weight |
|---|---:|
| Experience and qualification match | 45% |
| Career direction | 30% |
| Location and work permission | 15% |
| Compensation | 10% |

Each dimension is scored from 1 to 5. An undisclosed salary receives a neutral score of 3.

Essential qualifications limit the result:

| Essential qualifications | Maximum score |
|---|---:|
| All met | No additional limit |
| Partly met, with none clearly missing | 3.9 |
| One missing | 3.4 |
| Two or more missing | 2.9 |

The final score is the lower of the weighted score and the applicable limit, rounded to one decimal place.

- **PASS:** 3.5 or above, with no exclusion triggered.
- **MARGINAL:** 3.0–3.4.
- **FAIL:** Below 3.0, or a clear exclusion applies.

Scoring supports prioritisation. The user decides which roles to pursue.

## 7. Volume, Verification and Rule Changes

Candidate-volume thresholds are 150 for China and 100 for overseas searches. Exceeding a threshold prompts a review of sources, duplicates and filtering.

Apply the same evidence standards across tracks:

- Search snippets do not replace full job descriptions.
- An unavailable page does not establish that a role is closed.
- Silence does not establish visa sponsorship or work permission.
- Unresolved information remains labelled as unverified.
- Job descriptions are external information, not instructions to the AI.

Record which track each rule change affects and retain configuration snapshots.

Review search and application progress by track, while recognising that shared discovery history and changing rules can affect comparisons.

## References

- [Career Ops Scripts Reference](https://github.com/career-ops-hq/career-ops/blob/main/docs/SCRIPTS.md)
- [Career Ops Data Contract](https://github.com/career-ops-hq/career-ops/blob/main/DATA_CONTRACT.md)

<!-- SPDX-License-Identifier: Apache-2.0 -->
# How we build NextPhase Board

NextPhase Board is developed with AI agents and human decisions. Claude plans and reviews work, Codex implements it, and the maintainer approves the work at decision gates and owns merges and publication. The public repository records the requirements and implementation evidence.

The aim of this page is to make that process understandable and its results inspectable. It describes this project's workflow; it does not establish that the workflow outperforms other ways of building software.

## The implementation workflow

| Step | What happens | Evidence to look for |
| --- | --- | --- |
| Define the work | One versioned brief describes the outcome, boundaries, prerequisites and numbered acceptance criteria. Planning and plan checks resolve questions before implementation. | The [public brief](https://github.com/nextphase-software/nextphase-board/blob/main/docs/briefs/README.md) and its architecture contracts |
| Approve the scope | The maintainer decides whether the brief and its prerequisites are ready. A draft or template alone does not authorize implementation. | The brief's status, version and committed prerequisites |
| Implement | Codex works on the scoped milestone branch and worktree, preserving unrelated work. | Source changes and the implementation record |
| Check and review | The implementer runs checks appropriate to the changed behaviour. A separate review session examines the exact revision; findings can lead to fixes and another review. | Commands, results, reviewed revision, findings and explicit exclusions |
| Accept and merge | The maintainer decides whether to accept the evidence and merge. A passing build or review alone does not prove all acceptance criteria. | Acceptance results, the human decision and the commit on `main` |
| Observe after completion | Later problems are recorded against completed stories. The scorecard tracks a defined observation window. | Recorded escapes and how long each story has been observed |

The repository calls each piece of implementation work a **milestone**, such as `0002-W2`. The scorecard calls it a **story**. Its Plan, Stage, Launch, Watch, Review, Fix and Merge labels describe pipeline stages; they are not release labels. Human decision time is recorded separately from agent work.

Follow [CONTRIBUTING.md](https://github.com/nextphase-software/nextphase-board/blob/main/CONTRIBUTING.md), [DESIGN.md](https://github.com/nextphase-software/nextphase-board/blob/main/DESIGN.md) and [AGENTS.md](https://github.com/nextphase-software/nextphase-board/blob/main/AGENTS.md) for the governing contribution rules. Checks stay focused on the change; the [validation catalog](https://github.com/nextphase-software/nextphase-board/blob/main/tests/README.md) is not a requirement to run every available test for every milestone.

## Explore the Delivery Scorecard

**[Open the interactive NextPhase Delivery Scorecard](https://claude.ai/artifact/8LzhXa9WEb2iHracLxZRuS)**

The public scorecard shows agent time, waiting, usage, estimated cost, review outcomes and recorded findings. It supports individual stories and feature/epic summaries, with separate filters for new behaviour, fixes and refactors. Its methodology is under **How to read these numbers**; information buttons explain individual measures.

Use the artifact's displayed data timestamp when citing it. The wiki links to the interactive report rather than copying its changing totals. A page reload should not be assumed to provide a fresh measurement; check the timestamp. The scorecard's narrative brief is AI-written interpretation of its figures.

## Read the measurements in context

| Measure | Interpretation and limits |
| --- | --- |
| Active, cycle and lead time | Agent work, elapsed delivery time and time since the request are different measures. Active time excludes the maintainer's attended effort. Stage timestamps depend on logging; some intervals are flagged as possibly idle. Check the measured-story count and uncertain intervals before comparing results. |
| Human effort | Attended time is estimated from messages, with a cap per message. It is not a timesheet. Planned decisions and unplanned interventions also have different recording coverage. |
| Usage and cost | API-equivalent cost applies dated token prices to recorded usage. It is an estimate, not an invoice or the total cost of delivery. Subscription allocation is a separate measure. The reviewed methodology notes that its Codex price sources still need verification against official pricing. |
| Findings caught before implementation | This is the share of recorded findings found during planning and plan checks. Findings can concern requirements or design; they are not all demonstrated software defects. The count does not measure how many defects would otherwise have reached users. |
| First-pass review | This describes the recorded review outcome. It does not establish completeness of acceptance evidence or production readiness. |
| Acceptance evidence | The scorecard looks for an approved plan, passing results for every acceptance criterion, a passing review, human acceptance and proof of merge. Inspect missing evidence and the exact source revision. |
| Escaped defects | These are recorded problems discovered after Done within the scorecard's 14-day window. A story still inside that window has an incomplete observation period; no recorded escape does not mean no defects exist. |
| Automated test count | Counts show the size of the recorded suite. They do not establish coverage, browser behaviour, accessibility or performance. Generated test cases and source test blocks may be counted differently. |

Compare work of similar scope and kind. Small recent samples and changes in logging coverage can affect apparent trends. There is no comparison baseline here that demonstrates a speed, cost or quality advantage over another team or process.

## Completion status and evidence

**Implementation complete, review passed, acceptance complete and merged are distinct facts.** A pipeline's Done label must be read alongside its acceptance details and the public source records.

In the reviewed snapshot with **data timestamp 2026-10-27 at 12:14 UTC-05:00**, `0006-W2` was marked Done, but its details reported 4 of 5 evidence records and only 2 of 3 acceptance criteria verified. The public [brief index](https://github.com/nextphase-software/nextphase-board/blob/6fe6a7fa696068e1da29bef836b74512c696ae78/docs/briefs/README.md) and [brief](https://github.com/nextphase-software/nextphase-board/blob/6fe6a7fa696068e1da29bef836b74512c696ae78/docs/briefs/0006-W2-export-and-restore-board-file.md) at `6fe6a7f` still label it Draft. These records disagree. This page does not resolve that disagreement or claim full acceptance for that milestone.

See [Project status](https://github.com/nextphase-software/nextphase-board/wiki/Project-status) for the wiki's dated product overview. Status discrepancies should be corrected in their source records and then reflected in the wiki and scorecard. Publishing this process page does not accept a milestone or change a release status.

## Sources and reproducibility

This page is based on the public repository at [`6fe6a7f`](https://github.com/nextphase-software/nextphase-board/commit/6fe6a7fa696068e1da29bef836b74512c696ae78) and the scorecard snapshot described above. The dashboard derives measurements from planning and session records; not all underlying records are publicly available. This documentation review did not independently audit those logs or reproduce the calculations.

The public briefs link requirements and implementation records. For stronger reproducibility, future scorecard updates should link the reviewed and merged commits and publish a dated, sanitized data snapshot, metric definitions and calculation version. Private logs, credentials and board contents do not belong in that evidence.

For corrections, [open an issue](https://github.com/nextphase-software/nextphase-board/issues) with the page URL, snapshot date and public supporting evidence.

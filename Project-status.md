<!-- SPDX-License-Identifier: Apache-2.0 -->
# Project status

**Snapshot: 2026-10-27**, based on public `main` at [`6fe6a7f`](https://github.com/nextphase-software/nextphase-board/commit/6fe6a7fa696068e1da29bef836b74512c696ae78). There are no published releases or supported application versions yet. The current build is an early single-user local preview.

“Implemented” below follows the [public brief index at this revision](https://github.com/nextphase-software/nextphase-board/blob/6fe6a7fa696068e1da29bef836b74512c696ae78/docs/briefs/README.md). It does not claim that every manual acceptance check has passed. The README still records full milestone acceptance and independent implementation review as pending; consult each brief's implementation record for the exact evidence and exclusions.

## In the development build

| Area | Implemented scope | Briefs |
| --- | --- | --- |
| Capture and persistence | Sticky notes and text; explicit local save/reopen; unnamed-board editing | 0001-W1, 0001-W14 |
| Editing | Undo/redo, duplicate/delete, text growth, colours, text styles and selected-text formatting | 0001-W2, W4, W5, W6, W26 |
| Canvas navigation | Pan and pointer-centred zoom | 0001-W13 |
| Arrangement | Multiple selection, movement, resizing, alignment, ordering, groups and copy/paste | 0001-W7–W11 |
| Sections | Named sections containing ideas | 0002-W1 |
| Shapes | Squares and circles with text, fill and border controls | 0002-W4 |
| Connections | Labelled connectors between ideas | 0002-W2 |

The [brief index](https://github.com/nextphase-software/nextphase-board/blob/main/docs/briefs/README.md) links each milestone and its versioned requirements, including structural work.

## Draft work

[0006-W2 v1 — Export and restore a local Board file](https://github.com/nextphase-software/nextphase-board/blob/6fe6a7fa696068e1da29bef836b74512c696ae78/docs/briefs/0006-W2-export-and-restore-board-file.md) is marked **Draft** in the public brief index. It proposes `.nextboard` export/import and switching among multiple boards in one browser. It is not part of the current preview. This wiki makes no delivery-date commitment.

## Current limits

- One user and one saved board per browser profile and address.
- Browser storage only; no backup/export/import in the current build.
- No accounts, sharing, synchronization or simultaneous collaboration.
- Local use at `127.0.0.1:4173`; no supported network, container or hosted deployment.
- Chrome and Safari are the documented browser targets. Verification results depend on the recorded source revision and checks actually run.

The broader project aims at a collaborative visual workspace. That direction does not imply team features are available today.

## Follow progress

Read [How we build NextPhase Board](https://github.com/nextphase-software/nextphase-board/wiki/How-we-build-NextPhase-Board) for the implementation workflow and the public Delivery Scorecard. That page records a discrepancy between the scorecard's Done label for `0006-W2` and the draft status in the public brief records at this snapshot; the scorecard label alone does not establish full acceptance.

Use the [public briefs](https://github.com/nextphase-software/nextphase-board/tree/main/docs/briefs), [issues](https://github.com/nextphase-software/nextphase-board/issues), [pull requests](https://github.com/nextphase-software/nextphase-board/pulls) and [releases](https://github.com/nextphase-software/nextphase-board/releases) for updates. This page is a dated overview; the repository's versioned records provide the detailed history.

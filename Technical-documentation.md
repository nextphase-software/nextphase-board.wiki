<!-- SPDX-License-Identifier: Apache-2.0 -->
# Technical documentation

The public application repository contains the versioned engineering documentation. Use the wiki to find it and the linked contracts for exact requirements.

| Resource | Purpose |
| --- | --- |
| [README](https://github.com/nextphase-software/nextphase-board/blob/main/README.md) | Project entry point and local commands |
| [Try and test Board](https://github.com/nextphase-software/nextphase-board/blob/main/docs/guides/try-board.md) | Installation, feature walkthrough and optional checks |
| [Implementation brief index](https://github.com/nextphase-software/nextphase-board/blob/main/docs/briefs/README.md) | Milestone IDs, versions, status and requirements |
| [Architecture index](https://github.com/nextphase-software/nextphase-board/blob/main/docs/architecture/README.md) | Contract versions and which work introduced them |
| [Toolchain and dependencies](https://github.com/nextphase-software/nextphase-board/blob/main/docs/architecture/0001-toolchain-v1.md) | Exact runtime, build inputs and license boundaries |
| [Validation catalog](https://github.com/nextphase-software/nextphase-board/blob/main/tests/README.md) | Available checks and their evidence limits |
| [Engineering standards](https://github.com/nextphase-software/nextphase-board/blob/main/DESIGN.md) | Interaction, persistence, security and provenance guardrails |
| [Contributing](https://github.com/nextphase-software/nextphase-board/blob/main/CONTRIBUTING.md) | Contribution and review workflow |
| [Security policy](https://github.com/nextphase-software/nextphase-board/blob/main/SECURITY.md) | Reporting security concerns |

## Current accepted contracts

For the public source snapshot on [Project status](https://github.com/nextphase-software/nextphase-board/wiki/Project-status), the accepted contract chain includes [document v7](https://github.com/nextphase-software/nextphase-board/blob/main/docs/architecture/0001-document-v7.md), [storage v1](https://github.com/nextphase-software/nextphase-board/blob/main/docs/architecture/0001-storage-v1.md), [interaction v19](https://github.com/nextphase-software/nextphase-board/blob/main/docs/architecture/0001-interaction-v19.md) and [web modules v17](https://github.com/nextphase-software/nextphase-board/blob/main/docs/architecture/0001-web-modules-v17.md).

The architecture index also lists proposed successors for draft 0006-W2. A newer filename alone does not make a contract accepted. Read the governing brief and its status before using it for implementation.

## Runtime and storage boundary

The local server delivers a browser application. Board data is stored in the browser through IndexedDB; it is not stored by that server. A writer lock prevents a second tab from editing the same saved board simultaneously.

The accepted toolchain uses React for DOM controls, Konva/react-konva for canvas drawing and Yjs for the specified in-memory transaction adapter. Yjs's presence does not provide network collaboration: no provider, accounts or synchronization service is part of this increment.

See [Getting started](https://github.com/nextphase-software/nextphase-board/wiki/Getting-started) for supported local use and [Project status](https://github.com/nextphase-software/nextphase-board/wiki/Project-status) for current product limits.

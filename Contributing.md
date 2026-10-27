<!-- SPDX-License-Identifier: Apache-2.0 -->
# Contributing

Feedback, documentation improvements and focused implementation contributions help develop NextPhase Board. Start with the repository's [CONTRIBUTING.md](https://github.com/nextphase-software/nextphase-board/blob/main/CONTRIBUTING.md), [DESIGN.md](https://github.com/nextphase-software/nextphase-board/blob/main/DESIGN.md) and [AGENTS.md](https://github.com/nextphase-software/nextphase-board/blob/main/AGENTS.md).

## Report a bug

Open a [GitHub issue](https://github.com/nextphase-software/nextphase-board/issues) with:

- Your source revision (`git rev-parse --short HEAD`).
- Browser/version, operating system and relevant Node/npm versions.
- Steps to reproduce using made-up board content.
- What you expected and what happened.
- Relevant error messages and checks you actually ran.

Use synthetic content in descriptions and screenshots. Keep private board contents, credentials and personal data out of public reports.

For a security concern, follow [SECURITY.md](https://github.com/nextphase-software/nextphase-board/blob/main/SECURITY.md). Use private vulnerability reporting if enabled; otherwise ask a maintainer for a private channel without posting exploit details or sensitive information.

## Work on an implementation

Implementation follows one current, versioned [brief](https://github.com/nextphase-software/nextphase-board/blob/main/docs/briefs/README.md) and its committed public prerequisites. Keep work on a dedicated milestone branch and worktree based on committed `main`, preserve unrelated work and use Conventional Commits. The maintainer owns merges and publication.

Use the pinned toolchain. Add no framework, dependency or service without the governing brief and architecture contracts. Keep license and attribution notices intact.

Run only the smallest checks needed for the changed behaviour. Documentation-only changes need diff and link review, not application tests or builds. The [validation catalog](https://github.com/nextphase-software/nextphase-board/blob/main/tests/README.md) describes available coverage; broader testing needs explicit maintainer instruction. Record commands, results, source revision and unverified checks accurately.

## Improve this wiki

Report a documentation issue with the page URL and proposed correction. Wiki content lives in the separate `nextphase-board.wiki.git` repository; it is not included in an application repository clone.

Keep these pages as an accessible introduction. Detailed implementation requirements and architecture contracts belong in the versioned application repository. When updating the wiki, check the public source revision, distinguish implemented features from drafts and update the dated status snapshot. Changes to these pages do not mark a milestone accepted.

## License

NextPhase Board is [Apache-2.0 licensed](https://github.com/nextphase-software/nextphase-board/blob/main/LICENSE). Contributions submitted for inclusion use that license unless explicitly stated otherwise. Preserve the project's [NOTICE](https://github.com/nextphase-software/nextphase-board/blob/main/NOTICE) and applicable third-party attribution.

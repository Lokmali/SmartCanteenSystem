# Smart Canteen development progress

## Release checkpoint

| Checkpoint | Version and tag | Commit | Evidence |
| --- | --- | --- | --- |
| Last release verified before this update | [v0.0.5](https://github.com/SmartCanteenSystem/SmartCanteenSystem/tree/v0.0.5) | [`2069889b5bcd365f77a7ab19fadb002a05489c62`](https://github.com/SmartCanteenSystem/SmartCanteenSystem/commit/2069889b5bcd365f77a7ab19fadb002a05489c62) | [Release evidence for #9](https://github.com/SmartCanteenSystem/SmartCanteenSystem/issues/9#issuecomment-7387661706) |
| Release introducing the micro-version issue form | [v0.0.6](https://github.com/SmartCanteenSystem/SmartCanteenSystem/tree/v0.0.6) | [Resolve the tagged merge SHA on GitHub](https://api.github.com/repos/SmartCanteenSystem/SmartCanteenSystem/commits/v0.0.6) | [Issue #11 and final verification](https://github.com/SmartCanteenSystem/SmartCanteenSystem/issues/11) |

Use v0.0.6 as the verified checkpoint once the remote tag matches the merged PR and issue #11 is closed with passing CI evidence. The issue's closing comment records the full merge SHA.

## Completed versions and evidence

| Tag | Delivered | Merge commit | Verification |
| --- | --- | --- | --- |
| [v0.0.1](https://github.com/SmartCanteenSystem/SmartCanteenSystem/tree/v0.0.1) | Contributor instructions and the pull request docs check. | [a607a79](https://github.com/SmartCanteenSystem/SmartCanteenSystem/commit/a607a793644add3d46236b1d46c4ea40d26d477a) | [Issue #1](https://github.com/SmartCanteenSystem/SmartCanteenSystem/issues/1#issuecomment-7386744464) · [PR #2](https://github.com/SmartCanteenSystem/SmartCanteenSystem/pull/2) · [CI](https://github.com/SmartCanteenSystem/SmartCanteenSystem/actions/runs/47163801728/job/144458222001) |
| [v0.0.2](https://github.com/SmartCanteenSystem/SmartCanteenSystem/tree/v0.0.2) | Backlog of 300 micro-versions, each with a goal and acceptance check. | [0d7700d](https://github.com/SmartCanteenSystem/SmartCanteenSystem/commit/0d7700d449b2d28a978b6bfecd81c194b6d0407b) | [Issue #3](https://github.com/SmartCanteenSystem/SmartCanteenSystem/issues/3#issuecomment-7387014914) · [PR #4](https://github.com/SmartCanteenSystem/SmartCanteenSystem/pull/4) · [CI](https://github.com/SmartCanteenSystem/SmartCanteenSystem/actions/runs/47165809815/job/144465459413) |
| [v0.0.3](https://github.com/SmartCanteenSystem/SmartCanteenSystem/tree/v0.0.3) | Resumable progress record and release verification instructions. | [e90a67c](https://github.com/SmartCanteenSystem/SmartCanteenSystem/commit/e90a67c9c2a336348c7a878144a171fe8f8310fe) | [Issue #5](https://github.com/SmartCanteenSystem/SmartCanteenSystem/issues/5#issuecomment-7387374610) · [PR #6](https://github.com/SmartCanteenSystem/SmartCanteenSystem/pull/6) · [CI](https://github.com/SmartCanteenSystem/SmartCanteenSystem/actions/runs/47166984286/job/144469658201) |
| [v0.0.4](https://github.com/SmartCanteenSystem/SmartCanteenSystem/tree/v0.0.4) | Release-by-release changelog. | [0546199](https://github.com/SmartCanteenSystem/SmartCanteenSystem/commit/0546199ccb0fe3777254514a3887a8b814c7fb82) | [Issue #7](https://github.com/SmartCanteenSystem/SmartCanteenSystem/issues/7#issuecomment-7387525162) · [PR #8](https://github.com/SmartCanteenSystem/SmartCanteenSystem/pull/8) · [CI](https://github.com/SmartCanteenSystem/SmartCanteenSystem/actions/runs/47169158620/job/144477428834) |
| [v0.0.5](https://github.com/SmartCanteenSystem/SmartCanteenSystem/tree/v0.0.5) | Project README with scope, current capabilities, and planning links. | [2069889](https://github.com/SmartCanteenSystem/SmartCanteenSystem/commit/2069889b5bcd365f77a7ab19fadb002a05489c62) | [Issue #9](https://github.com/SmartCanteenSystem/SmartCanteenSystem/issues/9#issuecomment-7387661706) · [PR #10](https://github.com/SmartCanteenSystem/SmartCanteenSystem/pull/10) · [CI](https://github.com/SmartCanteenSystem/SmartCanteenSystem/actions/runs/47170119527/job/144480835663) |

See [CHANGELOG.md](CHANGELOG.md) for what each version delivered.

## Project status and pending decisions

The repository has contributor instructions, a version backlog, and a GitHub Actions check for project documentation. Application development is still planned. The v0.0.90 target is a working registration, login, JWT, and menu demo with administrator catalog management, PostgreSQL, and Flyway. The roadmap places cart and order processing after submission. [Project instructions](AGENTS.md) · [Version backlog](TODO.md)

| Pending decision | When to resolve it |
| --- | --- |
| Obtain the college rubric, submission format, deadline, and evaluator environment. | Before claiming rubric coverage or finalizing the demo setup. |
| Confirm how customer type is declared, how the first administrator is privately provisioned, and how menu prices and availability are presented. | Before the corresponding identity and catalog issues. |
| Select a deployment target and authorize any external accounts. | When deployment or integrations enter scope. Cloudflare Pages, Render, and Supabase are candidates. |

Verified payment is required before an order may enter the kitchen. Preserve the approved cash OTP procedure, including its recipient and delivery channel. If those details are unavailable when delivery work begins, retrieve the owner's decision before implementing it. [Payment and kitchen rules](AGENTS.md#payment-and-kitchen-rules)

## Next version and exact action

The next planned version is **v0.0.7 — Add the bug issue form**. Wait for owner authorization, verify the v0.0.6 release evidence, then check for an existing v0.0.7 issue. If absent, use the micro-version form to open one. The bug form should collect reproduction steps, expected and actual results, impact, and regression evidence. [Backlog](TODO.md)

## Resume in a new Codex session

1. Read [AGENTS.md](AGENTS.md) and the relevant row in [TODO.md](TODO.md). Inspect the working tree and current branch before changing anything.
2. Compare the release receipt with GitHub. Confirm the issue is closed as completed, the linked PR merged into `main`, and the docs check passed on its final head. Compare the PR's merge SHA with the remote tag SHA. For this release, run `git ls-remote --refs origin refs/tags/v0.0.6` and compare the result with issue #11. Later commits on `main` can follow a valid tag.
3. If a release is interrupted, resume at its first unverified step. For v0.0.6, find the PR through issue #11 or branch `docs/v0.0.6-micro-version-form`. Check existing CI, merge, and tag state before retrying. Record any mismatch and investigate before closing the issue.
4. At each handoff, update the following fields using verified evidence. Start the next version only with the owner's authorization.

| Handoff field | What to record |
| --- | --- |
| Last verified release | Version, remote tag, full merge SHA, and issue evidence link. |
| Active work | Authorized version, issue, branch, PR, and first unfinished workflow step, or “none” after closure. |
| Verification | Checks performed, CI link and tested revision, plus any remaining blocker. |
| Next action | One concrete action, pending decision, and any authorization needed. |

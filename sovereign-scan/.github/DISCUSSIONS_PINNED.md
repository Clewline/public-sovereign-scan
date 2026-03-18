# Welcome to clewline-scan — start here

If you've arrived from KubeCon Amsterdam 2026, welcome. This is the right place.

## What this project is

An open source CLI that verifies whether a Kubernetes cluster technically
satisfies EU AI Act Articles 9–17. Not a documentation tool. Not a policy
generator. A tool that reads your cluster and tells you whether the controls
are actually there.

## The three most useful things you can do right now

1. **Star the repo** if you want to track progress.

2. **Read the Article mapping** in [`docs/article-mapping.md`](../blob/main/docs/article-mapping.md).
   If anything is wrong — legally, technically, or practically — open a
   discussion here with the Article text that shows the problem. This is
   the most valuable contribution at this stage.

3. **Pick up a check** if you want to write Go. Every check is specified
   in [`checks/README.md`](../blob/main/checks/README.md) with exact API
   calls and expected output. Issues labelled
   [`good-first-check`](../issues?q=label%3Agood-first-check) are ready
   to implement.

## What stage this is

Early alpha. The Article mapping is the primary intellectual asset. The check
interface is specified. The first checks are being written. The CLI scaffolding
exists but is not published yet.

The goal before August 2, 2026: a working CLI that produces real output
against real clusters, with the most critical checks implemented.

## Questions about the Article mapping

Please open a Discussion with:
- The Article and paragraph you are questioning
- The specific text you believe challenges the mapping
- Your proposed alternative or amendment

Vague "this seems wrong" comments are less useful than specific citations.

## Questions about check implementation

Ask in `#clewline-scan` on CNCF Slack or open an issue. The check interface
is designed to be as simple as possible — if something is unclear, that is a
documentation problem we want to fix.

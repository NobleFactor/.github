---
title: "Publish the organization’s Triage and credentials workflows"
issue: https://github.com/NobleFactor/.github/issues/27
status: active
created: 2026-12-15
updated: 2026-12-15
documents:
  - kind: Rollout plan
    url: https://github.com/NobleFactor/noblefactor-engprod/blob/d055fcf8b3a4002c5647639856ad509a3ae636bb/docs/plans/feature/688-workflow-deprecations.md
    text: "Workflow deprecations (#688)"
---

# Publish the organization’s Triage and credentials workflows

- [x] Copy the organization Triage workflow, credentials workflow and credentials script from engprod merge `d055fcf8` into the templates and this repository’s installed copies. All six files match the merged sources byte for byte. The credentials configuration matches, all 15 YAML and JSON files parse, and both script copies passed Bash syntax checks and ShellCheck.
- [ ] Target `main` and reference [workflow deprecations (#688)](https://github.com/NobleFactor/noblefactor-engprod/issues/688). The CLI, registry and site agents can prepare concurrently and verify their copies against the templates after this PR merges.
- [ ] After merge, observe Triage mint a token and place an ordinary new or transferred issue. Dispatch the credentials check on `main` and verify this repository’s client ID matches its App. Record both successful run URLs, attempts and revisions on the coordinating issue after checking every job’s logs through cleanup and all annotation pages for the Node.js 20 and deprecated `app-id` warnings.

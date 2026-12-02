# Changes from upstream

This repository is a copy of **[tobi/qmd](https://github.com/tobi/qmd)**, taken at upstream commit [`8be0c42395c0`](https://github.com/tobi/qmd/commit/8be0c42395c02ff73bce6d6c2e67d7905b0a771c) (2026-11-20). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **325 files are identical to upstream**.

## Modified (1)

| File | Change |
|---|---|
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |

## Added (7)

| File | Purpose |
|---|---|
| `.claude/skills/qmd/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/CODEOWNERS` | Maintainer of this copy. |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `CONTRIBUTING.md` | Points contributions for the tool itself to the upstream project. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (3)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/workflows` | 3 |

## Verify it yourself

```bash
git clone https://github.com/tobi/qmd.git upstream && git -C upstream checkout 8be0c42395c02ff73bce6d6c2e67d7905b0a771c
diff -rq --exclude=.git upstream .
```

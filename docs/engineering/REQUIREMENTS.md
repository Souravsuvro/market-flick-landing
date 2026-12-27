# Requirements completion register — market-flick-landing

| Field | Value |
|---|---|
| Repository | [Souravsuvro/market-flick-landing](https://github.com/Souravsuvro/market-flick-landing) |
| Default branch | `master` |
| Visibility | public |
| Primary language | TypeScript |
| Last push seen | 2026-11-12 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Landing page for the Market Flick AI platform. Marketing surface only.

- **Live:** https://market-flick-landing.vercel.app
- **Host:** Vercel. Default branch `master`.
- **Stack evidence:** TypeScript, Tailwind, Vite-style landing.
- **GitHub description:** Landing page for Market Flick AI platform

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `master` **(default)**

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/npm_and_yarn-c6a4bfb814`

## Open pull requests (do not merge from a docs pass)

- #1 Bump the npm_and_yarn group across 1 directory with 19 updates (`dependabot/npm_and_yarn/npm_and_yarn-c6a4bfb814` → `master`)

## Register

### REQ-MF-001 — Landing page only

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** This repository shall remain the marketing landing page. The product itself, if it exists, lives in `market-growth-platform`, not here.
- **Rationale:** Description: 'Landing page for Market Flick AI platform'.
- **Acceptance:**
  - [x] Description and a small landing tree match
- **Evidence:** GitHub description; root tree.
- **Stop rule:** Do not add the app, auth, or billing to the landing repo.

### REQ-MF-002 — Dependency PR stays a dependency PR

- **Status:** `OPEN`
- **Priority:** P2
- **Statement:** PR #1 (npm group, 19 updates) shall not carry landing copy changes.
- **Rationale:** Open PR.
- **Acceptance:**
  - [x] PR #1 is open
- **Evidence:** GitHub PRs.
- **Stop rule:** Do not commit copy on the dependabot branch.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | In use (`vercel.json` or a known production URL). Do not add a second host. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.

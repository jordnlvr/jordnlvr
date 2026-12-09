# Kelly Seale

AI Systems Architect & Software Engineer at Mendix (Siemens). Building agent harnesses, merge-time verification gates, and production AI systems.

Full portfolio, local AI rig benchmark, and one-page brief: **[kellyseale.com](https://kellyseale.com)**

## Flagship Work

- **[Concord2 Terminal](https://marketplace.mendix.com/link/component/201111)** *(Mendix / Siemens, co-built with Ricardo Perdigao)*: Connects Antigravity, Claude Code, Codex, and GitHub Copilot CLI to live Mendix project context and Studio Pro actions. Mendix reported more than 6,500 Marketplace downloads as of December 2026.
- **[LeagueManage](https://league-manage-production.up.railway.app/guide)** *(Live at Diadem Emerald Coast, private repo)*: Pickleball ladder-league PWA that runs league night from a phone: zero-login player hub, courtside director flow, and AI score-sheet scanning. [Visual Field Guide](https://league-manage-production.up.railway.app/guide) · [Club Hub](https://league-manage-production.up.railway.app/)
- **[`ui-gate`](https://github.com/jordnlvr/ui-gate)** *(TypeScript, Playwright, npm)*: Visual and dark-mode QA gate CLI that audits Desktop + Mobile across Light and Dark themes for dark-mode leaks, computed WCAG contrast, overflow, tap targets, and runtime errors.
- **[`pr-proof-gate`](https://github.com/jordnlvr/pr-proof-gate)** *(TypeScript, GitHub Actions, npm)*: Commit-bound PR proof gate CLI and GitHub Action that fails CI if test, build, or cross-model review receipts are missing or belong to a stale commit SHA.
- **[`cloudroom-plugins`](https://github.com/jordnlvr/cloudroom-plugins)** *(TypeScript, React)*: Five MIT plugins for [Cloudroom](https://cloudroom.dev): live subagent & loop telemetry (`thread-activity`), WCAG-checked project theming (`project-palette`), activity autosorting (`project-autosort`), attention slips (`dispatch`), and quick `!` prompt macros (`quick-macros`).
- **[`ai-quota`](https://github.com/jordnlvr/ai-quota)** *(TypeScript, npm)*: Local-first 5-hour and 7-day subscription quota pacing CLI, shell statusline, and Light/Dark localhost dashboard across Claude, Codex, and Gemini.
- **[`ship-or-theater`](https://jordnlvr.github.io/ship-or-theater/)** *(TypeScript, CLI + MCP server, npm)*: Public evidence rubric and claim evaluator that grades AI product and model claims with cited evidence and flags missing proof.

## Personal AI Rig Components

I run a 128 GB unified-memory GMKtec EVO-X2 (AMD Ryzen AI Max+ 395 Strix Halo) alongside frontier models (Claude, Codex, Gemini), and open-sourced two of its building blocks:

- **[`agent-crew`](https://github.com/jordnlvr/agent-crew)** *(TypeScript, 0 deps, npm)*: Cross-platform multi-model dispatcher using isolated Git worktrees and cross-provider review by default.
- **[`agent-memory`](https://github.com/jordnlvr/agent-memory)** *(Python stdlib, SQLite, PyPI)*: Single-file local memory store combining FTS5 BM25, local semantic vectors, engineering lessons, and a required source quote on every fact.

## Install

Every tool above is MIT licensed. Current releases:

- **ui-gate** · [v0.2.1](https://github.com/jordnlvr/ui-gate/releases/tag/v0.2.1) · `npx ui-gate http://localhost:3000`
- **pr-proof-gate** · [v0.1.1](https://github.com/jordnlvr/pr-proof-gate/releases/tag/v0.1.1) · `npm i -D @jordnlvr/pr-proof-gate`
- **cloudroom-plugins** · [thread-activity/v0.4.4](https://github.com/jordnlvr/cloudroom-plugins/releases/tag/thread-activity/v0.4.4), [project-palette/v0.3.1](https://github.com/jordnlvr/cloudroom-plugins/releases/tag/project-palette/v0.3.1), [project-autosort/v0.2.1](https://github.com/jordnlvr/cloudroom-plugins/releases/tag/project-autosort/v0.2.1), [dispatch/v0.1.1](https://github.com/jordnlvr/cloudroom-plugins/releases/tag/dispatch/v0.1.1), [quick-macros/v0.1.0](https://github.com/jordnlvr/cloudroom-plugins/releases/tag/quick-macros/v0.1.0) · per-plugin `room-cli plugin install` commands in the [repo README](https://github.com/jordnlvr/cloudroom-plugins)
- **ai-quota** · [v0.1.1](https://github.com/jordnlvr/ai-quota/releases/tag/v0.1.1) · `npx --yes --package=@jordnlvr/ai-quota -- ai-quota --demo`
- **ship-or-theater** · [v1.0.3](https://github.com/jordnlvr/ship-or-theater/releases/tag/v1.0.3) · `npx ship-or-theater rubric`
- **agent-crew** · [v0.2.1](https://github.com/jordnlvr/agent-crew/releases/tag/v0.2.1) · `npm i -g @jordnlvr/agent-crew`
- **agent-memory** · [v0.1.0](https://github.com/jordnlvr/agent-memory/releases/tag/v0.1.0) · `pip install jordnlvr-agent-memory`

## Links

[kellyseale.com](https://kellyseale.com) · [LinkedIn](https://www.linkedin.com/in/kellyseale/) · kelly@kellyseale.com

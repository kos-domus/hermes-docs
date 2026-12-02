---
title: "Hermes Agent 0.23.6 Platforms-to-Plugins Patch Release Reference"
slug: "hermes-0236-platforms-to-plugins-patch-release"
category: "reference"
tags:
  - release-notes
  - patch-release
  - rollup
  - plugins
  - feishu
  - lark
  - qq-bot
  - dingtalk
  - weixin
  - memory-providers
  - byterover
  - retaindb
sources:
  - "upstream:https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6"
  - "upstream:https://github.com/NousResearch/hermes-agent/compare/v0.23.5...v0.23.6"
last_updated: "2026-12-02"
version: 1
hermes_version_min: "0.23.6"
---

# Hermes Agent 0.23.6 Platforms-to-Plugins Patch Release Reference

Patch release **v0.23.6** (tag `v0.23.6`, published 2026-12-02T05:35:59Z, release date December 1, 2026 per the release body). It rolls up the window since v0.23.5 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker, and Hermes Cloud. **Full curated notes for this window ship with v0.24.0** — this patch deliberately ships abbreviated notes. Like v0.23.3 through v0.23.5, the release body carries no per-issue fix list; it is a pure rollup plus two setup-facing changes and a deliberately-undocumented feature inventory.

## Window measured at commit `a6d60eda2aa6`

- **586 merged PRs**, 974 closed issues
- **2,533 non-merge commits** across **4,998 changed files** (+165,466 / −103,936)

Cross-check: local `git rev-list --count v0.23.5..v0.23.6` reports 2,545 total commits (2,533 non-merge + 12 merge commits) — the non-merge figure matches upstream's own measurement exactly, and the tag dereferences to `a6d60eda2aa6`, the commit the body measured at. At roughly 173% of the v0.23.5 window's merged-PR count (586 vs 338), this is the largest patch window of the 0.23.x series so far, consistent with the multi-canary-per-day cadence observed through 2026-11-30 and 2026-12-01.

## What this patch changes for some setups

The body calls out two material changes:

- **Feishu / Lark, QQ Bot, DingTalk, and Weixin now run as plugins instead of in core.** Existing homes that use them get the plugin installed automatically; Feishu is installed by default and stays idle until configured.
- **The ByteRover and RetainDB memory providers are removed.** Homes configured against either provider must migrate to another memory provider.

## Features shipped in the window but undocumented on purpose

The release body lists these explicitly as "undocumented here on purpose" — full curation deferred to v0.24.0. Treat this list as a feature inventory, not usage documentation:

- **A cron Inbox for scheduled-job results in Desktop and Web that you can continue in place.**
- **`/loop --forever` and `--later`.**
- **`/mute` as a per-chat toggle.**
- **Status bars and `/usage` showing whether the prompt cache is live or cold (with time left).**
- **Home-channel warnings before a Nous Portal sign-in expires.**
- **Opt-in Matrix catch-up of messages sent while the gateway was down.**
- **Agent-CLI providers pooling several logins per profile.**
- **Cost multipliers in window-plan model pickers.**
- **The WhatsApp Web build pinned in `config.yaml`.**
- **A slash-command consolidation: `/verbose` as the one detail command, with several commands folded into their parents.**
- **An opt-in typed-graph mode for the llm-wiki skill.**
- **Faster plugin and package-manager passes.**
- **A large batch of new plugin-catalog entries.**

## Updating

- Microsoft Store app: updates through the Store.
- Desktop app installed from the installer (.exe / .dmg): no change in this release; it updates with the next bundled release.
- CLI: `hermes update`, or re-run the installer one-liner.
- Docker / Hermes Cloud: `nousresearch/hermes-agent:stable` (or `:latest`).

## Operational advisory

With no per-issue fix list in the body, the practical upgrade drivers for operators are the two setup-facing changes: the messaging-platform plugin migration (verify Feishu / QQ Bot / DingTalk / Weixin connectivity after updating — automatic plugin installation should cover existing homes) and the removal of the ByteRover and RetainDB memory providers (a breaking change for any home still configured against either). The slash-command consolidation changes CLI surface that muscle memory and scripts may rely on. An install left on v0.23.3 is now three stables behind (v0.23.4, v0.23.5, v0.23.6) — see the [0.23.5 release reference](hermes-0235-osc757-resume-compaction-patch-release.md) for the previous window. Full curated notes and contributor credits arrive with v0.24.0.

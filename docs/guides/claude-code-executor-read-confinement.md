---
title: "Confine Read Access for Claude Code Plan Executors"
slug: claude-code-executor-read-confinement
category: guides
tags:
- security
- least-privilege
- claude-code
- executors
- plan-execution
- permissions
sources:
- sessions/2026-12-25-glm-5-3-medium-rejected-and-executor-read-confinement.md
last_updated: "2026-12-26"
version: 1
hermes_version_min: "0.23.6"
---
# Confine Read Access for Claude Code Plan Executors

A hardening pattern for `claude -p` headless executors — the Claude Code CLI instances a Hermes
fleet uses to implement reviewed plans. Verified on Claude Code **2.1.330**.

## The gap this closes

The natural instinct is to deny `Edit` and `Write` for everything outside the workspace and call it
done. That leaves a wide hole: **a `Read` tool with no path rule among the permitted tools can read
the entire home directory.** In the source incident, executor sessions could read any file under the
user's home; the deny rules only covered mutation tools.

Confidentiality damage from a plan executor is as real as mutation damage: reads are enough to
exfiltrate credentials, session files, and unrelated client data into the model's context (and from
there, to whatever the output flows into).

## The pattern

Launch the executor with a restricted surface, explicitly allowlisted read scope, and deny rules for
anything sensitive:

```bash
claude -p \
  --restricted \
  --strict-mcp-config \
  --disable-slash-commands \
  --tools "Read,Edit,Write,Glob,Grep" \
  --add-dir /declared/workspace
```

Components:

- **`--restricted`** — the load-bearing flag. It ignores permissions coming from user and project
  settings (so permissive local settings cannot widen the executor's surface) and it **resolves
  symlinks before deciding**, so a symlink planted inside the workspace cannot point reads outside
  the allowlisted folders.
- **`--strict-mcp-config`** — no inherited MCP servers; the executor gets only what you pass.
- **`--disable-slash-commands`** — no slash-command surface in headless mode.
- **`--tools "Read,Edit,Write,Glob,Grep"`** — the minimal toolset for plan implementation.
- **`--add-dir` for each declared folder only** — combined with `Read(//folder/**)` allow rules, read
  scope is limited to the folders the plan actually touches.
- **Explicit deny rules on credential-bearing folders** — belt and braces on top of the allowlist.
  Write the deny rules in the same permission-rule form as the allow rules; the exact flags vary by
  CLI version, so verify them against `claude --help` for your installed version.

For a session that has no instructions and no memory of other projects, add `--safe-mode`.

## Verification — do not trust the model's self-report

Prove the confinement with a real executor run and a canary file placed outside the allowlisted
folders. In the source incident the following all came back **blocked** (18 automated checks):

- reads outside the declared folder
- `Grep` and `Glob` outside the declared folder
- symlink escape attempts
- writes into read-only-marked folders

For tool-surface evidence, parse the **`init` event of `--output-format stream-json`**: it lists the
tools and MCP servers actually active in the session. This is a strictly better source of truth than
asking the model what it can access — models describe their intended behavior, the init event
describes the real runtime surface.

## Why this is separate from the Hermes hardening layers

This pattern confines the *external CLI executor*, not a Hermes profile. The equivalent Hermes-side
layers (minimal profiles, fixed-tool MCP servers, OS-level isolation) are covered in
[Build a Hardened Read-Only Agent](hardened-read-only-agent.md) and
[Capability Matrix Allowlist](capability-matrix-allowlist.md). A fleet that hands plans to `claude -p`
executors needs both: Hermes-side capability removal, and read confinement on the executor CLI.

## Related docs

- [Build a Hardened Read-Only Agent (Isolated MCP Pattern)](hardened-read-only-agent.md)
- [Capability Matrix Allowlist (Data-Not-Prosa Derogations)](capability-matrix-allowlist.md)
- [Provider and Gateway Errors](../troubleshooting/provider-and-gateway-errors.md)

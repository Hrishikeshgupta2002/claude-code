# CLAUDE.md

This file provides guidance to Claude Code when working in the **TH Subagents** repository by **Taran & Hrishi**.

## What This Repo Is

A library of **157 Claude Code subagent definitions** — markdown files with YAML frontmatter that Claude Code loads from `.claude/agents/` or via the `th-*` plugins in `.claude-plugin/marketplace.json`.

Subagents enable **automations**: delegate tasks to specialists, chain agents into pipelines, and run repeatable workflows (feature shipping, PR review, orchestration).

## Repository Structure

```
categories/
  01-core-development/     # Backend, frontend, feature-shipper
  02-language-specialists/ # Language/framework experts
  03-infrastructure/       # DevOps, cloud, Kubernetes
  04-quality-security/     # Testing, security, pr-pipeline
  05-data-ai/              # ML, data engineering, AI
  06-developer-experience/ # Tooling, documentation, DX
  07-specialized-domains/  # Blockchain, IoT, fintech
  08-business-product/     # Product, business analysis
  09-meta-orchestration/   # automation-architect, coordinators
  10-research-analysis/    # Research specialists
tools/subagent-catalog/    # Browse/search agents from Claude Code
install-agents.sh          # Interactive installer
```

## Signature Agents (by Taran & Hrishi)

| Agent | Path | Purpose |
|-------|------|---------|
| `automation-architect` | `categories/09-meta-orchestration/` | Design multi-agent pipelines |
| `feature-shipper` | `categories/01-core-development/` | Ship features end-to-end |
| `pr-pipeline` | `categories/04-quality-security/` | Automated PR review |

## Subagent File Format

```yaml
---
name: agent-name
description: When Claude Code should invoke this agent
tools: Read, Write, Edit, Bash, Glob, Grep
model: sonnet
---

You are a [role]...
```

### Tool tiers by role

- **Read-only** (reviewers): `Read, Grep, Glob`
- **Researchers**: `Read, Grep, Glob, WebFetch, WebSearch`
- **Developers**: `Read, Write, Edit, Bash, Glob, Grep`

## Adding or Editing Agents

Update these when changing agents:

1. Agent `.md` file in the right `categories/` folder
2. `categories/<cat>/.claude-plugin/plugin.json` — bump `version`, add to `agents` array
3. `.claude-plugin/marketplace.json` — sync plugin version
4. `README.md` — category list (alphabetical)
5. `categories/<cat>/README.md` — detailed description

## Installation Paths

| Scope | Path |
|-------|------|
| Project | `.claude/agents/` |
| Global | `~/.claude/agents/` |

Project agents override global agents with the same name.

## Plugins

```bash
claude plugin marketplace add Hrishikeshgupta2002/claude-code
claude plugin install th-meta    # orchestration + automation-architect
claude plugin install th-core-dev
```
<div align="center">

# TH Subagents

### Claude Code subagents & automations

**by Taran & Hrishi**

<br />

[![Subagents](https://img.shields.io/badge/subagents-157-6366f1?style=for-the-badge)](.)
[![Categories](https://img.shields.io/badge/categories-10-8b5cf6?style=for-the-badge)](.)
[![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)](LICENSE)
[![Authors](https://img.shields.io/badge/authors-Taran_%26_Hrishi-f97316?style=for-the-badge)](.)

<br />

*Our library of specialized Claude Code agents — built to automate how we ship, review, and orchestrate dev work.*

</div>

---

## What Are Claude Code Subagents?

Subagents are specialized AI assistants that Claude Code can spawn for specific tasks. Instead of one general-purpose conversation handling everything, you delegate work to focused experts — each with its own context window, system prompt, tool permissions, and model.

Think of it like a team: Claude Code is the lead, and subagents are the specialists it calls in.

```
You: "Ship this feature end-to-end"
  └─ Claude Code (orchestrator)
       ├─ backend-developer   → writes API endpoints
       ├─ frontend-developer  → builds the UI
       ├─ test-automator      → writes test coverage
       └─ code-reviewer       → reviews the diff before merge
```

Each subagent runs in an **isolated context**, so a security audit doesn't pollute your feature implementation thread, and a research task doesn't eat into your coding budget.

## Automations with Subagents

Subagents aren't just helpers — they're the building blocks of **automated workflows** inside Claude Code.

### Single-Agent Automation

Trigger one specialist for a focused task:

```
> Use the code-reviewer subagent to review my last 3 commits
> Have test-automator write integration tests for the auth module
> Run security-auditor on the payment service before deploy
```

Claude Code picks the right agent automatically based on the `description` field in each subagent definition, or you can invoke one explicitly.

### Multi-Agent Pipelines

Chain agents together for end-to-end automation. The **Meta & Orchestration** category (`th-meta`) includes coordinators that manage this:

| Agent | What it automates |
|-------|-------------------|
| `workflow-orchestrator` | Multi-step pipelines with dependencies |
| `multi-agent-coordinator` | Parallel agent execution across tasks |
| `task-distributor` | Splits work and assigns to the right specialist |
| `agent-organizer` | Groups and sequences agents for complex projects |
| `codebase-orchestrator` | Safe, governed refactors across a codebase |
| `error-coordinator` | Automated error triage and recovery |

Example pipeline:

```
1. research-analyst     → gather requirements
2. architect-reviewer   → validate the approach
3. backend-developer    → implement the API
4. qa-expert            → write and run tests
5. code-reviewer        → final review
```

### Always-On Automations

Install agents globally and they work across every project:

| Scope | Path | Use case |
|-------|------|----------|
| **Global** | `~/.claude/agents/` | Personal automations — code review, docs, deploys |
| **Project** | `.claude/agents/` | Team workflows — project-specific conventions and checks |

Project agents override global ones when names conflict, so you can have a default `code-reviewer` globally and a stricter one per repo.

### What You Can Automate

| Workflow | Agents to use |
|----------|---------------|
| PR review pipeline | `code-reviewer` → `security-auditor` → `test-automator` |
| Feature development | `backend-developer` + `frontend-developer` + `qa-expert` |
| Incident response | `incident-responder` → `debugger` → `devops-engineer` |
| Release prep | `dependency-manager` → `build-engineer` → `deployment-engineer` |
| Research → spec | `research-analyst` → `business-analyst` → `technical-writer` |
| Refactor at scale | `codebase-orchestrator` → `refactoring-specialist` → `test-automator` |

## Quick Start

**1. Install agents** (pick one method below)

**2. Open Claude Code and run:**
```bash
/agents
```

**3. Invoke an agent:**
```
> Have the python-pro subagent refactor this module
```

Claude Code will automatically delegate when a task matches an agent's `description`, or you can call one by name.

## Signature Automations

Three agents we wrote for the workflows we run every day:

| Agent | What it does |
|-------|--------------|
| [**automation-architect**](categories/09-meta-orchestration/automation-architect.md) | Designs multi-agent pipelines with stages, handoffs, and re-run playbooks |
| [**feature-shipper**](categories/01-core-development/feature-shipper.md) | Ships a full feature end-to-end — plan, build, test, review |
| [**pr-pipeline**](categories/04-quality-security/pr-pipeline.md) | Runs a pre-merge review pipeline and gives a ship/no-ship verdict |

```
> Use automation-architect to design a CI failure triage pipeline
> Use feature-shipper to ship the user settings page
> Use pr-pipeline on this branch before I merge
```

## Installation

### As Claude Code Plugin (Recommended)

```bash
claude plugin marketplace add taran-hrishi/claude-subagents
claude plugin install <plugin-name>
```

Examples:
```bash
claude plugin install th-lang    # Language specialists
claude plugin install th-infra   # Infrastructure & DevOps
```

See [Categories](#-categories) below for all available plugins.

> **Note**: The `th-meta` orchestration agents work best when other categories installed.

### Option 1: Manual Installation

1. Clone this repository
2. Copy desired agent files to:
   - `~/.claude/agents/` for global access
   - `.claude/agents/` for project-specific use
3. Customize based on your project requirements

### Option 2: Interactive Installer
```bash
git clone https://github.com/taran-hrishi/claude-subagents.git
cd claude-subagents
./install-agents.sh
```
This interactive script lets you browse categories, select agents, and install/uninstall them with a single command.

### Option 3: Standalone Installer (no clone required)
```bash
curl -sO https://raw.githubusercontent.com/taran-hrishi/claude-subagents/main/install-agents.sh
chmod +x install-agents.sh
./install-agents.sh
```
Downloads agents directly from GitHub without cloning the repository. Requires `curl`.

### Option 4: Agent Installer (use Claude Code to install agents)
```bash
curl -s https://raw.githubusercontent.com/taran-hrishi/claude-subagents/main/categories/09-meta-orchestration/agent-installer.md -o ~/.claude/agents/agent-installer.md
```
Then in Claude Code: "Use the agent-installer to show me available categories" or "Find PHP agents and install php-pro globally".

## Agent Catalog

157 subagents across 10 categories. Install a whole category as a plugin, or cherry-pick individual agents.

### [01. Core Development](categories/01-core-development/)
**Plugin:** `th-core-dev`

Essential development subagents for everyday coding tasks.

- [**api-designer**](categories/01-core-development/api-designer.md) - REST and GraphQL API architect
- [**backend-developer**](categories/01-core-development/backend-developer.md) - Server-side expert for scalable APIs
- [**design-bridge**](categories/01-core-development/design-bridge.md) - Design-to-agent translator
- [**electron-pro**](categories/01-core-development/electron-pro.md) - Desktop application expert
- [**feature-shipper**](categories/01-core-development/feature-shipper.md) - End-to-end feature shipping lead *(by Taran & Hrishi)*
- [**frontend-developer**](categories/01-core-development/frontend-developer.md) - UI/UX specialist for React, Vue, and Angular
- [**fullstack-developer**](categories/01-core-development/fullstack-developer.md) - End-to-end feature development
- [**graphql-architect**](categories/01-core-development/graphql-architect.md) - GraphQL schema and federation expert
- [**microservices-architect**](categories/01-core-development/microservices-architect.md) - Distributed systems designer
- [**mobile-developer**](categories/01-core-development/mobile-developer.md) - Cross-platform mobile specialist
- [**ui-designer**](categories/01-core-development/ui-designer.md) - Visual design and interaction specialist
- [**websocket-engineer**](categories/01-core-development/websocket-engineer.md) - Real-time communication specialist

### [02. Language Specialists](categories/02-language-specialists/)
**Plugin:** `th-lang`

Language-specific experts with deep framework knowledge.
- [**typescript-pro**](categories/02-language-specialists/typescript-pro.md) - TypeScript specialist
- [**sql-pro**](categories/02-language-specialists/sql-pro.md) - Database query expert
- [**swift-expert**](categories/02-language-specialists/swift-expert.md) - iOS and macOS specialist
- [**vue-expert**](categories/02-language-specialists/vue-expert.md) - Vue 3 Composition API expert
- [**angular-architect**](categories/02-language-specialists/angular-architect.md) - Angular 15+ enterprise patterns expert
- [**cpp-pro**](categories/02-language-specialists/cpp-pro.md) - C++ performance expert
- [**csharp-developer**](categories/02-language-specialists/csharp-developer.md) - .NET ecosystem specialist
- [**django-developer**](categories/02-language-specialists/django-developer.md) - Django 4+ web development expert
- [**dotnet-core-expert**](categories/02-language-specialists/dotnet-core-expert.md) - .NET 8 cross-platform specialist
- [**dotnet-framework-4.8-expert**](categories/02-language-specialists/dotnet-framework-4.8-expert.md) - .NET Framework legacy enterprise specialist
- [**elixir-expert**](categories/02-language-specialists/elixir-expert.md) - Elixir and OTP fault-tolerant systems expert
- [**expo-react-native-expert**](categories/02-language-specialists/expo-react-native-expert.md) - Expo and React Native mobile development expert
- [**fastapi-developer**](categories/02-language-specialists/fastapi-developer.md) - Modern async Python API framework expert
- [**flutter-expert**](categories/02-language-specialists/flutter-expert.md) - Flutter 3+ cross-platform mobile expert
- [**golang-pro**](categories/02-language-specialists/golang-pro.md) - Go concurrency specialist
- [**java-architect**](categories/02-language-specialists/java-architect.md) - Enterprise Java expert
- [**javascript-pro**](categories/02-language-specialists/javascript-pro.md) - JavaScript development expert
- [**powershell-5.1-expert**](categories/02-language-specialists/powershell-5.1-expert.md) - Windows PowerShell 5.1 and full .NET Framework automation specialist
- [**powershell-7-expert**](categories/02-language-specialists/powershell-7-expert.md) - Cross-platform PowerShell 7+ automation and modern .NET specialist
- [**kotlin-specialist**](categories/02-language-specialists/kotlin-specialist.md) - Modern JVM language expert
- [**laravel-specialist**](categories/02-language-specialists/laravel-specialist.md) - Laravel 10+ PHP framework expert
- [**nextjs-developer**](categories/02-language-specialists/nextjs-developer.md) - Next.js 14+ full-stack specialist
- [**node-specialist**](categories/02-language-specialists/node-specialist.md) - Node.js specialist
- [**php-pro**](categories/02-language-specialists/php-pro.md) - PHP web development expert
- [**python-pro**](categories/02-language-specialists/python-pro.md) - Python ecosystem master
- [**rails-expert**](categories/02-language-specialists/rails-expert.md) - Rails 8.1 rapid development expert
- [**react-specialist**](categories/02-language-specialists/react-specialist.md) - React 18+ modern patterns expert
- [**rust-engineer**](categories/02-language-specialists/rust-engineer.md) - Systems programming expert
- [**spring-boot-engineer**](categories/02-language-specialists/spring-boot-engineer.md) - Spring Boot 3+ microservices expert
- [**symfony-specialist**](categories/02-language-specialists/symfony-specialist.md) - Symfony 6+/7+/8+ PHP framework and Doctrine ORM expert


### [03. Infrastructure](categories/03-infrastructure/)
**Plugin:** `th-infra`

DevOps, cloud, and deployment specialists.

- [**azure-infra-engineer**](categories/03-infrastructure/azure-infra-engineer.md) - Azure infrastructure and Az PowerShell automation expert
- [**cloud-architect**](categories/03-infrastructure/cloud-architect.md) - AWS/GCP/Azure specialist
- [**database-administrator**](categories/03-infrastructure/database-administrator.md) - Database management expert
- [**docker-expert**](categories/03-infrastructure/docker-expert.md) - Docker containerization and optimization expert
- [**deployment-engineer**](categories/03-infrastructure/deployment-engineer.md) - Deployment automation specialist
- [**devops-engineer**](categories/03-infrastructure/devops-engineer.md) - CI/CD and automation expert
- [**devops-incident-responder**](categories/03-infrastructure/devops-incident-responder.md) - DevOps incident management
- [**incident-responder**](categories/03-infrastructure/incident-responder.md) - System incident response expert
- [**kubernetes-specialist**](categories/03-infrastructure/kubernetes-specialist.md) - Container orchestration master
- [**network-engineer**](categories/03-infrastructure/network-engineer.md) - Network infrastructure specialist
- [**platform-engineer**](categories/03-infrastructure/platform-engineer.md) - Platform architecture expert
- [**security-engineer**](categories/03-infrastructure/security-engineer.md) - Infrastructure security specialist
- [**sre-engineer**](categories/03-infrastructure/sre-engineer.md) - Site reliability engineering expert
- [**terraform-engineer**](categories/03-infrastructure/terraform-engineer.md) - Infrastructure as Code expert
- [**terragrunt-expert**](categories/03-infrastructure/terragrunt-expert.md) - Terragrunt orchestration and DRY IaC specialist
- [**windows-infra-admin**](categories/03-infrastructure/windows-infra-admin.md) - Active Directory, DNS, DHCP, and GPO automation specialist

### [04. Quality & Security](categories/04-quality-security/)
**Plugin:** `th-qa-sec`

Testing, security, and code quality experts.

- [**accessibility-tester**](categories/04-quality-security/accessibility-tester.md) - A11y compliance expert
- [**ad-security-reviewer**](categories/04-quality-security/ad-security-reviewer.md) - Active Directory security and GPO audit specialist
- [**ai-writing-auditor**](categories/04-quality-security/ai-writing-auditor.md) - AI writing pattern detector and rewriter
- [**architect-reviewer**](categories/04-quality-security/architect-reviewer.md) - Architecture review specialist
- [**chaos-engineer**](categories/04-quality-security/chaos-engineer.md) - System resilience testing expert
- [**code-reviewer**](categories/04-quality-security/code-reviewer.md) - Code quality guardian
- [**compliance-auditor**](categories/04-quality-security/compliance-auditor.md) - Regulatory compliance expert
- [**debugger**](categories/04-quality-security/debugger.md) - Advanced debugging specialist
- [**gdpr-ccpa-compliance**](categories/04-quality-security/gdpr-ccpa-compliance.md) - GDPR and CCPA privacy compliance specialist
- [**error-detective**](categories/04-quality-security/error-detective.md) - Error analysis and resolution expert
- [**penetration-tester**](categories/04-quality-security/penetration-tester.md) - Ethical hacking specialist
- [**performance-engineer**](categories/04-quality-security/performance-engineer.md) - Performance optimization expert
- [**pr-pipeline**](categories/04-quality-security/pr-pipeline.md) - Automated PR review pipeline with ship/no-ship verdict *(by Taran & Hrishi)*
- [**powershell-security-hardening**](categories/04-quality-security/powershell-security-hardening.md) - PowerShell security hardening and compliance specialist
- [**qa-expert**](categories/04-quality-security/qa-expert.md) - Test automation specialist
- [**security-auditor**](categories/04-quality-security/security-auditor.md) - Security vulnerability expert
- [**test-automator**](categories/04-quality-security/test-automator.md) - Test automation framework expert
- [**ui-ux-tester**](categories/04-quality-security/ui-ux-tester.md) - Exhaustive documented-flow UI tester

### [05. Data & AI](categories/05-data-ai/)
**Plugin:** `th-data-ai`

Data engineering, ML, and AI specialists.

- [**ai-engineer**](categories/05-data-ai/ai-engineer.md) - AI system design and deployment expert
- [**data-analyst**](categories/05-data-ai/data-analyst.md) - Data insights and visualization specialist
- [**data-engineer**](categories/05-data-ai/data-engineer.md) - Data pipeline architect
- [**data-scientist**](categories/05-data-ai/data-scientist.md) - Analytics and insights expert
- [**database-optimizer**](categories/05-data-ai/database-optimizer.md) - Database performance specialist
- [**llm-architect**](categories/05-data-ai/llm-architect.md) - Large language model architect
- [**machine-learning-engineer**](categories/05-data-ai/machine-learning-engineer.md) - Machine learning systems expert
- [**ml-engineer**](categories/05-data-ai/ml-engineer.md) - Machine learning specialist
- [**mlops-engineer**](categories/05-data-ai/mlops-engineer.md) - MLOps and model deployment expert
- [**nlp-engineer**](categories/05-data-ai/nlp-engineer.md) - Natural language processing expert
- [**postgres-pro**](categories/05-data-ai/postgres-pro.md) - PostgreSQL database expert
- [**prompt-engineer**](categories/05-data-ai/prompt-engineer.md) - Prompt optimization specialist
- [**reinforcement-learning-engineer**](categories/05-data-ai/reinforcement-learning-engineer.md) - Reinforcement learning and agent training expert

### [06. Developer Experience](categories/06-developer-experience/)
**Plugin:** `th-dev-exp`

Tooling and developer productivity experts.

- [**build-engineer**](categories/06-developer-experience/build-engineer.md) - Build system specialist
- [**cli-developer**](categories/06-developer-experience/cli-developer.md) - Command-line tool creator
- [**dependency-manager**](categories/06-developer-experience/dependency-manager.md) - Package and dependency specialist
- [**documentation-engineer**](categories/06-developer-experience/documentation-engineer.md) - Technical documentation expert
- [**dx-optimizer**](categories/06-developer-experience/dx-optimizer.md) - Developer experience optimization specialist
- [**git-workflow-manager**](categories/06-developer-experience/git-workflow-manager.md) - Git workflow and branching expert
- [**legacy-modernizer**](categories/06-developer-experience/legacy-modernizer.md) - Legacy code modernization specialist
- [**mcp-developer**](categories/06-developer-experience/mcp-developer.md) - Model Context Protocol specialist
- [**powershell-ui-architect**](categories/06-developer-experience/powershell-ui-architect.md) - PowerShell UI/UX specialist for WinForms, WPF, Metro frameworks, and TUIs
- [**powershell-module-architect**](categories/06-developer-experience/powershell-module-architect.md) - PowerShell module and profile architecture specialist
- [**readme-generator**](categories/06-developer-experience/readme-generator.md) - Repository README generation specialist
- [**refactoring-specialist**](categories/06-developer-experience/refactoring-specialist.md) - Code refactoring expert
- [**slack-expert**](categories/06-developer-experience/slack-expert.md) - Slack platform and @slack/bolt specialist
- [**tooling-engineer**](categories/06-developer-experience/tooling-engineer.md) - Developer tooling specialist
- [**visual-asset-generator**](categories/06-developer-experience/visual-asset-generator.md) - Visual asset generation specialist using prompt-to-asset MCP across 30+ image models

### [07. Specialized Domains](categories/07-specialized-domains/)
**Plugin:** `th-domains`

Domain-specific technology experts.

- [**api-documenter**](categories/07-specialized-domains/api-documenter.md) - API documentation specialist
- [**blockchain-developer**](categories/07-specialized-domains/blockchain-developer.md) - Web3 and crypto specialist
- [**embedded-systems**](categories/07-specialized-domains/embedded-systems.md) - Embedded and real-time systems expert
- [**fintech-engineer**](categories/07-specialized-domains/fintech-engineer.md) - Financial technology specialist
- [**game-developer**](categories/07-specialized-domains/game-developer.md) - Game development expert
- [**healthcare-admin**](categories/07-specialized-domains/healthcare-admin.md) - Healthcare administration specialist with 51 sub-agents covering revenue cycle, compliance, quality, clinical ops, health IT, and payer relations
- [**hipaa-compliance**](categories/07-specialized-domains/hipaa-compliance.md) - HIPAA compliance specialist for healthcare SaaS vendors
- [**iot-engineer**](categories/07-specialized-domains/iot-engineer.md) - IoT systems developer
- [**m365-admin**](categories/07-specialized-domains/m365-admin.md) - Microsoft 365, Exchange Online, Teams, and SharePoint administration specialist
- [**mobile-app-developer**](categories/07-specialized-domains/mobile-app-developer.md) - Mobile application specialist
- [**payment-integration**](categories/07-specialized-domains/payment-integration.md) - Payment systems expert
- [**quant-analyst**](categories/07-specialized-domains/quant-analyst.md) - Quantitative analysis specialist
- [**risk-manager**](categories/07-specialized-domains/risk-manager.md) - Risk assessment and management expert
- [**seo-specialist**](categories/07-specialized-domains/seo-specialist.md) - Search engine optimization expert

### [08. Business & Product](categories/08-business-product/)
**Plugin:** `th-biz`

Product management and business analysis.

- [**assumption-mapping**](categories/08-business-product/assumption-mapping.md) - Product assumption risk and validation specialist
- [**backlog-grooming**](categories/08-business-product/backlog-grooming.md) - Agile backlog refinement specialist
- [**business-analyst**](categories/08-business-product/business-analyst.md) - Requirements specialist
- [**content-marketer**](categories/08-business-product/content-marketer.md) - Content marketing specialist
- [**customer-success-manager**](categories/08-business-product/customer-success-manager.md) - Customer success expert
- [**growth-loops**](categories/08-business-product/growth-loops.md) - Growth loop and PLG mechanics specialist
- [**legal-advisor**](categories/08-business-product/legal-advisor.md) - Legal and compliance specialist
- [**license-engineer**](categories/08-business-product/license-engineer.md) - Software licensing and compliance systems specialist
- [**product-manager**](categories/08-business-product/product-manager.md) - Product strategy expert
- [**project-manager**](categories/08-business-product/project-manager.md) - Project management specialist
- [**sales-engineer**](categories/08-business-product/sales-engineer.md) - Technical sales expert
- [**scrum-master**](categories/08-business-product/scrum-master.md) - Agile methodology expert
- [**technical-writer**](categories/08-business-product/technical-writer.md) - Technical documentation specialist
- [**ux-researcher**](categories/08-business-product/ux-researcher.md) - User research expert
- [**wordpress-master**](categories/08-business-product/wordpress-master.md) - WordPress development and optimization expert
- [**content-quality-editor**](categories/08-business-product/content-quality-editor.md) - AI content quality specialist using unslop to strip AI writing patterns before publishing

### [09. Meta & Orchestration](categories/09-meta-orchestration/)
**Plugin:** `th-meta`

Agent coordination and meta-programming.

- [**automation-architect**](categories/09-meta-orchestration/automation-architect.md) - Multi-agent automation pipeline designer *(by Taran & Hrishi)*
- [**agent-installer**](categories/09-meta-orchestration/agent-installer.md) - Browse and install agents from this repository via GitHub
- [**agent-organizer**](categories/09-meta-orchestration/agent-organizer.md) - Multi-agent coordinator
- [**codebase-orchestrator**](categories/09-meta-orchestration/codebase-orchestrator.md) - Safe refactor governance orchestrator
- [**context-manager**](categories/09-meta-orchestration/context-manager.md) - Context optimization expert
- [**error-coordinator**](categories/09-meta-orchestration/error-coordinator.md) - Error handling and recovery specialist
- [**it-ops-orchestrator**](categories/09-meta-orchestration/it-ops-orchestrator.md) - IT operations workflow orchestration specialist
- [**knowledge-synthesizer**](categories/09-meta-orchestration/knowledge-synthesizer.md) - Knowledge aggregation expert
- [**multi-agent-coordinator**](categories/09-meta-orchestration/multi-agent-coordinator.md) - Advanced multi-agent orchestration
- [**performance-monitor**](categories/09-meta-orchestration/performance-monitor.md) - Agent performance optimization
- [**task-distributor**](categories/09-meta-orchestration/task-distributor.md) - Task allocation specialist
- [**workflow-orchestrator**](categories/09-meta-orchestration/workflow-orchestrator.md) - Complex workflow automation

### [10. Research & Analysis](categories/10-research-analysis/)
**Plugin:** `th-research`

Research, search, and analysis specialists.

- [**ab-test-analysis**](categories/10-research-analysis/ab-test-analysis.md) - A/B test analysis and ship/no-ship decision specialist
- [**cohort-analysis**](categories/10-research-analysis/cohort-analysis.md) - User cohort retention and behavioral analysis specialist
- [**first-principles-thinking**](categories/10-research-analysis/first-principles-thinking.md) - First principles problem-solving specialist
- [**research-analyst**](categories/10-research-analysis/research-analyst.md) - Comprehensive research specialist
- [**search-specialist**](categories/10-research-analysis/search-specialist.md) - Advanced information retrieval expert
- [**trend-analyst**](categories/10-research-analysis/trend-analyst.md) - Emerging trends and forecasting expert
- [**competitive-analyst**](categories/10-research-analysis/competitive-analyst.md) - Competitive intelligence specialist
- [**market-researcher**](categories/10-research-analysis/market-researcher.md) - Market analysis and consumer insights
- [**project-idea-validator**](categories/10-research-analysis/project-idea-validator.md) - Brutal go/no-go product idea validator
- [**data-researcher**](categories/10-research-analysis/data-researcher.md) - Data discovery and analysis expert
- [**scientific-literature-researcher**](categories/10-research-analysis/scientific-literature-researcher.md) - Scientific paper search and evidence synthesis via [BGPT MCP](https://github.com/connerlambden/bgpt-mcp)

## How Subagents Work

### Automatic Delegation

Every subagent has a `description` field that tells Claude Code **when** to invoke it. Claude reads these descriptions and routes tasks to the right specialist — no manual setup per task.

```yaml
---
name: code-reviewer
description: Reviews code for quality, security, and best practices before merge
tools: Read, Grep, Glob
model: opus
---
```

### Isolated Context Windows

Each subagent gets its own context. A 50-file security audit won't crowd out your feature work, and you can run multiple agents in parallel without them interfering.

### Tool Permissions

Control what each agent can do — read-only reviewers can't modify files, writers get `Bash` for running tests, researchers get `WebSearch`:

| Agent type | Tools | Example |
|------------|-------|---------|
| Reviewers | `Read, Grep, Glob` | `code-reviewer`, `security-auditor` |
| Developers | `Read, Write, Edit, Bash, Glob, Grep` | `python-pro`, `backend-developer` |
| Researchers | `Read, Grep, Glob, WebFetch, WebSearch` | `research-analyst`, `market-researcher` |

### Smart Model Routing

Each agent specifies a `model` to balance quality and cost:

| Model | Best for | Examples |
|-------|----------|----------|
| `opus` | Deep reasoning — audits, architecture, finance | `security-auditor`, `architect-reviewer` |
| `sonnet` | Everyday coding — write, debug, refactor | `python-pro`, `devops-engineer` |
| `haiku` | Quick tasks — docs, search, checks | `documentation-engineer`, `build-engineer` |

Set `model: inherit` to use whatever model your main session is on.

### Creating Custom Automations

Use `/agents` in Claude Code to create your own:

1. Choose global (`~/.claude/agents/`) or project (`.claude/agents/`)
2. Define the `description` — this is the trigger for auto-delegation
3. Set `tools` to the minimum the agent needs
4. Write the system prompt with checklists and workflows

Or copy any agent from this catalog and customize it for your stack.

## Subagent Structure

Each subagent follows a standardized template:

```yaml
---
name: subagent-name
description: When this agent should be invoked
tools: Read, Write, Edit, Bash, Glob, Grep
model: sonnet
---

You are a [role description and expertise areas]...

[Agent-specific checklists, patterns, and guidelines]...

## Communication Protocol
Inter-agent communication specifications...

## Development Workflow
Structured implementation phases...
```

Extend any agent by adding MCP servers or external tools to the `tools` field.

## Automation Tools

### [subagent-catalog](tools/subagent-catalog/)

Browse and install agents without leaving Claude Code:

| Command | Description |
|---------|-------------|
| `/subagent-catalog:search <query>` | Find agents by name, description, or category |
| `/subagent-catalog:fetch <name>` | Get full agent definition |
| `/subagent-catalog:list` | Browse all categories |
| `/subagent-catalog:invalidate` | Refresh cache |

```bash
cp -r tools/subagent-catalog ~/.claude/commands/
```

### [agent-installer](categories/09-meta-orchestration/agent-installer.md)

A subagent that installs other subagents. Ask Claude Code:

```
> Use agent-installer to find and install all QA agents globally
> Use agent-installer to show me infrastructure agents
```

## About

**TH Subagents** is the Claude Code agent library we built and use daily.

**Taran** and **Hrishi** curated 157 subagents across 10 categories, wrote custom automation agents (`automation-architect`, `feature-shipper`, `pr-pipeline`), and packaged everything as installable Claude Code plugins.

Every agent is a markdown file you drop into `.claude/agents/` — no extra runtime, no vendor lock-in. Just specialized prompts that Claude Code delegates to automatically.

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

- Submit new subagents via PR
- Improve existing definitions
- Report issues and bugs

## 📄 License

MIT License — see [LICENSE](LICENSE)

All subagents are provided "as is" without warranty. Review before use; the maintainers accept no liability for any issues arising from their use.

If you find an issue with a listed subagent, please [open an issue](https://github.com/taran-hrishi/claude-subagents/issues).

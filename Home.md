# Drupal Codex Agents — Standards Repository

This repository contains a complete, modular set of scoped **Agents** used to standardize development workflows, documentation patterns, code generation behavior, testing expectations, and environment conventions for **Drupal 11** projects running inside **DDEV**.  
It is designed as a **starting point** that other teams, agencies, and Drupal developers can import directly into their own Codex or engineering guidelines.

All agent rules live inside the GitHub Wiki of this repository.

---

## Purpose

The goal of this repository is to provide a reusable, forward-compatible, and fully modular Codex that:

- enforces consistent developer experience across Drupal 11 projects  
- defines strict scope boundaries for AI agents and automation tools  
- standardizes code, documentation, testing, and workflow conventions  
- prevents rule spill-over between code, documentation, CI, and security tasks  
- provides a drop-in replacement for teams building Codex-driven projects on DDEV  

The rule set is intentionally modular so teams can adopt it entirely or integrate only the agents they need.

---

## What’s Inside

The GitHub Wiki contains the full catalog of agents:

### Core Development Agents
- **Code Generation Agent**  
  Standards for Drupal 11, PHP 8.3, and JavaScript output.

- **Coding Style Agent**  
  PSR-12 + Drupal coding rules, naming conventions, YAML/Twig patterns.

- **Repository Structure Agent**  
  Standard Drupal 11 filesystem layout including multisite, config, private files, and embedded upstreams.

- **Development Workflow Agent**  
  DDEV workflows, composer scripts, cache rebuild rules, file-permission enforcement.

### Documentation & Communication Agents
- **README Production Agent**  
  Defines README.md layout, structure, and code example conventions.

- **Documentation Agent**  
  Rules for writing system architecture, ADRs, workflows, and technical docs.

- **Script Communication Agent**  
  Standardized output and color formatting rules for ops scripts.

### Testing & CI Agents
- **Testing Agent**  
  Kernel, Functional, Browser tests, naming conventions, regression test rules.

- **Testing & CI Agent**  
  GitHub Actions workflows, linting pipelines, and automation consistency.

### UI & Interaction Agents
- **Tooltip System Agent**  
  Rules for using the BlueMarloc CSS-only tooltip system in Drupal themes and modules.

### Governance & Security Agents
- **Environment & Security Agent**  
  Secrets handling, database snapshot rules, DDEV overrides, and secure configuration conventions.

- **Commit & PR Agent**  
  Commit message style, PR requirements, reviewer expectations.

- **Meta-Governance Agent**  
  Governs the Codex itself, ensures agent separation and forward compatibility.

### Templates
- **Agent Template**  
  A reusable blueprint for creating new scoped agents.

---

## How to Use This Codex in Your Own Project

### 1. Add the Wiki to Your Project’s Documentation
Create a `/codex` directory in your Drupal 11 repository and include:

* /codex
  * codex.md
  * agents.md
/agents


Teams typically copy the agents they need directly from this repository’s Wiki  
or clone the entire set if building a unified Codex.

### 2. Integrate with DDEV Environments
The Codex assumes:
- Drupal 11.x  
- PHP 8.3  
- DDEV-based local environment  
- GitHub-based CI workflows  

No additional configuration is required to use the agents, but developers should follow the Development Workflow Agent for commands and permissions rules.

### 3. Integrate with AI or Automation Tools
Agents are intentionally scoped so tools like Codex, ChatGPT, GitHub Copilot, or internal AI assistants can:
- obey strict boundaries  
- generate predictable outputs  
- avoid cross-domain contamination  

Each agent defines exactly when its rules apply.

### 4. Extend or Customize
Add new agents for:
- team-specific workflows  
- CI variations  
- platform requirements  
- extended UI components  
- infrastructure models  

Use the Agent Template in the wiki to maintain consistency.

---

## Why This Repository Exists

Drupal projects become complex fast—especially with multisite, DDEV workflows, large custom codebases, and mixed automation.  
This repository provides:

- a central, version-controlled standard  
- reusable knowledge across multiple Drupal apps  
- a shared vocabulary for development teams  
- a strong foundation for AI-augmented development  
- a future-proof toolkit aligned with Drupal 11 and forward versions  

It serves as a single source of truth for engineering patterns.

---

## Contributing

Suggestions, improvements, or new agent proposals are welcome.  
All changes must follow:

- scope isolation  
- forward-compatibility  
- clean modularity  
- no assumptions outside the agent’s domain  

Open a PR or issue to begin discussion.

---

## License

This standards repository is open for reuse, modification, and adaptation under the project’s license terms.  
Teams are encouraged to fork and customize their Codex to match internal workflows.

---

**Start exploring the agents in the Wiki →**  
Each page defines a standalone, ready-to-use module for your own Drupal Codex.



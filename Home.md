# BugTraceAI

**Autonomous AI-Powered Security Scanning Platform**

BugTraceAI is an opensource, self-hosted security platform that combines autonomous AI agents with real exploitation tools to discover, analyze, exploit, and validate vulnerabilities -- independently and without human intervention. Built for pentesters, security teams, bug bounty hunters, and CI/CD pipelines.

**Author**: Albert C ([@yz9yt](https://github.com/yz9yt)) | **License**: AGPL-3.0 | **Website**: [github.com/BugTraceAI](https://github.com/BugTraceAI)

---

## Quick Navigation

### Getting Started

| Page | Description |
|------|-------------|
| [[Overview]] | What BugTraceAI is, its philosophy, and core components |
| [[Getting Started]] | Requirements, installation, and first scan |

### Architecture

| Page | Description |
|------|-------------|
| [[Architecture]] | High-level system design, stacks, and communication |
| [[Dual Database System]] | SQLite (CLI) and PostgreSQL (WEB) explained |
| [[API Reference]] | CLI REST API endpoints and OpenAPI spec |
| [[WebSocket Events]] | Real-time event streaming protocol |

### BugTraceAI-CLI (Autonomous Scanner)

| Page | Description |
|------|-------------|
| [[BugTraceAI-CLI]] | The autonomous scanning engine overview |
| [[Scanning Pipeline]] | Six-phase scanning pipeline from discovery to reporting |
| [[Specialist Agents]] | Exploitation agents for XSS, SQLi, SSRF, IDOR, and more |
| [[Queue and Event System]] | Per-specialist queues, deduplication, and event bus |
| [[Validation System]] | CDP browser validation and Vision AI screenshot analysis |
| [[Report Generation]] | HTML, JSON, and Markdown report output with PoC enrichment |
| [[Configuration]] | Runtime settings, model selection, and safe mode |

### BugStore (Practice Target)

| Page | Description |
|------|-------------|
| [[BugStore]] | Deliberately vulnerable e-commerce app for scanning practice |

### BugTraceAI-WEB (Dashboard)

| Page | Description |
|------|-------------|
| [[BugTraceAI-WEB]] | React dashboard with 20+ security tools |
| [[Security Toolkit]] | AI-powered chat-based security analysis tools |
| [[Real-time Scan Monitoring]] | Live scan progress, findings, and phase tracking |

### BugTraceAI-Launcher (Deployment)

| Page | Description |
|------|-------------|
| [[BugTraceAI-Launcher]] | One-command Docker deployment wizard |
| [[Deployment Modes]] | Full Platform, Standalone WEB, and Standalone CLI |

---

## Core Principles

1. **Privacy First** -- Your data stays on your infrastructure. No telemetry, no tracking, no accounts required.
2. **Opensource Always** -- AGPL-3.0 licensed. Every line of code, every AI prompt, every algorithm is public and auditable.
3. **Self-Hosted by Design** -- Not a SaaS. Not a cloud service. Software you download, run, and control.
4. **Modular Architecture** -- Use CLI alone, WEB alone, or both together. No forced dependencies.
5. **No Vendor Lock-In** -- Standard formats (JSON, SQL, Markdown), standard protocols (HTTP, WebSocket), easy migration.

---

## Latest Release Highlights

| Component | Version | Highlights |
|-----------|---------|------------|
| **BugTraceAI-CLI** | `v3.5.7-beta` | YAML auth configs with TOTP/2FA, resumable scans, model evaluation script, scan lifecycle reliability improvements |
| **BugTraceAI-WEB** | `v1.0.0-beta` | API Discovery persistence, YAML auth upload, scan resume controls, WebSec Agent web browsing toggle, improved CLI configuration tab |
| **BugTraceAI-Launcher** | `v2.8.3` | AI Setup & Repair Assistant (install or repair), native Docker build output, multi-distro dependency install, hardened (600) config files, masked API-key entry |

---

## Repositories

| Repository | Purpose | Tech Stack |
|------------|---------|------------|
| [BugTraceAI](https://github.com/BugTraceAI/BugTraceAI) | Main hub, documentation | Markdown |
| [BugTraceAI-CLI](https://github.com/BugTraceAI/BugTraceAI-CLI) | Autonomous scanner | Python + Go + Playwright |
| [BugTraceAI-WEB](https://github.com/BugTraceAI/BugTraceAI-WEB) | Dashboard frontend + backend | React + Express + PostgreSQL |
| [BugTraceAI-Launcher](https://github.com/BugTraceAI/BugTraceAI-Launcher) | Docker deployment | Bash + Docker Compose |

## Demo

**[Live Demo](https://demo.bugtraceai.com/bugtraceai)** -- Try BugTraceAI in your browser without installing anything.

Download a [sample scan report](https://github.com/BugTraceAI/BugTraceAI/releases/download/demo-report/BugTraceAI-Demo-Report.zip) to see what BugTraceAI produces -- 145 findings (43 validated) from a scan of our vulnerable practice app [[BugStore]].

---

## Community and Support

- **GitHub Issues**: Report bugs on the respective repository
- **GitHub Discussions**: [BugTraceAI Discussions](https://github.com/BugTraceAI/BugTraceAI/discussions)
- **Twitter**: [@yz9yt](https://x.com/yz9yt)

Contributions are welcome -- open issues, submit pull requests, improve documentation, or share your workflows.

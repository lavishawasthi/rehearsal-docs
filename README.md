# Rehearsal

**Plans change. Context evolves. Ship with confidence.**

Rehearsal is a native Atlassian Forge application that helps software teams and AI agents validate whether previously approved work remains safe to execute when requirements, dependencies and project context change.

Built for **Atlassian Codegeist 2026 — Apps for Software Teams**.

## The Problem

Approval is not forever. Requirements evolve, dependencies change, and previously approved work can become outdated without anyone noticing.

Rehearsal bridges the gap between approval and execution by continuously evaluating the context behind approved work.

## Key Features

- **Execution Contracts:** Persistent, versioned records of approved execution context.
- **Deterministic Validation:** ALLOW, REVALIDATE and UNKNOWN decisions.
- **Selective Invalidation:** Identifies affected work without unnecessarily blocking independent tasks.
- **Evidence Comparison:** Explains what changed and why revalidation is required.
- **Dependency Impact Analysis:** Identifies downstream work affected by changing requirements.
- **Selective Reapproval:** Restores execution eligibility through reviewed contract revisions.
- **Rovo Integration:** Provides contextual execution guidance through a native AI agent.
- **Teamwork Graph Integration:** Supports relationship discovery and dependency analysis.
- **MCP Integration:** Exposes authenticated, read-only execution validation tools.
- **Audit History:** Maintains traceable contract revisions and approval records.

## Documentation

| Resource | Link |
|---|---|
| Documentation Home | [Visit website](https://lavishawasthi.github.io/rehearsal-docs/) |
| Installation Guide | [View guide](https://lavishawasthi.github.io/rehearsal-docs/installation/) |
| Privacy Policy | [View policy](https://lavishawasthi.github.io/rehearsal-docs/privacy/) |
| Terms of Service | [View terms](https://lavishawasthi.github.io/rehearsal-docs/terms/) |
| Support | [Get support](https://lavishawasthi.github.io/rehearsal-docs/support/) |
| Hackathon Submission | [View on Devpost](https://devpost.com/software/rehearsal-hepf03) |

## Technology Stack

- Atlassian Forge
- Jira Cloud
- Atlassian Rovo
- Atlassian Teamwork Graph
- Model Context Protocol (MCP)
- TypeScript
- React

## Security and Privacy

Rehearsal uses deterministic validation, Jira permission checks and tenant isolation to support controlled execution decisions.

AI-generated guidance does not replace deterministic validation or required human approvals.

## About This Repository

This repository hosts Rehearsal's public documentation, installation instructions, privacy policy, terms of service and support resources. It is not the application source-code repository.

## Developer

**Lavish Awasthi**

Independent Developer — Atlassian Codegeist 2026

[GitHub](https://github.com/lavishawasthi)

---

**Rehearsal — Because approval is not forever.**

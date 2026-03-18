# Scaffold Model

**Agent-Assembled Software: A Scaffold-Based Distribution Model for AI-Native Applications**

By Michael Birklett — March 2026

---

## What Is This?

A scaffold is a complete application architecture — code structure, build pipeline, deployment infrastructure, signing credentials, notification system, and agent instructions — that an AI agent uses as a foundation to build a personalized application.

This is not a code template. A scaffold is everything the agent doesn't have to figure out.

## The Idea

The traditional software distribution model delivers complete, static applications built for generalized audiences. The emergence of autonomous AI agents introduces a fundamentally different approach: **scaffold-based software assembly**, where developers publish application architectures and AI agents complete them for individual users.

```
Developer publishes scaffold
Agent reads scaffold instructions
Agent requests human permission
Agent assembles personalized application
User receives tailored software
```

The scaffold handles roughly 80% of the work. The agent handles the remaining 20% — the part that makes the application unique to its user.

## Contents

| Document | Description |
|----------|-------------|
| [WHITEPAPER.md](WHITEPAPER.md) | Full paper: problem statement, model definition, working implementation, agent drift, entry protocol, consent layer, boundaries, scaffold store concept |
| [SCAFFOLDS-VS-SKILLS.md](SCAFFOLDS-VS-SKILLS.md) | Detailed comparison of the scaffold model vs. ClawHub/OpenClaw skill registries — where they overlap, diverge, and how they compose |
| [SCAFFOLD-EXAMPLES.md](SCAFFOLD-EXAMPLES.md) | Ten concrete scaffold definitions across domains (iOS, Chrome extensions, bots, web apps, APIs, IoT, data pipelines, ML, static sites, mobile backends) — making the skill vs. scaffold distinction undeniable |

## Working Implementation

This model is not theoretical. [ios-deploy-kit](https://github.com/igobymike/ios-deploy-kit) is a scaffold for native iOS applications that has been used to build and deploy four production apps — all sharing a single deployment infrastructure, all assembled by AI agents, zero human developers writing application code.

## Key Concepts

- **Agent Drift** — When agents deviate from scaffold architecture because they can't find the rules
- **Entry Protocol** — The "read this first" document that tells an agent what this scaffold is and how to use it
- **Human Consent Layer** — Instructions that tell the agent to ask its human before modifying soul, memory, or behavioral files
- **Scaffold Boundaries** — Three layers: core infrastructure (don't touch), capability modules (use, don't rewrite), application logic (agent workspace)
- **Scaffold Store** — A future directory where agents discover, evaluate, and request permission to use scaffolds

## Author

**Michael Birklett** — Builder of applied AI systems, agentic platforms, and intelligent infrastructure.

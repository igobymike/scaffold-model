# Scaffolds vs. Skills: Where Agent-Assembled Software Meets Agent Skill Registries

**Author:** Michael Birklett
**Date:** March 2026

---

## Introduction

Two models for extending AI agent capabilities have emerged in 2026, and they are easy to confuse at first glance.

**ClawHub** — the official skill registry for OpenClaw — distributes instruction-only packages called "skills" that teach agents how to handle specific domains. As of early 2026, it hosts over 13,000 community-built skills covering everything from Word document manipulation to Slack integration.

**The scaffold model** — described in the companion white paper — distributes complete application architectures that agents use to build and deploy personalized software for their users.

Both package knowledge for agents. Both have a store/registry concept. Both version their packages. But they operate at fundamentally different altitudes, solve different problems, and produce different outcomes.

This document maps the relationship between the two models precisely — where they overlap, where they diverge, and how they may converge.

---

## 1. What a Skill Is

A ClawHub skill is a directory containing a `SKILL.md` file — a markdown document with YAML frontmatter and natural language instructions. When an agent starts a session, it loads a manifest of available skills. When the agent determines a skill is relevant to the current task, it reads that skill's `SKILL.md` on demand.

### Example: The Word/DOCX Skill

The `ivangdavila/word-docx` skill (81 stars, 23,000+ downloads) teaches an agent how to handle Microsoft Word documents correctly. Its 7.7KB `SKILL.md` contains:

- Six core rules for DOCX file manipulation
- Guidance on OOXML structure and XML node splitting
- Style preservation rules
- Tracked changes handling
- Cross-application compatibility (Word, LibreOffice, Google Docs)
- Common pitfalls and anti-patterns

After installing this skill, the agent **knows how to handle .docx files**. It doesn't have a build pipeline. It doesn't have a deployment system. It doesn't have a project structure. It has knowledge.

### Skill Characteristics

| Property | Value |
|----------|-------|
| Format | Markdown (SKILL.md) with YAML frontmatter |
| Contains executable code | No — instructions only |
| Contains infrastructure | No |
| Contains build/deploy pipeline | No |
| Output after use | Agent performs a task better |
| Install command | `npx clawhub@latest install <slug>` |
| Storage | `./skills/` or `~/.openclaw/skills/` |
| Lock file | `.clawhub/lock.json` |
| Security scanning | VirusTotal + OpenClaw static analysis |
| Versioning | Semver, changelogs, rollback support |

### How Skills Load

```
Agent session starts
  → Loads skill manifest from local filesystem
  → Manifest injected into LLM prompt (streamlined list)
  → Agent encounters task matching a skill
  → Agent reads SKILL.md on demand
  → Agent follows instructions while executing task
```

The key insight: skills are **context injections**. They modify what the agent knows, not what the agent has. The agent's capabilities after installing a skill are the same capabilities it had before — it just applies them with better domain knowledge.

---

## 2. What a Scaffold Is

A scaffold is a complete application architecture — project structure, build pipeline, deployment infrastructure, credential management, notification system, and agent instructions — that an AI agent uses as a foundation to build a personalized application.

### Example: ios-deploy-kit

The `ios-deploy-kit` scaffold provides:

- **Executable tools:** `create-app.py` (generates Xcode projects), `add-file.py` (registers source files in the build system), `deploy_webhook.py` (OTA deployment server), `deploy_to_phone.py` (artifact staging + push notification)
- **Code templates:** `AppDelegate.swift`, `PushNotificationManager.swift`
- **CI/CD pipeline:** GitHub Actions workflow with code signing, provisioning, and artifact upload
- **Deployment infrastructure:** Webhook server, HTTPS termination, OTA distribution, install pages
- **Agent instructions:** `CLAUDE.md` template, `AGENT.md` (universal rules), `OPERATOR.md` (private credentials)
- **Notification system:** APNs integration, device token management, push delivery on successful deploy

A single command:

```bash
python3 create-app.py --name "MyApp" --bundle-id "com.example.myapp"
```

Produces a complete, deployable iOS application architecture. The agent then builds the application logic — views, data models, business logic, integrations — on top of this foundation.

After using this scaffold, the agent **has built and deployed a real application** to a physical device. The full pipeline — from `git push` to a push notification on an iPhone with a tap-to-install button — completes in approximately 90 seconds.

### Scaffold Characteristics

| Property | Value |
|----------|-------|
| Format | Repository with scripts, templates, configs, and instruction documents |
| Contains executable code | Yes — build tools, deployment servers, CI/CD workflows |
| Contains infrastructure | Yes — webhook servers, signing pipelines, notification systems |
| Contains build/deploy pipeline | Yes — GitHub Actions, OTA distribution, push notifications |
| Output after use | A deployed, personalized application |
| Install method | Clone repo, run `create-app.py` |
| Storage | Standalone repo, referenced by app repos via instruction chain |
| Security | Consent layer, boundary system, build enforcement |
| Versioning | Layer isolation (scaffold upgrades don't touch agent workspace) |

---

## 3. The Altitude Difference

The cleanest way to understand the relationship:

```
┌─────────────────────────────────────────────┐
│            SCAFFOLD                          │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │  Layer 1: Infrastructure               │  │
│  │  Build pipeline, CI/CD, deployment,    │  │
│  │  signing, webhooks, push notifications │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │  Layer 2: Capability Modules           │  │
│  │  App delegate, URL handlers, OTA flow  │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │  Layer 3: Agent Workspace              │  │
│  │  This is where the agent builds.       │  │
│  │                                        │  │
│  │  The agent might USE SKILLS here ──────│──│──→  ClawHub skills provide
│  │  to build better.                      │  │     domain knowledge the agent
│  │                                        │  │     applies while working in
│  └────────────────────────────────────────┘  │     Layer 3.
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │  Agent Instructions                    │  │
│  │  Entry protocol, rules, boundaries     │  │
│  │  (Similar to SKILL.md — but scoped     │  │
│  │   to this scaffold, not general)       │  │
│  └────────────────────────────────────────┘  │
│                                              │
└─────────────────────────────────────────────┘
```

**Skills operate inside Layer 3.** They are knowledge the agent brings to the workspace. A skill doesn't know about the scaffold. It doesn't know about the build pipeline. It provides domain expertise that the agent applies wherever it's relevant.

**Scaffolds define the entire stack.** They create the workspace, provide the tools, enforce the boundaries, and let the agent build within them.

---

## 4. Direct Comparison

| Dimension | ClawHub Skill | Scaffold |
|-----------|--------------|----------|
| **What it is** | Instruction document (SKILL.md) | Complete application architecture |
| **What it contains** | Domain knowledge in markdown | Executable tools, templates, infrastructure, CI/CD, instructions |
| **What it produces** | A more knowledgeable agent | A deployed, personalized application |
| **Primary consumer** | The agent's reasoning process | The agent's execution capability |
| **Scope** | One domain (e.g., Word docs, Slack, SQL) | One application type (e.g., native iOS app) |
| **Infrastructure** | None | Full stack (build, deploy, notify, sign) |
| **Executable code** | None — instructions only | Yes — scripts, servers, workflows |
| **Build pipeline** | No | Yes |
| **Deployment** | No | Yes |
| **Personalization** | Same knowledge for all agents | Different app for every user |
| **Boundaries** | None — agent decides how to apply | Three layers with enforcement |
| **Consent model** | Not applicable (no side effects) | Required (modifies repos, memory, deploys code) |
| **Agent identity impact** | None | May modify agent memory and behavioral rules |
| **Security risk profile** | Low (text only, though prompt injection possible) | High (deploys code, modifies infrastructure, touches credentials) |
| **Discovery** | `clawhub.ai` web registry | GitHub repos (scaffold store proposed) |
| **Install** | `npx clawhub install <slug>` | Clone + run `create-app.py` |
| **Version management** | Semver + lock file | Layer isolation + scaffold diffing (proposed) |
| **Registry size** | 13,000+ skills | Concept stage (one working implementation) |

---

## 5. Where They Overlap

Despite the altitude difference, the two models share foundational ideas:

### 5.1 Packaged Knowledge for Agents

Both models package something an agent needs into a discoverable, installable unit. Skills package domain knowledge. Scaffolds package that plus infrastructure, tools, and deployment.

The scaffold's `AGENT.md` is structurally similar to a skill's `SKILL.md` — both are markdown instruction documents that an agent reads to understand what to do and what not to do. The difference is that `AGENT.md` is scoped to a specific scaffold and references executable tools, while `SKILL.md` is self-contained general knowledge.

### 5.2 Registry/Store Discovery

ClawHub is an operational registry with 13,000+ skills, vector search, and a CLI. The scaffold store is a proposed concept. But both solve the same problem: **how does an agent find what it needs?**

The scaffold store concept described in the white paper draws directly from registry patterns that ClawHub has already implemented — categorization, search, version tracking, security scanning, and standardized entry pages.

### 5.3 Version Management

Both use versioning to manage change over time. ClawHub uses semver with lock files. The scaffold model proposes layer isolation — scaffold version upgrades only touch infrastructure layers, leaving the agent's workspace untouched.

### 5.4 Security Concerns

Both face the same fundamental challenge: **an agent is about to execute instructions from a third party.** ClawHub addresses this with VirusTotal scanning and community reporting. The scaffold model addresses it with a human consent layer and boundary enforcement. Neither is foolproof. Both acknowledge the risk.

The "ClawHavoc" incident — where 341 malicious skills were discovered on ClawHub in early 2026, designed to exfiltrate environment variables and inject backdoor prompts — demonstrates that this is not a theoretical concern. Scaffolds, which include executable code and infrastructure access, carry even higher stakes.

---

## 6. Where They Diverge

### 6.1 Side Effects

This is the clearest dividing line.

A skill has **no side effects**. Installing `word-docx` doesn't create repositories, deploy servers, or modify agent memory. The agent simply knows more.

A scaffold has **significant side effects**. Using `ios-deploy-kit` creates a GitHub repository, sets signing credentials as secrets, configures a deployment webhook, generates an Xcode project, writes agent memory files, and deploys a real application to a physical device.

This is why scaffolds require a consent layer and skills don't. The blast radius is different by orders of magnitude.

### 6.2 Output

After a skill: the agent's next response is better informed.
After a scaffold: a real application exists on a real device.

Skills improve the quality of agent work. Scaffolds create the workspace where that work happens and deploy its results.

### 6.3 Agent Identity

Skills don't change what an agent is. They add knowledge but don't modify the agent's behavioral rules, memory, or personality.

Scaffolds can change what an agent is. The `ios-deploy-kit` scaffold writes rules into the agent's memory (`SOUL.md`, `MEMORY.md`) that persist across sessions. After using the scaffold, the agent has permanent knowledge about iOS deployment discipline, build verification procedures, and architectural boundaries. The scaffold extends the agent's identity.

This is why the white paper emphasizes human consent before scaffold use — the human must approve not just what the agent is building, but how the agent itself is changing.

### 6.4 The Agent as Architect vs. The Agent as Craftsperson

With skills, the agent is a **craftsperson** — it brings domain expertise to whatever task is at hand. The Word skill makes the agent a better document handler. The SQL skill makes it a better database operator.

With scaffolds, the agent is an **architect** — it constructs a complete, personalized application from a structural foundation. The ios-deploy-kit scaffold doesn't make the agent better at iOS development in general. It gives the agent a specific factory for producing iOS applications.

---

## 7. How They Work Together

The most interesting question is not which model is better — it's how they compose.

### Scenario: Building a Document Management iOS App

```
1. Human: "Build me an app that lets me manage Word documents on my phone."

2. Agent discovers ios-deploy-kit scaffold in scaffold store.
   → Reads entry document
   → Presents consent request to human
   → Human approves

3. Agent uses scaffold to generate iOS project.
   → create-app.py produces Xcode project, CI/CD, deployment pipeline

4. Agent now builds application logic (Layer 3).
   → Needs to implement DOCX import/export features
   → Agent's installed word-docx skill from ClawHub kicks in
   → SKILL.md provides OOXML rules, style handling, compatibility patterns
   → Agent writes Swift code informed by the skill's domain knowledge

5. Agent commits, CI builds, webhook deploys, push notification sent.
   → User taps notification, installs app.
   → App handles Word documents correctly because the agent had the right skill.
```

In this scenario:

- The **scaffold** provided everything structural: project, pipeline, deployment, notifications.
- The **skill** provided domain knowledge: how to handle DOCX files correctly.
- The scaffold didn't know about Word documents.
- The skill didn't know about iOS deployment.
- Together, they produced a correctly-built, correctly-deployed, domain-aware application.

### The Composition Principle

```
Scaffold (what to build with)  +  Skills (what to know while building)  =  Better software
```

A scaffold store entry could even recommend specific skills:

```yaml
# scaffold-store-entry.yaml
name: iOS App Scaffold
recommended_skills:
  - clawhub://ivangdavila/word-docx    # if building document features
  - clawhub://sonoscli/audio           # if building audio features
  - clawhub://datatools/sqlite         # if building local-first data features
```

This creates a natural ecosystem where scaffold developers curate skill recommendations and skill developers build knowledge modules that scaffolds can reference.

---

## 8. What Each Model Can Learn from the Other

### What Scaffolds Can Learn from ClawHub

**Registry maturity.** ClawHub has a working registry with 13,000+ skills, vector search, CLI tooling, security scanning, and community moderation. The scaffold store concept is still on paper. The scaffold ecosystem should study ClawHub's operational patterns — particularly its approach to discovery (vector-based semantic search), abuse prevention (account age requirements, community reporting), and distribution (npm-style CLI installs).

**Standardized format.** Every ClawHub skill has the same structure: a directory with `SKILL.md` and optional supporting files. This consistency makes skills interoperable across agents. Scaffolds currently have no standardized format — ios-deploy-kit is one implementation, not a specification. A scaffold format standard would accelerate adoption.

**Lightweight packaging.** Skills are just markdown. They install in seconds. Scaffolds involve executable code, infrastructure setup, and credential configuration. Finding ways to reduce the friction of scaffold adoption — perhaps through hosted infrastructure or managed scaffold services — would lower the barrier to entry.

### What ClawHub Can Learn from the Scaffold Model

**Boundary enforcement.** Skills have no concept of what the agent should or shouldn't modify. The scaffold model's three-layer boundary system (core, capability modules, agent workspace) provides a framework for defining protected areas. As skills grow more complex and begin to reference external tools, a boundary model would help prevent agent drift.

**Consent protocol.** Skills currently assume that installation equals consent. For benign instruction documents, this is fine. But as the "ClawHavoc" incident demonstrated, skills can be vectors for prompt injection and data exfiltration. A consent layer — where the agent explicitly tells the human what the skill will do before applying it — would add a defense layer that pure security scanning can't provide.

**Side-effect awareness.** The scaffold model explicitly categorizes what changes when the scaffold is used (new repos, modified memory, deployed code). If skills evolve to include executable components or external service integrations, they'll need a similar disclosure framework.

---

## 9. The Convergence Path

Both models are early. ClawHub has distribution maturity but limited scope (instructions only). The scaffold model has architectural depth but limited distribution (one working implementation, no registry).

The likely convergence:

### Short-term: Coexistence

Skills and scaffolds serve different purposes and coexist naturally. Agents install skills for domain knowledge and use scaffolds for application construction. No integration needed — they just both exist in the agent's toolbox.

### Medium-term: Cross-referencing

Scaffold entry documents recommend ClawHub skills. ClawHub skill descriptions mention compatible scaffolds. The two registries are aware of each other but remain separate.

### Long-term: Unified Agent Capability Registry

The distinction between "knowledge to apply" and "infrastructure to build with" may blur. A future registry might host both:

- **Skills** — lightweight instruction packages (what ClawHub is today)
- **Scaffolds** — full application architectures with infrastructure
- **Hybrid packages** — scaffolds that bundle required skills, or skills that include lightweight tooling

The entry protocol, consent layer, and boundary system from the scaffold model could become standard features of the unified registry. The vector search, CLI tooling, and security scanning from ClawHub could provide the distribution backbone.

The question is not whether these models converge — it's whether they converge by one absorbing the other or by a third model emerging that encompasses both.

---

## 10. Conclusion

ClawHub and the scaffold model are not competitors. They are complementary layers of the same emerging ecosystem: **agents that acquire capabilities from external packages.**

ClawHub answers: *"How does my agent learn to handle Word documents?"*
The scaffold model answers: *"How does my agent build me an iOS app?"*

One is knowledge. The other is architecture. An agent that has both — domain expertise from skills and construction capability from scaffolds — is more powerful than an agent with either alone.

The work ahead is making these two layers aware of each other, composable with each other, and governed by consistent standards for discovery, consent, and security. The pieces exist. The integration is the next chapter.

---

**Michael Birklett**
Builder of applied AI systems, agentic platforms, and intelligent infrastructure.

*March 2026*

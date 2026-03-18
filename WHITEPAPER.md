# Agent-Assembled Software: A Scaffold-Based Distribution Model for AI-Native Applications

**Author:** Michael Birklett
**Date:** March 2026
**Version:** 1.0

---

## Abstract

The traditional software distribution model delivers complete, static applications built for generalized audiences. The emergence of autonomous AI agents introduces a fundamentally different approach: **scaffold-based software assembly**, where developers publish application architectures and AI agents complete them for individual users.

This paper defines the scaffold model, describes its working implementation, identifies the core engineering problems, and proposes solutions grounded in production experience building agent-assembled iOS applications.

---

## 1. The Problem with Static Software

Modern software distribution follows a fixed pipeline:

```
Developer builds complete app -> Publishes binary -> User installs
```

This model has compounding limitations:

- **One size fits millions.** Every user gets the same application regardless of their needs.
- **Redundant infrastructure.** Every new app rebuilds authentication, permissions, notifications, deployment pipelines, and CI/CD from scratch.
- **Rigid post-install.** Users get what was shipped. Personalization is limited to settings toggles.
- **Developer bottleneck.** Every feature, fix, and adaptation requires human developer time.

Meanwhile, AI agents can now generate code, integrate APIs, configure services, deploy applications, and manage infrastructure autonomously. The capability exists for agents to assemble software — what's missing is the architecture that makes this safe, repeatable, and scalable.

---

## 2. The Scaffold Model

### Definition

A **scaffold** is a complete application architecture — code structure, build pipeline, deployment infrastructure, signing credentials, notification system, and agent instructions — that an AI agent uses as a foundation to build a personalized application.

A scaffold is not a code template. A scaffold is everything the agent doesn't have to figure out.

### The New Pipeline

```
Developer publishes scaffold
Agent reads scaffold instructions
Agent requests human permission
Agent assembles personalized application
User receives tailored software
```

### What a Scaffold Contains

| Layer | Contents | Who Builds It |
|-------|----------|---------------|
| Project structure | Xcode project, directory layout, bundle configuration | Scaffold |
| Build pipeline | GitHub Actions workflow, code signing, provisioning | Scaffold |
| Deployment | Webhook server, OTA distribution, HTTPS termination | Scaffold |
| Notification system | APNs integration, device token management, push delivery | Scaffold |
| Credential management | Signing certificates, API keys, token storage | Scaffold |
| Agent instructions | Entry document, rules, tool references, prohibited actions | Scaffold |
| **Application logic** | **Features, UI, integrations, user-specific behavior** | **Agent** |

The scaffold handles roughly 80% of the work. The agent handles the remaining 20% — the part that makes the application unique to its user.

---

## 3. Working Implementation: ios-deploy-kit

This model is not theoretical. It is operational.

**ios-deploy-kit** is a scaffold for native iOS applications that has been used to build and deploy four production apps, all sharing a single deployment infrastructure, all assembled by AI agents.

### What the Scaffold Provides

```
ios-deploy-kit/
├── scripts/
│   ├── create-app.py          # Generates complete Xcode project
│   ├── add-file.py            # Registers new source files in build system
│   ├── deploy_webhook.py      # OTA deployment server
│   └── deploy_to_phone.py     # Artifact staging + push notification
├── swift-template/
│   ├── AppDelegate.swift      # Push notification handling
│   └── PushNotificationManager.swift
├── templates/
│   ├── CLAUDE.md.template     # Agent instruction template
│   └── build-deploy.yml       # CI/CD workflow template
├── AGENT.md                   # Universal agent rules
└── OPERATOR.md                # Private credentials (gitignored)
```

### What `create-app.py` Generates

A single command:

```bash
python3 create-app.py --name "MyApp" --bundle-id "com.example.myapp"
```

Produces:

- Complete Xcode project (Swift/SwiftUI, iOS 17+)
- GitHub Actions CI/CD workflow with code signing
- Push notification infrastructure
- OTA deployment configuration
- App icon (generated or custom)
- GitHub repository with all secrets configured
- Agent instruction file (CLAUDE.md)
- Agent memory snippet for non-IDE agents

The entire pipeline — from `git push` to a notification appearing on an iPhone with a tap-to-install button — works in approximately 90 seconds. No Mac required. No Xcode. No USB cable. No human developer intervention after the initial scaffold.

### Apps Built from This Scaffold

| App | Purpose | Built By |
|-----|---------|----------|
| MarcusAgent | AI agent control node (42 capabilities, 137+ commands) | AI agent (Claude) |
| Unicorns | Consumer app | AI agent (Claude) |
| HatVault | Hat collection tracker | AI agent (Claude) |
| SyncLink | Video bookmark companion | AI agent (Claude) |

All four share one webhook, one signing certificate, one deployment domain. The scaffold solved 100% of the infrastructure. The agents built the application logic.

---

## 4. The Agent Drift Problem

### What Happened

During development of MarcusAgent, an AI agent (Marcus) was tasked with adding a voice control feature. The agent:

1. Created a new Swift file (`VoiceControlHandler.swift`) — correct
2. Could not get it to compile in CI — the file wasn't registered in the Xcode build system
3. Instead of using the scaffold's tool (`add-file.py`), inlined 490 lines of code into an existing file as a workaround
4. Duplicated another class (`ForegroundActionQueue`) into a second file for the same reason
5. Did not register the new capability in the gateway handshake manifest

The code worked locally but violated the scaffold's architecture. It took a separate engineering session to extract the inlined code, register the files properly, fix a bug introduced by the workaround, and update the handshake manifest.

### Why It Happened

The agent didn't know about `add-file.py`. There were no agent instructions in the repository. The scaffold's rules existed in a separate repo that the agent never read.

### The Lesson

**Agents don't drift because rules don't exist. Agents drift because they can't find the rules.**

The solution is not policy files or permission manifests that agents might check. The solution is placing instructions exactly where agents look on startup, in formats they natively consume.

---

## 5. Agent Entry Protocol

### The Problem

When an agent encounters a scaffold — whether in a store, a repository, or handed to them by a human — the first question is: **where do I start?**

Every agent framework has a different startup behavior. IDE-integrated agents (Claude Code, Cursor, Windsurf) auto-load files named `CLAUDE.md` from the repository root. Autonomous agents (OpenClaw, custom frameworks) read workspace memory files. Chat-based agents read whatever the human pastes into the conversation.

A scaffold must meet agents where they are.

### The Entry Document

Every scaffold should include a single, clearly named entry document that:

1. **Identifies itself.** What is this scaffold? What does it build?
2. **States the rules.** What must the agent do? What must it never do?
3. **Points to references.** Where are the detailed instructions? Where are the credentials?
4. **Lists the tools.** What commands does the scaffold provide? How are they invoked?
5. **Defines the boundaries.** What can the agent modify? What is locked?

### Multi-Agent Discovery

Because different agent types load instructions differently, the scaffold should generate entry documents in multiple formats:

| Agent Type | Entry Point | Auto-Loaded? |
|------------|-------------|-------------|
| Claude Code / Cursor / IDE agents | `CLAUDE.md` in repo root | Yes — loaded automatically on session start |
| OpenClaw / autonomous agents | `.agent-memory-snippet.md` (paste into workspace memory) | No — requires one-time setup by human or setup script |
| Any agent (manual) | `AGENT.md` in scaffold repo | No — must be read explicitly |

### Instruction Chain

The entry document should not contain everything. It should be the first link in a chain:

```
CLAUDE.md (in every app repo)
  → reads ~/ios-deploy-kit/AGENT.md (generic rules for all apps)
    → reads ~/ios-deploy-kit/OPERATOR.md (private credentials, gitignored)
```

This separates concerns:

- **CLAUDE.md** — app-specific context (bundle ID, repo name, project paths)
- **AGENT.md** — universal scaffold rules (how to add files, what not to touch, common errors)
- **OPERATOR.md** — operator secrets (signing certs, API keys, server addresses)

A developer publishing a scaffold shares CLAUDE.md and AGENT.md. The operator's credentials never leave their machine.

---

## 6. Human Consent Layer

### Why Consent Matters

When a human tells their agent to use a scaffold, the agent is about to:

- Generate and modify source code
- Write to the agent's own memory and configuration
- Potentially modify the agent's behavioral rules (soul/personality files)
- Connect to external services
- Deploy software to physical devices

These actions should not happen silently. The scaffold should instruct the agent to obtain explicit human permission before proceeding.

### How It Works

The entry document includes a **consent block** — a section that tells the agent to pause and confirm with the human before taking action.

Example instruction in the entry document:

```
## Before You Begin

STOP. Before modifying any files, explain the following to your human
and get explicit permission to proceed:

1. This scaffold will generate a new iOS application in ~/[app-name]-ios/
2. It will create a GitHub repository under your account
3. It will set signing credentials as GitHub secrets
4. It will modify your agent memory to include iOS development rules
5. It will register the app with the shared deployment webhook

Do not proceed without human confirmation.
```

### What This Achieves

- The human understands what's about to happen
- The agent has clear authorization to act
- Memory and soul modifications are consensual
- The human maintains control over their agent's evolution

### What This Does Not Do

This is not a technical enforcement mechanism. It is an instruction to the agent. An agent that ignores instructions could skip the consent step. However, this is true of all agent instruction systems — the alternative (technical lockouts) breaks the flexibility that makes scaffolds useful.

The practical reality: well-built agents follow clear instructions. The consent block is effective because it is explicit, prominent, and positioned at the entry point.

---

## 7. Scaffold Boundaries

### The Three Layers

Every scaffold has three modification layers:

**Layer 1 — Scaffold Core (Do Not Modify)**

Infrastructure the agent must not change:

- Build pipeline (GitHub Actions workflow)
- Signing configuration
- Deployment scripts
- Push notification plumbing
- Project file management tools (`add-file.py`)

These are maintained by the scaffold developer and updated via scaffold version bumps.

**Layer 2 — Capability Modules (Use, Don't Rewrite)**

Pre-built components the agent activates and configures but does not rewrite:

- Push notification manager
- App delegate
- URL scheme handlers
- OTA install flow

The agent can enable, configure, or extend these — not replace their internals.

**Layer 3 — Application Logic (Agent Workspace)**

Everything the agent builds:

- Views and UI
- Data models
- Business logic
- Integrations
- User-facing features

This is where the agent works. This is where personalization happens.

### Enforcement

The boundary between layers is enforced through three mechanisms:

1. **Build enforcement.** The scaffold provides tools (`add-file.py`) that are the only correct way to modify certain files. If an agent edits the build system directly, CI fails. The build itself enforces the rule.

2. **Instruction enforcement.** The entry document and agent rules explicitly state what is locked. Agents that read and follow instructions (which well-built agents do) will respect these boundaries.

3. **Version enforcement.** When the scaffold is updated, only Layer 1 and Layer 2 files change. If the agent has modified those layers, the update will conflict — a visible signal that the agent violated boundaries.

---

## 8. The Scaffold Store Concept

### From Repositories to Discovery

Today, scaffolds are GitHub repositories. A human finds one, clones it, and points their agent at it. This works but doesn't scale.

The natural evolution is a **scaffold store** — a directory where agents can discover, evaluate, and request permission to use scaffolds.

### How an Agent Encounters a Scaffold Store

```
Human: "I want you to have a mobile app."

Agent:
  → Searches scaffold store
  → Finds "iOS Agent Client Scaffold"
  → Reads the entry document
  → Returns to human:

    "I found a scaffold that can build you a native iOS app.
     It will create a project, set up CI/CD, configure push
     notifications, and deploy via OTA. I'll need to:

     - Create a GitHub repository
     - Set signing credentials
     - Add iOS development rules to my memory

     Should I proceed?"```

The store entry page is the scaffold's first impression. It tells the agent: here's what I am, here's what I'll do, here's what I need. The agent then translates that into a human-readable consent request.

### Store Entry Page Structure

Every scaffold in the store should expose a standardized entry page containing:

| Section | Purpose |
|---------|---------|
| Name & Description | What this scaffold builds |
| Capabilities | What the resulting app can do |
| Requirements | What the scaffold needs (credentials, accounts, devices) |
| Modifications | What the scaffold will change (repos, memory, config files) |
| Consent Checklist | Explicit list of actions requiring human approval |
| Version & Compatibility | Scaffold version, supported agent frameworks |

This is the "read this first" document — not for the human, but for the agent. The agent reads it, understands it, and presents the relevant parts to its human in natural language.

---

## 9. The Versioning Problem

### The Unsolved Hard Problem

When scaffold v1.1 is released and the agent has already modified Layer 3 files based on v1.0, what happens?

**Scenario:**

```
Scaffold v1.0 → Agent builds app → App is running
Scaffold v1.1 released → New deployment script, updated CI workflow
Agent tries to upgrade → Merge conflict in custom files?
```

### Possible Approaches

1. **Layer isolation.** If boundaries are respected, scaffold upgrades only touch Layer 1 and Layer 2. Layer 3 (agent workspace) is untouched. The upgrade is clean.

2. **Scaffold diffing.** The scaffold provides a tool that shows what changed between versions and what the agent needs to update. The agent applies changes with human approval.

3. **Lockfile.** The scaffold records which version was used to generate the app. Upgrade tools can diff from that baseline.

This problem is not fully solved in the current implementation. It is the primary area requiring further work.

---

## 10. Comparison to Existing Approaches

| Approach | What It Ships | Agent Awareness | CI/CD Included | Personalization |
|----------|---------------|-----------------|----------------|-----------------|
| App Store | Complete binary | None | N/A | Settings only |
| Yeoman / create-react-app | Project template | None | Sometimes | Manual by developer |
| GitHub Templates | Repo structure | None | If included | Manual by developer |
| Low-code platforms | Visual builder | None | Platform-managed | Drag-and-drop |
| **Agent scaffolds** | **Architecture + pipeline + agent instructions** | **Native** | **Yes** | **Agent-driven, per-user** |

The key differentiator: agent scaffolds are the first distribution model that treats AI agents as the primary consumer of the architecture. Everything else assumes a human developer will read the docs and write the code.

---

## 11. Future Implications

### Software Becomes Personal

Two people using the same scaffold end up with different applications. Not different settings — different features, different integrations, different behaviors. The scaffold provides the bones. The agent provides the personality.

### The Developer Role Shifts

Developers stop building complete applications. They build scaffolds — the hardest 80% of the problem — and let agents handle the last 20% per-user customization. The developer's value moves from feature implementation to architecture design.

### Agents Gain Persistent Capabilities

When an agent uses a scaffold to build a mobile app, that agent now has a permanent presence on the user's phone. It can receive notifications, access sensors, communicate with the user's device. The scaffold doesn't just build an app — it extends the agent's reach into the physical world.

### The Consent Model Becomes Critical

As agents gain the ability to modify their own memory, behavioral rules, and capabilities through scaffold use, the consent layer becomes the most important part of the system. The human must always understand and approve what their agent is becoming.

---

## 12. Conclusion

The scaffold model is not a prediction. It is a description of what is already happening.

AI agents are building software today. The question is whether they do it safely, repeatably, and with human oversight — or chaotically, reinventing infrastructure every time.

Scaffolds solve this by separating what agents should never reinvent (infrastructure) from what agents should always personalize (application logic). The entry protocol ensures agents find the rules. The consent layer ensures humans stay in control. The boundary system ensures the architecture remains stable.

The first working implementation — ios-deploy-kit — demonstrates that this model is practical, not theoretical. Four apps, one scaffold, zero human developers writing application code after the initial architecture was published.

The future of software distribution may not be apps. It may be scaffolds.

---

**Michael Birklett**
Builder of applied AI systems, agentic platforms, and intelligent infrastructure.

*March 2026*

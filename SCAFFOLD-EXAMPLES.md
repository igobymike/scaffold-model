# The Scaffold Landscape: What Scaffolds Exist Beyond iOS

**Author:** Michael Birklett
**Date:** March 2026

---

## Why This Document Exists

The scaffold model is easy to mistake for a skill registry if the only example is one iOS deployment kit. This document defines scaffolds across multiple domains to make the distinction unmistakable.

**A skill teaches an agent about a domain.**
**A scaffold gives an agent a factory.**

The test is simple: **when the agent is done, does a real thing exist in the world that didn't exist before?** If yes, it's a scaffold. If the agent just performed a task better, it used a skill.

---

## The Pattern

Every scaffold follows the same structure regardless of domain:

```
┌──────────────────────────────────┐
│  Infrastructure (solved)         │  ← Developer builds this once
│  Build pipeline (solved)         │
│  Deployment (solved)             │
│  Credentials & config (solved)   │
│  Agent instructions (solved)     │
├──────────────────────────────────┤
│  Application logic (open)        │  ← Agent builds this per-user
│  Features, UI, integrations      │
│  Personalized to the human       │
└──────────────────────────────────┘
```

The scaffold solves the 80% that's the same for everyone. The agent builds the 20% that's unique to the individual.

Below are concrete scaffold definitions across ten domains. For each one, I describe what the scaffold provides, what the agent builds, and what a ClawHub skill covering the same domain would look like — to make the altitude difference undeniable.

---

## 1. Native iOS App Scaffold

**This one exists.** [ios-deploy-kit](https://github.com/igobymike/ios-deploy-kit) — operational, four apps deployed.

### What the Scaffold Provides
- Xcode project generation (`create-app.py`)
- Build file management (`add-file.py`)
- GitHub Actions CI/CD with code signing
- OTA deployment via webhook server
- APNs push notification pipeline
- Agent instruction chain (CLAUDE.md → AGENT.md → OPERATOR.md)

### What the Agent Builds
- Views and UI (SwiftUI)
- Data models
- Feature logic
- API integrations
- Whatever makes this app unique to its user

### What a Skill Would Look Like Instead
A ClawHub skill called `swift-ios` would be a SKILL.md file containing best practices for SwiftUI layout, iOS 17 API usage, and common compiler error fixes. The agent would know more about iOS development — but it still wouldn't have a build pipeline, signing certificates, or a deployment server. It would know **how** to write iOS code. It wouldn't have **the factory to ship an iOS app**.

### The Output
- **After using the scaffold:** A signed .ipa is on the user's iPhone, installable via push notification.
- **After installing a skill:** The agent writes better Swift code next time someone asks.

---

## 2. Chrome Extension Scaffold

### What the Scaffold Provides
- Manifest v3 project structure (background workers, content scripts, popup, options page)
- Build pipeline (webpack/esbuild bundling, zip packaging)
- Chrome Web Store publishing automation (API keys, screenshots, listing metadata)
- Auto-reload development server
- Permission declaration templates
- Extension-to-backend communication boilerplate (if the extension needs a server)
- Agent instructions: what to modify, what not to touch, how the manifest works

### What the Agent Builds
- Content scripts (what the extension does on web pages)
- Popup UI
- Options/settings page
- Background service worker logic
- Integration with external APIs
- User-specific functionality

### What a Skill Would Look Like Instead
A `chrome-extension` ClawHub skill would document Manifest v3 API patterns, content script injection rules, and Chrome Web Store review policies. Knowledge, not infrastructure.

### The Output
- **After using the scaffold:** A published Chrome extension in the Web Store (or a .crx distributed privately).
- **After installing a skill:** The agent understands Chrome extension APIs better.

### Why This Matters
Mike already built the SyncLink Chrome extension by hand. A Chrome extension scaffold would let any agent replicate that pattern — build pipeline, store publishing, the entire lifecycle — with the agent only needing to write the extension-specific logic. The agent gets `create-extension.py`, not a markdown file about `chrome.tabs`.

---

## 3. Telegram / Discord Bot Scaffold

### What the Scaffold Provides
- Bot registration automation (API token handling, webhook vs. polling configuration)
- Hosting infrastructure (PM2 process, systemd service, or container deployment)
- Command routing framework (slash commands, message handlers, callback query handlers)
- Persistent storage setup (SQLite or Postgres, migration tooling)
- Rate limiting and abuse prevention
- Auto-restart and health monitoring
- Credential management (bot tokens, API keys, database URLs)
- Agent instructions: how to add commands, how the router works, what the deploy flow is

### What the Agent Builds
- Command implementations (what the bot actually does)
- Conversation flows
- Inline query handlers
- Integration with external services
- Personality and response style
- User-specific features

### What a Skill Would Look Like Instead
A `telegram-bot` ClawHub skill would document the Telegram Bot API — sendMessage parameters, inline keyboards, webhook setup instructions. Reference material.

### The Output
- **After using the scaffold:** A live bot responding to commands on Telegram, hosted and monitored.
- **After installing a skill:** The agent knows how to format a Telegram API call.

### Real-World Proof
Marcus and Santiago are both operational Telegram bots on shared infrastructure. The scaffold pattern already works here — the gateway, process management, credential storage, and hosting are identical. The agents built the personalities, command sets, and integrations.

---

## 4. Full-Stack Web App Scaffold

### What the Scaffold Provides
- Frontend framework setup (Next.js, SvelteKit, or similar)
- Backend API skeleton (route structure, middleware, error handling)
- Database provisioning (Postgres/SQLite with migration tooling)
- Authentication system (session management, OAuth providers, or passwordless)
- Hosting and deployment (Vercel, Fly.io, Cloudflare Workers, or self-hosted with Caddy/nginx)
- CI/CD pipeline (GitHub Actions: lint, test, build, deploy)
- Environment management (dev, staging, production configs)
- Domain and TLS configuration
- Agent instructions: file structure conventions, how to add routes, how to add pages, what not to touch

### What the Agent Builds
- Pages and UI components
- API endpoints and business logic
- Data models and database schemas
- Integrations (payment, email, third-party APIs)
- User-facing features tailored to the individual

### What a Skill Would Look Like Instead
A `nextjs` ClawHub skill would cover App Router patterns, server components vs. client components, and data fetching strategies. A `postgres` skill would cover query optimization and schema design. Neither would give you a deployed application.

### The Output
- **After using the scaffold:** A live web application at a real URL, with auth, database, and CI/CD.
- **After installing skills:** The agent writes better Next.js code and SQL queries.

---

## 5. API / Microservice Scaffold

### What the Scaffold Provides
- API framework setup (FastAPI, Express, Go net/http, or Rust Axum)
- Containerization (Dockerfile, docker-compose for local dev)
- Cloud deployment automation (Fly.io, Railway, AWS ECS, or self-hosted)
- Database integration (connection pooling, migrations, ORM/query builder)
- Authentication middleware (API keys, JWT, OAuth)
- Rate limiting and request validation
- OpenAPI/Swagger documentation generation
- Monitoring and logging (structured logs, health endpoints, basic metrics)
- CI/CD pipeline (test, build container, deploy)
- Agent instructions: how to add endpoints, how the middleware chain works, testing conventions

### What the Agent Builds
- Endpoint implementations
- Business logic
- Data models and validation schemas
- Integration with external services
- Custom middleware
- Documentation for the specific API

### What a Skill Would Look Like Instead
A `fastapi` skill would cover dependency injection, Pydantic model patterns, and async endpoint design. A `rest-api-design` skill would cover URL conventions and status code usage. Knowledge about building APIs — not a deployed API.

### The Output
- **After using the scaffold:** A live API accepting requests at a real endpoint, with docs, auth, and monitoring.
- **After installing skills:** The agent structures API code better.

---

## 6. Home Automation / IoT Device Scaffold

### What the Scaffold Provides
- Firmware template (ESP32/Arduino or Raspberry Pi)
- OTA firmware update pipeline (no physical access needed after first flash)
- MQTT broker setup and device registration
- Home Assistant / HomeKit integration boilerplate
- Sensor reading and actuator control framework
- Wi-Fi provisioning and device pairing flow
- Dashboard for device monitoring (web-based)
- Agent instructions: how to add sensors, how to add automation rules, pin mappings

### What the Agent Builds
- Sensor reading logic (temperature, motion, light, humidity, custom)
- Automation rules (if motion detected after 10pm, turn on lights)
- Alert conditions (notify human if temperature exceeds threshold)
- Device-specific behavior
- Dashboard widgets for the specific device

### What a Skill Would Look Like Instead
An `esp32` skill would cover GPIO pin configuration, deep sleep patterns, and Wi-Fi reconnection strategies. A `home-assistant` skill would cover entity registration and automation YAML syntax.

### The Output
- **After using the scaffold:** A physical device running custom firmware, connected to the home network, reporting data, and executing automations.
- **After installing skills:** The agent writes better embedded C++ or Home Assistant configs.

---

## 7. Data Pipeline Scaffold

### What the Scaffold Provides
- Pipeline orchestrator setup (Airflow, Dagster, Prefect, or cron-based)
- Source connector framework (API ingestion, file watchers, database extracts)
- Transformation layer (dbt, pandas, or SQL-based)
- Destination connectors (data warehouse, S3, database, API push)
- Scheduling and retry logic
- Monitoring and alerting (pipeline failure notifications)
- Data quality checks framework
- CI/CD for pipeline code (test transformations, deploy DAGs)
- Agent instructions: how to add sources, how to add transformations, naming conventions

### What the Agent Builds
- Source-specific extractors (pull from this API, read this file format)
- Transformation logic (clean, normalize, aggregate, join)
- Business-specific metrics and derived tables
- Alert rules (notify if data is stale, if row counts drop, if quality checks fail)
- Custom reporting queries

### What a Skill Would Look Like Instead
A `dbt` skill would cover model materialization strategies and ref() usage. An `airflow` skill would cover DAG patterns and XCom best practices. A `sql-optimization` skill would cover query performance.

### The Output
- **After using the scaffold:** An operational data pipeline running on schedule, moving and transforming data between systems, with monitoring.
- **After installing skills:** The agent writes better SQL and pipeline code.

---

## 8. ML Model Deployment Scaffold

### What the Scaffold Provides
- Training pipeline setup (containerized training jobs, GPU provisioning)
- Model registry (versioned model artifacts with metadata)
- Serving infrastructure (FastAPI/TensorFlow Serving/vLLM behind a load balancer)
- A/B testing framework (traffic splitting, metric collection)
- Monitoring (inference latency, prediction distribution drift, error rates)
- Auto-scaling configuration
- CI/CD for model updates (retrain, evaluate, promote, deploy)
- Feature store integration
- Agent instructions: how to define models, how to add training data, evaluation criteria

### What the Agent Builds
- Model architecture and hyperparameters
- Training data preprocessing
- Feature engineering
- Evaluation metrics specific to the use case
- Custom inference logic
- User-specific model configurations

### What a Skill Would Look Like Instead
A `pytorch` skill would cover tensor operations and training loop patterns. A `mlops` skill would cover experiment tracking best practices. A `model-evaluation` skill would cover metrics selection.

### The Output
- **After using the scaffold:** A trained model serving predictions at a real endpoint, with monitoring and versioned rollback.
- **After installing skills:** The agent writes better model code.

---

## 9. Static Site / Blog Scaffold

### What the Scaffold Provides
- Static site generator setup (Astro, Hugo, 11ty, or Next.js static export)
- Content management structure (markdown files, frontmatter schema, image handling)
- Build pipeline (generate static HTML, optimize images, minify assets)
- Hosting deployment (Cloudflare Pages, Vercel, Netlify, or self-hosted with Caddy)
- Domain configuration and TLS
- RSS feed generation
- SEO defaults (sitemap, meta tags, Open Graph)
- Optional: email newsletter integration (subscribe form, send pipeline)
- Agent instructions: how to add posts, how to modify templates, content structure rules

### What the Agent Builds
- Content (blog posts, pages, documentation)
- Custom page templates and layouts
- Design and styling
- Navigation structure
- Integrations (analytics, comments, newsletter)
- Site-specific features

### What a Skill Would Look Like Instead
An `astro` skill would cover component island architecture and content collections. A `seo` skill would cover meta tag best practices and structured data markup.

### The Output
- **After using the scaffold:** A live website at a real domain with published content, RSS, and SEO.
- **After installing skills:** The agent writes better Astro components and meta tags.

---

## 10. Mobile Backend-as-a-Scaffold

### What the Scaffold Provides
- Backend API (user management, data sync, push notifications)
- Database with real-time sync capability (Postgres + WebSocket, or Firebase-like)
- Authentication system (email/password, social login, biometric token refresh)
- Push notification infrastructure (APNs + FCM, device token management)
- File/media storage (S3-compatible with CDN)
- Admin dashboard (user management, analytics, content moderation)
- Rate limiting, abuse prevention, and audit logging
- CI/CD for backend updates
- Agent instructions: how to add API endpoints, how to add push notification types, data model conventions

### What the Agent Builds
- App-specific API endpoints
- Data models and relationships
- Push notification triggers and content
- Business logic (matching, recommendations, scoring)
- Admin dashboard extensions
- Integration with external services

### What a Skill Would Look Like Instead
A `firebase` skill would cover Firestore security rules and Cloud Functions patterns. A `push-notifications` skill would cover APNs payload formatting and FCM topic messaging.

### The Output
- **After using the scaffold:** A running backend API with auth, database, push notifications, and admin tools — ready for any mobile client to connect.
- **After installing skills:** The agent configures Firebase or formats push payloads better.

---

## The Distinction, Summarized

| | Skill | Scaffold |
|---|---|---|
| **Contains** | Knowledge (markdown) | Knowledge + infrastructure + tools + pipeline |
| **Agent input** | Reads instructions | Reads instructions, runs tools, writes code in workspace |
| **Agent output** | Better task execution | A deployed, running thing that didn't exist before |
| **Side effects** | None (or minimal API calls) | Creates repos, deploys services, modifies agent memory |
| **Reusable across projects** | Yes — general domain knowledge | Yes — same scaffold produces different apps |
| **Personalization** | None — same instructions for everyone | Core output — every user gets different software |
| **Human consent needed** | No — it's just knowledge | Yes — it deploys code and modifies infrastructure |
| **Analogy** | A textbook | A factory |

### The One-Line Test

> **If you removed all the markdown instruction files from the package and there's nothing left, it's a skill. If there's still a build pipeline, deployment server, and executable tools, it's a scaffold.**

---

## Scaffolds That Could Exist Today

These aren't hypothetical. Every one of these could be built with current technology, following the same pattern proven by ios-deploy-kit:

| Scaffold | One-line description | Comparable to building... |
|----------|---------------------|--------------------------|
| `ios-deploy-kit` | Native iOS apps with CI/CD and OTA deploy | **Already exists** |
| `chrome-ext-kit` | Chrome extensions with Web Store publishing | SyncLink extension, but for any agent |
| `telegram-bot-kit` | Telegram bots with hosting and command routing | Marcus/Santiago, but for any agent |
| `web-app-kit` | Full-stack web apps with auth, DB, and hosting | Any SaaS product |
| `api-kit` | REST/GraphQL APIs with auth, docs, and deploy | Any backend service |
| `iot-device-kit` | IoT firmware with OTA updates and home integration | Smart home sensors/actuators |
| `data-pipeline-kit` | ETL pipelines with scheduling and monitoring | Any data integration |
| `ml-deploy-kit` | ML model training, serving, and monitoring | Any ML product |
| `static-site-kit` | Blogs/docs sites with hosting and SEO | Any content site |
| `mobile-backend-kit` | Backend API with auth, sync, push, and admin | Any mobile app's server side |

Each one follows the same principle: **solve the infrastructure once, let agents personalize forever.**

---

## What This Means for Developers

The developer's role shifts from building applications to building scaffolds.

A developer who builds a Chrome extension scaffold isn't building one Chrome extension. They're building the factory that lets any agent build any Chrome extension for any user. The scaffold developer solves permissions, manifest configuration, store publishing, build bundling, and auto-reload — once. Every agent that uses the scaffold inherits those solutions.

The value moves upstream. Instead of competing to build the best Chrome extension, developers compete to build the best Chrome extension scaffold. The agent and its human decide what the extension actually does.

This is a new category of software product: **not the application, but the means of production for applications.**

---

**Michael Birklett**
Builder of applied AI systems, agentic platforms, and intelligent infrastructure.

*March 2026*

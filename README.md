<div align="center">

# Álvaro Villamarín

**Backend engineer @ Klikin** · Waylet / Repsol · Huelva, Spain

I build backends that hold at scale — and the AI tooling that makes the team ship them faster.

<p>
  <a href="https://www.linkedin.com/in/alvarovfon/"><img src="https://img.shields.io/badge/LinkedIn-Álvaro%20Villamarín-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://www.npmjs.com/~alvarovfon"><img src="https://img.shields.io/badge/npm-@alvarovfon-CB3837?style=flat-square&logo=npm&logoColor=white" alt="npm"/></a>
  <a href="https://skills.sh/alvarovfon/skills"><img src="https://img.shields.io/badge/skills.sh-24%20skills-111111?style=flat-square&logo=terminal&logoColor=white" alt="skills.sh"/></a>
  <a href="mailto:alvaro.vfon@gmail.com"><img src="https://img.shields.io/badge/email-alvaro.vfon@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

</div>

---

## 👋 What I'm doing now

- **Backend at Waylet (10M users)** — API design, third-party integrations and a payments
  orchestrator that spans several systems.
- **Migrating a legacy framework in production** — kraken.js → Express with no downtime:
  our own router and a multipart adapter compatible with Formidable.
- **Ephemeral environments per user story** — AWS ECS + GitHub Actions, one isolated
  environment per branch so dev and QA test before production.
- **AI-assisted delivery at team level** — MCP servers and LLM-first skills that teams at
  Klikin use every day, plus internal training to spread them.

## 🧠 AI-assisted delivery, concretely

I don't "use Copilot". I treat AI workflows as engineering artefacts: versioned, reviewed,
measurable and shared.

| Layer | What I built | Why it matters |
| :--- | :--- | :--- |
| **Team workflows** | MCP servers + skills at Klikin | Turns requirements, conventions and review rules into instructions agents can execute: specs, code review, commits/PRs, security. |
| **Open standards** | **[skills](https://github.com/AlvaroVFon/skills)** — 24 LLM-first skills, 250+ installs via skills.sh | TDD, refactor, ADR, code review, bug scans and security audits that any compatible agent can run the same way. |
| **Measurement** | **[opencode-agent-monitor](https://github.com/AlvaroVFon/opencode-agent-monitor)** — npm plugin | JSONL traces, live TUI and per-agent/model cost, so AI usage is observable instead of a black box. |
| **Runtime** | **[agents-runtime](https://github.com/AlvaroVFon/agents-runtime)** | Hexagonal agent runtime built from primitives: interchangeable LLM providers, tool system, event bus and reasoning identities. Every decision documented as an ADR. |

## 🚀 Featured work

| Project | What it is | Built with |
| :--- | :--- | :--- |
| **[skills](https://github.com/AlvaroVFon/skills)** | 24 LLM-first skills that teach coding agents to review, test, refactor and design software with the same standards every time. | Markdown · Python |
| **[agents-runtime](https://github.com/AlvaroVFon/agents-runtime)** | An agent runtime built from zero: hexagonal ports and adapters, swappable providers, tool pipeline, EventBus and reasoning identities. | TypeScript · Node.js |
| **[opencode-agent-monitor](https://github.com/AlvaroVFon/opencode-agent-monitor)** | OpenCode plugin, live TUI and CLI that trace LLM calls, agent delegations and tool calls, with per-agent cost breakdowns. | TypeScript · Node.js |
| **[ink-readable](https://github.com/AlvaroVFon/ink-readable)** | A calm, keyboard-first Markdown notes app with live preview, Vim motions, Mermaid, KaTeX and a Kanban planner. | Tauri 2 · Go · React 19 · SQLite |
| **[workout-app](https://github.com/AlvaroVFon/workout-app)** | REST API for athletes, coaches and routines, built test-first with 625 tests and 96% coverage. | TypeScript · Express · MongoDB · Redis · BullMQ |
| **[auth-service](https://github.com/AlvaroVFon/auth-service)** | Authentication and authorization service: JWT rotation, sessions, RBAC, MFA, audit log and multi-tenant apps. | TypeScript · Express 5 · MongoDB |


Also worth a look: **[secrets-vaults](https://github.com/AlvaroVFon/secrets-vaults)** (Go secrets vault + deployer),
**[design-patterns](https://github.com/AlvaroVFon/design-patterns)** (GoF in OO and functional TypeScript),
**[go-ecommerce-service](https://github.com/AlvaroVFon/go-ecommerce-service)** (Go REST API) and
**[dotfiles](https://github.com/AlvaroVFon/dotfiles)** (my Fedora setup).

## 💼 Previously

**Arcos Dorados (McDonald's Latin America)** — *Backend developer*
Identity Manager of the LatAm API: identity and user data for **100M+ users** under high concurrency.
Shipped duplicate-account merging over that base, rebuilt a legacy service with Repository/Factory/Strategy
and SOLID, and created the project's testing system from scratch (**1,000+ unit and e2e tests**).

`Node.js` `TypeScript` `Express` `MongoDB` `Redis` `Jest` `Datadog` `AWS CloudWatch`

## 🛠 Stack

- **Languages** — TypeScript · JavaScript · Go · SQL · Bash
- **Backend** — Node.js · NestJS · Express · REST · JWT & session auth · hexagonal architecture
- **AI** — MCP · LLM-first skills · agent runtimes · prompt design · LLM observability
- **Data** — MongoDB · PostgreSQL · Redis · SQLite
- **Infra** — Docker · GitHub Actions · AWS (ECS, CloudWatch) · Datadog · Linux

## 🧱 How I work

- **Tests are the spec.** Behavior gets a failing test before it gets an implementation.
- **Boundaries before frameworks.** A module should make sense without knowing which library is behind it.
- **Boring where it matters.** Explicit data flow, clear errors, observable systems.

## 📈 Contributions

<p align="center">
  <img src="./github-metrics.svg" alt="Contribution calendar for the last year" width="480" />
</p>

<p align="center"><sub>Public and private contributions, last 12 months.</sub></p>

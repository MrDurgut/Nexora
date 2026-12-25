# Nexora

**Your personal command center for work, finances, projects and infrastructure.**

![Status](https://img.shields.io/badge/status-planned-orange)
![Backend](https://img.shields.io/badge/backend-ASP.NET%20Core-512BD4)
![Frontend](https://img.shields.io/badge/frontend-Angular-DD0031)
![Database](https://img.shields.io/badge/database-PostgreSQL-4169E1)
![Deployment](https://img.shields.io/badge/deployment-Docker-2496ED)

Nexora is a self-hosted personal operations platform built for independent developers, freelancers and technical professionals. It brings financial tracking, project planning, client management, server monitoring and application deployment together in a single dashboard.

The long-term goal is to make it possible to manage the entire lifecycle of a project — from its original idea and development roadmap to GitHub integration, production deployment, infrastructure costs and client revenue — without switching between multiple disconnected tools.

> **Project status:** Planned / pre-MVP. This README describes the intended product and development roadmap. Features marked as incomplete are not yet available.

## Table of contents

- [Vision](#vision)
- [Core modules](#core-modules)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Deployment workflow](#deployment-workflow)
- [Development roadmap](#development-roadmap)
- [Security and privacy](#security-and-privacy)
- [Getting started](#getting-started)
- [Contributing](#contributing)
- [License](#license)

## Vision

Nexora aims to be a single place to:

- Understand your financial position, upcoming payments and cash flow.
- Plan personal and commercial projects using phases, milestones and tasks.
- Manage clients, freelance opportunities and project revenue.
- Monitor servers, websites, domains and infrastructure costs.
- Deploy applications from GitHub to your own Linux servers.
- Launch new projects from reusable templates.
- Automate operational tasks, alerts and backups.

The initial release will target a single owner and self-hosted installations. Multi-user workspaces, public SaaS hosting and advanced enterprise infrastructure are outside the initial scope.

## Core modules

| Module | Purpose |
| --- | --- |
| Dashboard | Unified overview of finances, projects, deadlines, servers and deployments. |
| Finance | Accounts, transactions, debts, receivables, budgets, subscriptions and financial reports. |
| Projects | Phase-based roadmaps, milestones, tasks, Kanban boards, time tracking and project notes. |
| Business | Clients, proposals, contracts, payments, project profitability and maintenance agreements. |
| Infrastructure | Servers, Docker services, websites, domains, TLS expiry, uptime and resource monitoring. |
| GitHub | Repository, branch, commit and release integration with verified webhooks. |
| Deployments | Controlled builds, releases, deployment logs, environment variables, health checks and rollbacks. |
| Project Launcher | Template-based project creation and repeatable infrastructure provisioning. |
| Automations | Scheduled jobs, notifications, backups and operational alerts. |

### Finance

- Manual tracking of bank, cash and other accounts.
- Income, expenses and transfers with categories.
- Debts, receivables, installments and payment reminders.
- Recurring income, expenses and subscriptions.
- Multi-currency transactions (including PLN, TRY, EUR and USD).
- Budgets, financial goals, balance history and cash-flow reports.
- Historical exchange-rate snapshots for consistent reporting.
- CSV import and export.
- Linking project revenue and infrastructure expenses to the finance module.

### Project and business management

- Personal, commercial and client projects.
- Project phases, milestones, tasks and subtasks.
- Task priorities, dependencies, deadlines and statuses.
- Kanban boards and phase completion tracking.
- Time logs, notes, attachments and reusable project templates.
- GitHub repository and deployed service associations.
- Client records, proposals, contracts and payment milestones.
- Project-level revenue, costs and profitability.

### Infrastructure and deployment

- Secure registration of multiple Linux servers through Nexora Agent.
- CPU, memory, disk, network and service health monitoring.
- Website uptime, response time, domain and TLS expiration tracking.
- Docker container and Docker Compose application management.
- GitHub-triggered or manually initiated deployments.
- Staging and production environments.
- Live deployment logs, health checks, release history and rollback.
- Traefik routing and HTTPS setup for supported domain configurations.
- Off-host backups, restore procedures and operational alerts.
- A separately recoverable update mechanism for Nexora itself.

## Technology stack

| Layer | Planned technology |
| --- | --- |
| Backend | C#, ASP.NET Core Web API (supported LTS .NET release) |
| Frontend | Angular, TypeScript, Tailwind CSS, Angular CDK |
| Database | PostgreSQL, Entity Framework Core |
| Authentication | ASP.NET Core Identity, secure session/token flow, 2FA |
| Background jobs | Hangfire |
| Live updates | SignalR |
| Server agent | .NET Worker Service |
| Infrastructure | Docker, Docker Compose, Traefik |
| Source control / CI | GitHub, GitHub App/API, GitHub Actions, webhooks |
| Monitoring | Agent metrics; Prometheus and Node Exporter when needed |
| Logging | Serilog and structured deployment logs |
| Storage | Local persistent volumes initially; S3-compatible backup storage later |
| Notifications | In-app notifications, Telegram Bot and email |
| Testing | xUnit, ASP.NET Core integration tests, Playwright |
| Optional later | Redis, external metrics storage |

Specific dependency versions will be pinned during implementation. Additional infrastructure will only be introduced when justified by actual requirements.

## Architecture

Nexora will use a conventional, single-project ASP.NET Core Web API. Backend features will be organized into folders and services within that project rather than split into multiple class-library projects or microservices.

The Angular application and the independently deployed server agent remain separate components. Background jobs initially run within the API host; a dedicated worker can be introduced later if workload isolation becomes necessary.

```mermaid
flowchart TD
    Owner[Owner] --> Web[Angular Dashboard]
    Web --> API[ASP.NET Core Web API]
    API --> DB[(PostgreSQL)]
    API --> Jobs[Hangfire Jobs]
    API --> GitHub[GitHub Integration]
    GitHub -->|Verified webhook| API
    Jobs --> Queue[Authorized deployment jobs]
    Queue --> Agent1[Nexora Agent - Production]
    Queue --> Agent2[Nexora Agent - Development]
    Agent1 --> Docker1[Docker and Traefik]
    Agent2 --> Docker2[Docker and Traefik]
    Agent1 -->|Metrics and job results| API
    Agent2 -->|Metrics and job results| API
```

The agents should initiate authenticated outbound connections or polling over HTTPS, avoiding the need to expose an unrestricted server-management endpoint. Deployments must be isolated from the control plane and use narrowly scoped agent permissions.

## Repository structure

The following is the intended structure; directories will be created as the relevant phases are implemented.

```text
Nexora/
├── Nexora.Api/
│   ├── Controllers/
│   ├── Models/
│   ├── DTOs/
│   ├── Data/
│   ├── Services/
│   ├── Repositories/
│   ├── Middleware/
│   ├── BackgroundJobs/
│   ├── Integrations/
│   └── Program.cs
├── Nexora.Web/
├── Nexora.Agent/
├── Nexora.Tests/
├── Nexora.sln
├── deploy/
├── templates/
├── docs/
├── .github/
│   └── workflows/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## Deployment workflow

The target deployment lifecycle is:

1. Register a server and authenticate its Nexora Agent.
2. Connect an authorized GitHub repository.
3. Select a branch, target server, environment and deployment configuration.
4. Trigger a deployment manually or through a verified GitHub webhook.
5. Build the application in an isolated build environment and produce an immutable versioned artifact/image.
6. Deploy the approved artifact to the target environment.
7. Run health checks and route traffic only after successful validation.
8. Stream sanitized logs to the dashboard and record the deployment outcome.
9. If validation fails, keep or restore the previous healthy version.

New project templates will eventually combine repository creation, environment provisioning and deployment into a repeatable workflow. Production deployment will require explicit authorization; automatic promotion is an opt-in setting. DNS and certificates depend on configuration and provider access.

Nexora will itself be deployable through this workflow after its initial bootstrap. A recovery mechanism outside the running Nexora instance must be available before self-updates are enabled.

## Development roadmap

**How to track progress:** check off an item only when it has been implemented, tested and verified against its acceptance criteria. GitHub renders these checkboxes directly. Update the phase status table as each milestone progresses.

| Phase | Milestone | Status |
| --- | --- | --- |
| 0 | Foundation | Not started |
| 1 | Identity & Application Core | Not started |
| 2 | Financial Management | Not started |
| 3 | Project Management | Not started |
| 4 | Business Management | Not started |
| 5 | Infrastructure & Monitoring | Not started |
| 6 | GitHub Integration | Not started |
| 7 | Deployment Engine | Not started |
| 8 | Project Launcher | Not started |
| 9 | Automation, Security & Release | Not started |

### Phase 0 — Foundation

- [ ] Create the public GitHub repository and initialize Git.
- [ ] Choose an open-source license and add a license file.
- [ ] Create the .NET solution and single ASP.NET Core Web API project.
- [ ] Initialize the Angular application.
- [ ] Create the initial PostgreSQL database configuration and EF Core migration.
- [ ] Configure local Docker Compose services.
- [ ] Add environment configuration and a safe `.env.example`.
- [ ] Configure API error handling, request validation, structured logging and API documentation.
- [ ] Establish frontend layout, routing, design tokens and reusable UI components.
- [ ] Add unit/integration test projects and baseline smoke tests.
- [ ] Configure CI for builds, tests and dependency/security checks.

**Exit criteria:** a fresh development environment can be provisioned from documented instructions, the API connects to the database, the frontend reaches the API, and CI passes without committed secrets.

### Phase 1 — Identity & Application Core

- [ ] Implement owner account initialization and secure authentication.
- [ ] Implement logout, session expiration and account recovery.
- [ ] Add two-factor authentication and recovery codes.
- [ ] Restrict protected API endpoints and routes.
- [ ] Add user preferences, time zone, currency and language settings.
- [ ] Build the authenticated dashboard shell and navigation.
- [ ] Add responsive layouts and light/dark theme support.
- [ ] Establish in-app notification and audit-event models.
- [ ] Implement dashboard summary endpoints and valid empty states.
- [ ] Test authentication and access control.

**Exit criteria:** the owner can securely sign in and use the dashboard, and unauthenticated requests cannot access private data.

### Phase 2 — Financial Management

- [ ] Define monetary data types, currency codes and account models.
- [ ] Implement accounts, categories and opening balances.
- [ ] Implement income, expenses and account transfers.
- [ ] Implement debts, receivables and installment schedules.
- [ ] Record debt payments without double-counting expenses or balances.
- [ ] Add recurring transactions, subscriptions and duplicate-safe scheduled processing.
- [ ] Add multi-currency reporting with stored exchange-rate snapshots.
- [ ] Add budgets, financial goals and upcoming payment reminders.
- [ ] Build finance dashboard, cash-flow charts and filtering.
- [ ] Implement CSV import/export with validation.
- [ ] Test balance calculations, transfers, rounding and recurring-job idempotency.

**Exit criteria:** the owner can accurately reconcile account balances, track liabilities and receivables, and view monthly income, expenses and cash flow.

### Phase 3 — Project Management

- [ ] Implement project creation, editing, archival and categorization.
- [ ] Implement phases, milestones, tasks and subtasks.
- [ ] Add priorities, due dates, statuses and task dependencies.
- [ ] Build phase-based roadmap and Kanban views.
- [ ] Calculate phase/project completion from a documented rule.
- [ ] Add project notes, links and attachments.
- [ ] Implement time tracking and manual time entries.
- [ ] Add reusable project and phase templates.
- [ ] Link project-related financial transactions.
- [ ] Add project activity history and test progress calculations.

**Exit criteria:** a project can be tracked from creation through completion with phases, tasks, deadlines and measurable progress.

### Phase 4 — Business Management

- [ ] Implement client records and contact information.
- [ ] Implement opportunities, proposals and their statuses.
- [ ] Add contract metadata and authorized document storage.
- [ ] Link clients to commercial projects.
- [ ] Add delivery dates, payment milestones and outstanding balances.
- [ ] Connect client payments to finance transactions.
- [ ] Track recurring maintenance and hosting agreements.
- [ ] Calculate project revenue, direct costs and profitability.
- [ ] Add client and business dashboard views.

**Exit criteria:** client work can be followed from proposal to delivery and payment, with linked project and financial records.

### Phase 5 — Infrastructure & Monitoring

- [ ] Create Nexora Agent as a .NET Worker Service.
- [ ] Implement agent registration, short-lived enrollment and credential rotation/revocation.
- [ ] Implement authenticated heartbeat, metrics and job-result communication.
- [ ] Add server inventory, CPU, RAM, disk, network and uptime metrics.
- [ ] Add read-only Docker container and service inventory.
- [ ] Implement website uptime and response-time checks.
- [ ] Track TLS expiration and domain renewal dates.
- [ ] Add service/server logs with appropriate access limits and secret redaction.
- [ ] Add downtime and resource-threshold alerts.
- [ ] Link infrastructure costs to finance records.
- [ ] Test disconnected/reconnected agents and failure scenarios.

**Exit criteria:** the dashboard can securely monitor enrolled servers and websites and report unavailable services without exposing unrestricted host access.

### Phase 6 — GitHub Integration

- [ ] Register a GitHub App with least-privilege permissions.
- [ ] Connect and disconnect authorized installations.
- [ ] List authorized repositories and branches.
- [ ] Associate repositories with Nexora projects.
- [ ] Display commit history and releases.
- [ ] Implement webhook signature verification and replay/duplicate protection.
- [ ] Store integration credentials securely and redact them from logs.
- [ ] Implement configurable branch and deployment triggers.
- [ ] Test invalid signatures, revoked access and duplicate events.

**Exit criteria:** an authorized repository is connected, repository information is available and valid webhook events are processed safely.

### Phase 7 — Deployment Engine

- [ ] Model deployment targets, environments, releases and job states.
- [ ] Implement durable deployment queue, cancellation and concurrency controls.
- [ ] Implement authorized, bounded agent operations and job execution.
- [ ] Support isolated Docker image builds (via CI or dedicated build runners).
- [ ] Support Dockerfile and Docker Compose deployment configurations.
- [ ] Manage encrypted environment secrets and scoped access.
- [ ] Integrate versioned images/artifacts and immutable release identifiers.
- [ ] Configure Traefik routing and application domain/TLS support.
- [ ] Implement production/staging separation and persistent-volume handling.
- [ ] Stream sanitized build/deployment output via SignalR.
- [ ] Implement readiness/health checks and safe traffic switching.
- [ ] Implement deployment history and rollback to a previous healthy release.
- [ ] Define safe database migration and backup requirements for updates.
- [ ] Implement initial bootstrap and independently recoverable Nexora self-update.
- [ ] Test failed builds, failed health checks, interruptions and rollback.

**Exit criteria:** an authorized GitHub-hosted Docker application can be deployed, monitored and rolled back safely from Nexora, including failure recovery.

### Phase 8 — Project Launcher

- [ ] Define reusable application template metadata and required inputs.
- [ ] Add ASP.NET Core Web API + Angular and static-site templates.
- [ ] Support an existing GitHub repository as a project source.
- [ ] Create repositories only with explicit authorization and scoped permissions.
- [ ] Add supported PostgreSQL, MySQL and Redis provisioning options.
- [ ] Add editable environment, domain, server and deployment configuration.
- [ ] Display a provisioning plan before remote changes are applied.
- [ ] Generate project and infrastructure records from launcher results.
- [ ] Implement retry/resume behavior for partial failures.
- [ ] Add cleanup and recovery procedures for unsuccessful provisioning.
- [ ] Document how users can add their own templates.

**Exit criteria:** a supported project can be launched from a template or repository with reproducible provisioning, deployment and status reporting.

### Phase 9 — Automation, Security & Release

- [ ] Add Telegram and email notifications with configurable preferences.
- [ ] Add reminders for debts, subscriptions, project deadlines and domain renewals.
- [ ] Add deployment and service outage notifications.
- [ ] Implement scheduled encrypted backups to an independent destination.
- [ ] Test database, persistent application data and configuration restoration.
- [ ] Review authorization, agent permissions and secret management.
- [ ] Add dependency updates, secret scanning and security reporting instructions.
- [ ] Run end-to-end, deployment failure and recovery tests.
- [ ] Optimize dashboard queries, metrics retention and background job performance.
- [ ] Add installation, upgrade, troubleshooting and recovery documentation.
- [ ] Publish a verified release and installation artifacts.
- [ ] Tag the first stable release after release criteria are met.

**Exit criteria:** documented setup, restart, backup, restore and release procedures work; core workflows are tested; the owner can operate Nexora reliably on a self-hosted server.

### Release milestones

| Milestone | Target scope |
| --- | --- |
| Personal management MVP | Phases 0–3 |
| Work and infrastructure hub | Phases 4–6 |
| Deployment-enabled beta | Phase 7 |
| First feature-complete release candidate | Phases 8–9 |
| Stable release | Verified release criteria and resolved blocking issues |

### Future ideas (not committed to the initial roadmap)

- Multi-user team workspaces and role-based permissions.
- Optional mobile companion or installable PWA.
- Bank integrations through approved APIs.
- Automated, privacy-conscious invoice/document extraction.
- Additional Git providers and container registries.
- Alerting rules, service dependency maps and richer analytics.
- External API and plugin/template marketplace.
- Optional infrastructure-as-code integrations.

## Security and privacy

Nexora is intended to manage financially sensitive records and infrastructure access. Security is a release requirement, not simply a future feature.

- Never commit actual financial records, production credentials, server secrets or private configuration.
- Provide example environment files with placeholder values only.
- Use HTTPS, authenticated agent communication and revocable, scoped credentials.
- Keep host-level Docker access away from the public-facing API and frontend.
- Treat builds and repository content as untrusted; do not run them with control-plane secrets or unrestricted host access.
- Avoid exposing PostgreSQL or internal agent interfaces unnecessarily.
- Encrypt sensitive stored configuration and protect encryption keys separately.
- Sanitize logs, webhook payloads and audit records to prevent credential leakage.
- Back up critical data independently and test recovery before relying on backups.
- Restrict production deployment actions and document recovery procedures.
- Never submit private financial data, credentials or sensitive logs to public GitHub issues.

A formal security reporting procedure will be published before the first public release.

## Getting started

Nexora is currently planned and not yet ready for installation. Setup commands will be documented after the development environment exists and has been verified.

The expected development prerequisites are:

- Git
- A supported .NET LTS SDK
- Node.js compatible with the project's Angular version
- Docker Engine or Docker Desktop with Docker Compose
- A GitHub account for repository integration development

The intended production target is a Linux server with Docker and Docker Compose. Exact requirements, bootstrap instructions and configuration options will be published as implementation progresses.

## Contributing

Issues, feature suggestions and focused contributions are welcome as the project develops.

- Discuss significant changes in an issue before implementation.
- Keep pull requests scoped and include relevant tests.
- Follow project conventions and update documentation when behavior changes.
- Use synthetic/example financial and infrastructure data.
- Do not disclose private information or credentials in issues, logs or pull requests.

Contribution and security policies will be finalized during development.

## License

An open-source license has not yet been selected. A license file will be added before public distribution under open-source terms.

---

**Nexora** — Manage what you build, what you earn and what you run.

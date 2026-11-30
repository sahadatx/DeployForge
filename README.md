<h1 align="center">🚀 DeployForge</h1>

<p align="center">
  <strong>A deployment control plane for platform engineering teams</strong>
</p>

<p align="center">
  Service Catalog · CI/CD · GitOps · Infrastructure · Policy · Reliability
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#features">Features</a> ·
  <a href="#documentation">Documentation</a>
</p>

<p align="center">
  <img src="images/banner.png" alt="DeployForge deployment control plane" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11 or newer">
  <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/FastAPI-API-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose">
  <a href="https://github.com/sahadatx/DeployForge/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/sahadatx/DeployForge/ci.yml?branch=main&style=flat-square&label=CI" alt="DeployForge CI status">
  </a>
</p>

<p align="center">
  <a href="#table-of-contents">Table of Contents</a> ·
  <a href="#author-and-contact">Author</a>
</p>

DeployForge brings service ownership, release approvals, build evidence, GitOps reconciliation, infrastructure changes, policy controls, and operational signals into one workspace-scoped platform. It coordinates repository-owned workflows and deployment providers; it does not hide their execution or replace them.

## Overview

Register services and their owners, define environments, then follow releases from request through approval, build, policy evaluation, and Kubernetes reconciliation. Durable jobs, ordered events, and audit records make each operation reviewable and recoverable.

The dashboard includes **Overview, Service Catalog, Deployments, GitOps, Environments, Infrastructure, Policies, Observability, Incidents, Audit Logs, and Settings**. The API is documented with OpenAPI at `/docs` when running locally.

The screenshots below use a local synthetic demo workspace. Each source image is Full HD (1920×1080).

<p align="center">
  <img src="images/01-overview.png" alt="DeployForge overview showing platform and workspace health" width="100%">
  <br><strong>Overview</strong>
</p>

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Quickstart](#quickstart)
- [Production and security](#production-and-security)
- [Configuration](#configuration)
- [Documentation](#documentation)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Development checks](#development-checks)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Frequently asked questions](#frequently-asked-questions)
- [Author and contact](#author-and-contact)

## Features

### Service catalog and Golden Paths

- Keep a searchable, workspace-scoped catalog of services, teams, owners, and lifecycle metadata.
- Register services from validated, versioned Golden Paths.
- Optionally provision private GitHub repositories from configured templates and track the durable job in the catalog.

<p align="center">
  <img src="images/02-service-catalog.png" alt="DeployForge service catalog with owners and lifecycle details" width="100%">
  <br><strong>Service Catalog</strong>
</p>

### Release orchestration and software supply chain

- Queue durable deployment requests with idempotency, bounded retries, cancellation, approvals, and an append-only event history.
- Dispatch repository-owned builds through **GitHub Actions, GitLab CI, or Azure DevOps**.
- Receive authenticated, replay-protected workflow callbacks; collect artifact digests, SBOMs, vulnerability results, signatures, and provenance.
- In production verification mode, validate signed artifacts, SLSA provenance, signed SBOM contents, and digest-bound Grype results against a configured Sigstore trust root.
- Promote an existing healthy artifact between environments without rebuilding it, while preserving environment approval and deployment checks.

<p align="center">
  <img src="images/03-deployments.png" alt="DeployForge deployment requests, approvals, and release history" width="100%">
  <br><strong>Deployments</strong>
</p>

### Kubernetes, GitOps, and progressive delivery

- Reconcile application releases through **Argo CD or Flux**, checking the intended manifest revision and, when enabled, the live OCI image digest.
- Review rollout state, promote or abort supported Argo Rollouts canary stages, and request an audited rollback to the prior healthy revision.
- Record target changes, operator actions, recovery attempts, and state transitions in the audit history.

<p align="center">
  <img src="images/04-gitops.png" alt="DeployForge GitOps targets, rollout status, and reconciliation history" width="100%">
  <br><strong>GitOps</strong>
</p>

### Environments and infrastructure

- Bind services to development, staging, and production environments with protection settings, quotas, destroy controls, and deployment freeze windows.
- Run Terraform or OpenTofu plan, apply, and drift workflows through repository-owned GitHub Actions.
- Require a separate operator to approve changed plans, and apply the exact saved-plan digest that was reviewed.

### Policy and reliability

- Evaluate versioned workspace policies in enforce or monitor mode for deployments, artifacts, and infrastructure changes.
- Support independently approved, expiring policy exceptions while keeping protected-environment and quota controls active.
- Define availability and latency SLOs, ingest bounded telemetry, track error budgets and burn rates, and manage firing, acknowledged, and resolved alerts.
- Coordinate incident ownership, escalation, response timelines, and reviewed postmortem drafts; optionally deliver trigger and resolve events to PagerDuty.
- Export traces and metrics to a configured OpenTelemetry Collector.

<p align="center">
  <img src="images/05-observability.png" alt="DeployForge SLO objectives, telemetry, and alerts" width="100%">
  <br><strong>Observability</strong>
</p>

### Identity and governance

- Use OIDC Authorization Code + PKCE for organization sign-in; local email/password accounts are available only in development mode.
- Scope services, environments, members, deployments, and operational records to workspaces and role-based access.
- Protect browser sessions with HttpOnly cookies and CSRF checks, and record privileged actions in Audit Logs.

### APK inspection

An isolated parser can return bounded Android package metadata, permissions, SDK details, signing-certificate fingerprints, and hashes. Uploaded APKs are not installed or executed. See the [APK inspection guide](docs/integrations/apk-inspection.md).

## Architecture

The API stores requests and state transitions. A background worker claims durable jobs and coordinates external CI, GitOps, and infrastructure systems. Signed callbacks return workflow results to DeployForge for validation and recording.

```mermaid
flowchart LR
    Operator([Platform operator]) --> UI[React dashboard]
    UI --> API[FastAPI control plane]
    API <--> DB[(SQLite or PostgreSQL)]
    DB --> Worker[Background worker]
    Worker --> CI[GitHub Actions · GitLab CI · Azure DevOps]
    CI -->|Authenticated callback| API
    Worker --> GitOps[Argo CD · Flux]
    GitOps --> K8s[Kubernetes]
    Worker --> IaC[Terraform · OpenTofu workflow]
    API --> Audit[Workspace-scoped audit history]
    Worker --> Audit
    API --> OTEL[OpenTelemetry Collector]
```

### Release lifecycle

```mermaid
flowchart LR
    Request[Release request] --> Approval[Environment approval]
    Approval --> Build[CI build and evidence]
    Build --> Policy[Artifact policy checks]
    Policy --> Reconcile[GitOps reconciliation]
    Reconcile --> Verify[Revision and health verification]
    Verify -->|Healthy| Complete[Deployment recorded]
    Verify -->|Failed or mismatched| Recover[Fail and recover to prior revision]
```

Build and infrastructure commands remain in the service or platform team's repositories. DeployForge dispatches configured workflows and validates their callbacks; it does not run those pipelines inside API requests.

DeployForge exports traces and metrics to an OpenTelemetry Collector but does not include telemetry storage or charting. PagerDuty owns on-call schedules and paging escalation policies. Argo Rollouts owns automated analysis, traffic routing, and canary stage progression.

## Quickstart

### Requirements

- Docker Engine and Docker Compose
- For direct development: Python 3.11+ and Node.js/npm

### Start the local control plane

```sh
docker compose up --build -d
```

The default local setup uses SQLite in a named Docker volume. Migrations run when the API starts. A clean install has no user, workspace, service, or deployment records; built-in Golden Paths are platform configuration.

Create a local operator account. The first local account becomes the platform administrator while first-user bootstrap is enabled. The command prompts for a password and confirmation (12–128 characters):

```sh
docker compose exec api python -m app.local_accounts set-password \
  --email you@example.com --create --display-name "Your Name"
```

Then open the dashboard, sign in, and create a workspace in **Settings**.

| Local service | URL |
|---|---|
| DeployForge dashboard | [http://localhost:5173](http://localhost:5173) |
| FastAPI / OpenAPI docs | [http://localhost:8000/docs](http://localhost:8000/docs) |
| Readiness endpoint | [http://localhost:8000/api/v1/health/ready](http://localhost:8000/api/v1/health/ready) |

Stop the services with `docker compose down`. The named database volume is retained; add `-v` only when you intend to remove local database data.

### Populate a local demo workspace

To explore connected dashboard records, seed a separate synthetic workspace for the local account:

```sh
docker compose exec api python -m app.demo_data seed --email you@example.com
```

The demo records are marked synthetic, provider targets are disabled, and repeated runs do not duplicate existing demo rows. See the [demo dataset guide](docs/operations/demo-dataset.md) for its contents and reset behavior.

You can also run the small example service separately from DeployForge:

```sh
docker compose -f examples/demo-service/compose.yaml up --build -d
```

It is available at [http://localhost:8090](http://localhost:8090). This service does not create fake deployment history. The [demo release path](docs/operations/demo-release-path.md) explains how its repository-owned build and staging GitOps workflow connects after provider setup.

### Run with PostgreSQL

The PostgreSQL Compose override requires a URL-safe `POSTGRES_PASSWORD` value:

```sh
export POSTGRES_PASSWORD="<your-url-safe-random-value>"
docker compose -f docker-compose.yml -f docker-compose.postgres.yml up --build -d
```

For production, use managed PostgreSQL with high availability and point-in-time recovery where available.

## Production and security

The `docker-compose.production.yml` overlay is a **single-host staging baseline**, not a production-scale architecture. It serves the built dashboard through an unprivileged Nginx container, keeps API and PostgreSQL off published host ports, and uses scoped secret files. TLS must terminate at a trusted reverse proxy in front of `127.0.0.1:8080`.

Production configuration requires PostgreSQL, OIDC with an explicit HTTPS callback, an HTTPS dashboard origin, a strong session secret, secure cookies, disabled development authentication, and verified identities for human approvals. CI and GitOps providers must be explicitly configured. Production releases fail closed when required policy or supply-chain verification is missing.

Start with the [staging operations runbook](docs/operations/staging-runbook.md), [production Kubernetes guidance](docs/operations/production-kubernetes.md), and [Policy-as-Code documentation](docs/policies.md). Do not commit `.env.production` or secret files. For recovery and governance, see the [PostgreSQL recovery drills](docs/operations/postgres-recovery-drills.md), [identity governance](docs/operations/identity-governance.md), and [break-glass access](docs/operations/break-glass-access.md) guides.

## Configuration

The local Compose defaults are suitable for development. Use [`.env.example`](.env.example) as the reference when configuring CI, GitOps, infrastructure, identity, telemetry, or other provider integrations. Provider-specific setup and credential scope are documented in the linked integration guides.

For staging and production, configure the required identity provider, database, callback URLs, and secrets through the deployment environment or secret manager. The [secret initialization script](scripts/init-production-secrets.sh) can create local secret files for the staging Compose setup. Keep `.env`, `.env.production`, and `secrets/` out of version control.

## Documentation

| Topic | Guide |
|---|---|
| First local demo | [Run an example service](docs/operations/first-demo.md) |
| Release workflow | [Demo CI, supply-chain, and staging GitOps path](docs/operations/demo-release-path.md) |
| Build integrations | [GitHub Actions](docs/integrations/github-actions.md) · [GitLab CI](docs/integrations/gitlab-ci.md) · [Azure DevOps](docs/integrations/azure-devops.md) |
| Kubernetes deployments | [Argo CD](docs/integrations/argocd.md) · [Flux](docs/integrations/flux.md) |
| Infrastructure | [Terraform and OpenTofu](docs/integrations/terraform-opentofu.md) |
| Golden Paths | [GitHub repository provisioning](docs/integrations/github-repositories.md) |
| Policy | [Policy-as-Code rules and exceptions](docs/policies.md) |
| Reliability | [Incident response](docs/operations/incident-response.md) · [Progressive delivery](docs/operations/progressive-delivery.md) |
| Operations | [Staging runbook](docs/operations/staging-runbook.md) · [Kubernetes operations](docs/operations/kubernetes-deployment.md) · [Audit export](docs/operations/audit-export.md) |
| Identity | [Identity governance](docs/operations/identity-governance.md) · [SCIM provisioning](docs/operations/scim-provisioning.md) · [Access reviews](docs/operations/access-reviews.md) |

## Technology stack

- **Dashboard:** React 19, TypeScript, Vite, React Router, Lucide React
- **API and worker:** Python 3.11+, FastAPI, Pydantic Settings, Uvicorn
- **Persistence:** SQLAlchemy 2 and Alembic; SQLite locally, PostgreSQL for production-style deployments
- **Operations:** Docker Compose; Nginx for the built production-style dashboard

## Project structure

```text
DeployForge/
├── backend/                 # FastAPI API, durable worker, integrations, migrations
├── frontend/                # React dashboard and browser end-to-end specs
├── services/apk-parser/     # Isolated APK metadata parser
├── docs/                    # Integration and operations guides
├── deploy/                  # Helm, backup, and audit-export assets
├── examples/                # Demo service and progressive-delivery example
├── images/                  # README banner and Full HD screenshots
├── docker-compose*.yml      # Local, PostgreSQL, and production-style setups
└── .github/workflows/       # CI and repository-owned workflow examples
```

## Development checks

```sh
(cd backend && python -m pip install -r requirements-dev.txt && ruff check app tests && pytest)
(cd frontend && npm ci && npm run typecheck && npm run build)
(cd frontend && npx playwright install chromium && npm run test:e2e)
docker compose config
```

Pull requests and pushes run backend audits and tests, PostgreSQL migration checks, frontend typechecking/builds, and Chromium end-to-end approval checks in [DeployForge CI](.github/workflows/ci.yml). Third-party GitHub Actions are pinned to full commit SHAs.

## Contributing

Contributions are welcome. Open an issue to discuss a larger change, then submit a pull request with a clear summary and any related documentation updates.

1. Create a focused feature branch.
2. Make the change and add or update relevant tests.
3. Run the applicable backend or frontend checks listed above.
4. Never include credentials, local database files, or secret files in a commit.

## License

There is currently no `LICENSE` file in this repository, so DeployForge does not declare an open-source license here.

## Acknowledgements

DeployForge is made possible by the teams and communities behind React, Vite, FastAPI, SQLAlchemy, Alembic, Docker, OpenTelemetry, Sigstore, Argo CD, Flux, Terraform, and OpenTofu, along with the CI and cloud providers it integrates with.

## Frequently Asked Questions

#### Does DeployForge run application builds or deployment commands itself?

No. DeployForge queues durable jobs and dispatches repository-owned CI or infrastructure workflows, then validates their authenticated callbacks. GitOps providers reconcile workloads in Kubernetes.

#### Can I explore the dashboard without connecting GitHub or a Kubernetes cluster?

Yes. Start the local stack and seed the synthetic demo workspace. The separate example service can also run locally; live provider workflows require their respective integrations to be configured.

#### Does DeployForge include a metrics, logs, and traces storage or dashboard backend?

No. It manages telemetry credentials, SLOs, evaluations, and alerts, and can export traces and metrics to an OpenTelemetry Collector. Storage and visualization come from connected telemetry systems.

#### Which providers are supported?

Build workflows support GitHub Actions, GitLab CI, and Azure DevOps. Kubernetes GitOps supports Argo CD and Flux. Terraform and OpenTofu runs currently use a repository-owned GitHub Actions workflow.

#### Which license applies?

No license has been declared in the repository yet. See the [License](#license) section.

## Author and Contact

**Sahadat Hossain**<br>
Maintainer of DeployForge

- 📧 Email: [pentester.sahadathossain@gmail.com](mailto:pentester.sahadathossain@gmail.com)
- 💼 LinkedIn: [linkedin.com/in/pentester-sahadat-hossain](https://www.linkedin.com/in/pentester-sahadat-hossain/)
- 🐙 GitHub: [github.com/sahadatx](https://github.com/sahadatx)
- 🌐 Portfolio: [sahadatx.github.io/Personal-Portfolio](https://sahadatx.github.io/Personal-Portfolio/)

Connect for collaboration, platform engineering, or open-source development.

---

<p align="center">Made with ❤️ by <strong>Sahadat Hossain</strong></p>

<p align="right"><a href="#overview">⬆️ Back to Top</a></p>

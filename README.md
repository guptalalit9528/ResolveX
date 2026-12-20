![ResolveX — Every Problem Deserves a Resolution](ResolveX_%20Every%20Problem%20Deserves%20a%20Resolution.png)

# ResolveX

**Every Problem Deserves a Resolution.**

ResolveX is a complaint-management platform designed to help people
report issues, track progress, and connect with the teams responsible
for resolving them.

The initial release focuses on college complaints, such as unclean
washrooms, damaged classroom furniture, broken fans or lights,
water-supply problems, and Wi-Fi issues. The architecture is being
designed to support future expansion into hospitals, municipalities,
workplaces, and other organizations.

> **Project status:** Phase 1 --- Foundation & Brand Shell --- is
> reported as completed. Phase 2 --- Multi-Organization Database Schema,
> Migrations & Security Roles --- is the next planned milestone. Check
> the repository task list and CI results for the latest status.

## Contents

-   [Project Goals](#project-goals)
-   [Core Capabilities](#core-capabilities)
-   [User Roles](#user-roles)
-   [Technology Stack](#technology-stack)
-   [Architecture](#architecture)
-   [Repository Structure](#repository-structure)
-   [Getting Started](#getting-started)
-   [Environment Configuration](#environment-configuration)
-   [Development Commands](#development-commands)
-   [Security Principles](#security-principles)
-   [Roadmap](#roadmap)
-   [Documentation](#documentation)
-   [Contributing](#contributing)
-   [License](#license)

## Project Goals

ResolveX aims to make complaint handling more transparent and
accountable by providing a central place to:

-   Submit complaints with relevant details and photo evidence.
-   Track complaint status and resolution progress.
-   Assign complaints to the responsible team.
-   Prioritize urgent and safety-related issues.
-   Record actions and status changes for accountability.
-   Give organization managers visibility into recurring issues and
    performance.

## Core Capabilities

The planned platform includes:

-   **Complaint reporting:** Submit an issue with its category,
    location, description, and optional attachments.
-   **Complaint tracking:** View the current status and complaint
    history.
-   **Assignment and workflow:** Support review, assignment, work
    progress, resolution, and feedback.
-   **Role-based access:** Provide different capabilities for students,
    maintenance staff, facility managers, and administrators.
-   **Notifications:** Inform users about important complaint updates.
-   **Organization-level configuration:** Configure categories,
    departments, locations, working hours, SLA policies, and workflow
    settings for each organization.
-   **Reporting and analytics:** Provide operational metrics and
    dashboards as later milestones are delivered.

Features listed as planned should not be assumed to be available until
implemented and tested.

## User Roles

  -----------------------------------------------------------------------
  Role                                Main responsibility
  ----------------------------------- -----------------------------------
  Student / Reporter                  Submit complaints and track their
                                      own reports.

  Maintenance Staff                   View assigned work and update
                                      progress or resolution details.

  Facility Manager                    Review, prioritize, route, and
                                      assign complaints.

  Administrator                       Manage users, organization
                                      settings, oversight, and escalated
                                      cases.
  -----------------------------------------------------------------------

Exact permissions are defined by the project's requirements and backend
authorization rules.

## Technology Stack

The current architecture plan specifies:

-   **Frontend:** React, TypeScript, Vite, Tailwind CSS
-   **Backend API:** NestJS REST API
-   **Background jobs:** NestJS worker process with pg-boss
-   **Database:** PostgreSQL
-   **Validation and shared contracts:** TypeScript and Zod
-   **Object/file storage:** S3-compatible storage, with MinIO for local
    development
-   **Email development/testing:** Mailpit with an SMTP-compatible
    configuration
-   **Local services:** Docker Compose
-   **CI:** GitHub Actions

Refer to the repository's package files and configuration for the exact
versions and currently available scripts.

## Architecture

ResolveX follows a **modular monolith** approach: related functionality
is kept in one codebase and separated into modules, while the API and
background worker can run as separate processes.

``` text
                    ┌────────────────────────┐
                    │   React Web Frontend   │
                    └────────────┬───────────┘
                                 │ HTTPS / REST
                    ┌────────────▼───────────┐
                    │      NestJS API        │
                    │ Auth, RBAC, Workflows  │
                    └──────┬─────────┬──────┘
                           │         │
                  ┌────────▼───┐  ┌──▼────────────┐
                  │ PostgreSQL │  │ Object Storage│
                  └────────▲───┘  └───────────────┘
                           │
                    ┌──────┴───────────┐
                    │ Background Worker│
                    │ Jobs & Outbox    │
                    └──────────────────┘
```

### Multi-organization design

The intended design supports multiple organizations within the platform.
Each organization should have its own users, departments, locations,
categories, complaints, and configuration.

Tenant isolation must be enforced by backend authorization and scoped
data access, with database constraints and automated tests used where
appropriate. Do not rely on frontend filtering alone for access control.

## Repository Structure

The planned monorepo structure is:

``` text
ResolveX/
├── apps/
│   ├── web/          # React web application
│   ├── api/          # NestJS REST API
│   └── worker/       # Background jobs
├── packages/
│   └── shared/       # Shared types, schemas, and domain rules
├── db/
│   └── migrations/   # Versioned SQL migrations
├── docs/             # PRD, SRS, decisions, walkthroughs
├── docker-compose.yml
├── .env.example
└── package.json
```

The actual repository may evolve as implementation progresses.

## Getting Started

### Prerequisites

Install the tools required by the current repository configuration:

-   Node.js (use the version specified by the repository, if configured)
-   npm
-   Docker and Docker Compose
-   Git

### 1. Clone the repository

``` bash
git clone https://github.com/guptalalit9528/ResolveX.git
cd ResolveX
```

### 2. Configure environment variables

``` bash
cp .env.example .env
```

Review `.env.example` and configure values for local development. Never
commit real credentials, API keys, or production secrets.

### 3. Start local infrastructure

``` bash
docker compose up -d
```

This is intended to start the services defined in `docker-compose.yml`,
including PostgreSQL, MinIO, and Mailpit.

### 4. Install dependencies

``` bash
npm install
```

### 5. Run the application

The exact scripts depend on the current `package.json` files. Inspect
available scripts before running them:

``` bash
npm run
```

Use the documented workspace scripts to start the web app, API, and
worker. Database migrations and seed commands should be run only after
checking the repository's current instructions.

> **Setup note:** This README describes the intended local setup from
> the architecture plan. Confirm all commands and environment variables
> against the current repository before using it in a production
> environment.

## Environment Configuration

The `.env.example` file is the source of truth for supported environment
variables. Common configuration areas include:

-   PostgreSQL connection and credentials
-   Session and authentication secrets
-   Object-storage endpoint, bucket, and credentials
-   SMTP settings
-   Application URLs and runtime environment

Use strong, unique secrets outside local development. Do not reuse
development credentials in production.

## Development Commands

Common commands, subject to the scripts present in the repository:

``` bash
# List available npm scripts
npm run

# Start local infrastructure
docker compose up -d

# Stop local infrastructure
docker compose down
```

Run linting, type checks, unit tests, integration tests, and migrations
using the scripts defined in the root and workspace `package.json`
files. A command should only be considered successful after it has
actually completed successfully.

## Security Principles

ResolveX is intended to follow these principles:

-   Enforce authentication and authorization on the server.
-   Scope all organization-owned data access to the current user's
    organization.
-   Protect complaint attachments with authorization checks and
    controlled access URLs.
-   Validate and sanitize uploaded files on the server.
-   Keep audit logs and status history append-only for the runtime
    database role.
-   Store secrets in environment-specific secret management, not source
    control.
-   Test cross-organization access attempts explicitly.
-   Use HTTPS and secure session settings in deployed environments.

These are design requirements; deployment security depends on correct
implementation and verification.

## Roadmap

### Milestone 1 --- Core Working MVP

1.  Foundation, brand shell, shared domain types, and transition rules
2.  Multi-organization schema, migrations, database roles, and audit
    protections
3.  Authentication, role-based access control, and tenant scoping
4.  Complaint submission, photo handling, and tracking
5.  Workflow, assignment, staff interface, resolution, and feedback

### Milestone 2 --- Automation and Escalations

-   SLA calculations and working-hours calendars
-   Scheduled escalation and auto-closure jobs
-   In-app notifications and email delivery with retries

### Milestone 3 --- Enterprise Readiness and Operations

-   Role-specific dashboards and analytics
-   Security and accessibility verification
-   Tenant-isolation, load, and recovery testing
-   API documentation and production deployment runbook

Roadmap items are not necessarily implemented yet. Use the task
checklist and test reports to determine completion.

## Documentation

Look in `docs/` for project documents, where available:

-   Product Requirements Document (PRD)
-   Software Requirements Specification (SRS)
-   Architectural decisions register (`DECISIONS.md`)
-   Implementation plan and task checklist
-   Phase walkthroughs and test evidence

## Contributing

1.  Review the PRD, SRS, and architectural decisions before changing
    behavior.
2.  Keep changes focused and consistent with the existing architecture.
3.  Add or update tests for new functionality, especially permissions
    and tenant isolation.
4.  Run relevant checks before opening a pull request.
5.  Update documentation and the task checklist when requirements or
    implementation status change.
6.  Never report tests or security checks as passing unless they were
    executed.

## License

No license information was provided in the project context. Add a
`LICENSE` file and update this section before distributing or accepting
external contributions.

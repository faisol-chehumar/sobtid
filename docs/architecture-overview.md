# Architecture Overview

## Summary
Sobtid Phase 1 is designed as a web-first education platform with a clear separation between user-facing experience and backend business logic. The architecture prioritizes speed of delivery, operational clarity, and room for controlled growth without introducing unnecessary complexity too early.

The system uses a separate `Next.js` frontend and `NestJS` backend in a `pnpm + Turborepo` monorepo. The frontend serves parents and admins in a single web application, while the backend owns exam, content, scoring, reporting, and asset-related business logic. Authentication starts in the frontend with `Auth.js`/NextAuth and is bridged to the backend through verified tokens.

## Architecture Goals
- Keep Phase 1 lean and fast to ship
- Preserve a clean boundary between frontend and backend
- Support reliable exam-taking and result generation
- Keep content operations manageable for admins
- Stay simple enough for a small team to operate
- Remain extensible for later personalization and predictive features

## System Context
Primary actors:
- Parent
- Child using a parent-initiated exam session
- Admin

Primary flows:
- Parent signs in and manages child profiles
- Child takes a mock exam
- Backend scores the attempt and generates a report snapshot
- Parent views results and progress history
- Admin manages question bank, assets, and exams

## High-Level Architecture

### Frontend: `Next.js`
- Hosts the parent dashboard, exam-taking flow, and admin console
- Uses `shadcn/ui` as the base UI system
- Handles authentication and session UX with `Auth.js`/NextAuth
- Enforces frontend route protection for parent and admin areas
- Calls the backend API for domain operations

### Backend: `NestJS`
- Owns business logic and domain rules
- Exposes APIs for children, exams, attempts, reports, question bank, and asset workflows
- Verifies frontend-issued backend-facing tokens
- Computes scores and per-skill breakdowns
- Stores immutable report snapshots at attempt submission time

### Database: `Postgres`
- Primary system of record for users, children, questions, exams, attempts, and reports
- Supports relational integrity for exam and reporting workflows
- Suitable for later analytics and trend queries

### Object Storage: S3-Compatible
- Stores question images and uploaded assets
- Keeps app services stateless
- Supports local and production-compatible asset handling

## Monorepo Structure
Recommended baseline structure:

```text
apps/
  web/        # Next.js frontend
  api/        # NestJS backend
packages/
  contracts/  # Shared DTOs or schema contracts if needed
  config/     # Shared lint, tsconfig, or env helpers if needed
docs/
  adr/        # Architecture decision records
```

The monorepo exists to simplify shared tooling, shared types where justified, and consistent local development. It should not be used to blur service boundaries.

## Key Subsystems

### Authentication and Authorization
- Frontend owns sign-in, session management, and route-level protection
- Backend trusts only verified tokens, not raw frontend session state
- Parent access is scoped to their own children and attempts
- Admin access is limited to privileged routes and APIs
- Child exam sessions are controlled by parent or admin workflows rather than standalone child accounts in Phase 1

### Exam Delivery
- Exams consist of manually curated questions
- Phase 1 supports multiple-choice and image-based questions
- Attempts should support start, autosave, resume, and final submission
- Submission triggers scoring and report generation

### Scoring and Reporting
- Scoring logic runs in the backend
- Results include total score, per-skill breakdown, weak-area ranking, and simple next-focus guidance
- Report snapshots are stored at submission time so historical views remain stable even if content changes later

### Admin Content Operations
- Admins create and manage questions and exams
- Questions include skill tags, metadata, status, and optional image assets
- AI can draft questions or explanations internally, but admin review is mandatory before publish

## Deployment Topology

### Frontend Deployment
- Deploy `Next.js` app to Vercel
- Use environment variables for auth configuration, backend API URL, and shared secrets as needed

### Backend Deployment
- Deploy `NestJS` app to a DigitalOcean Droplet with Docker Compose
- Keep a single deployable backend service in Phase 1
- Add reverse proxy, TLS, and environment configuration as part of deployment setup

### Local Development
- Use Docker Compose for local infrastructure such as `Postgres` and optional object storage
- Support running apps inside Docker or directly on the host while keeping the Docker workflow valid

## Data Ownership
- Frontend owns presentation, route composition, and session UX
- Backend owns domain rules, persistence, scoring, reporting, and authorization enforcement
- Database is the source of truth for transactional and historical exam data
- Object storage is the source of truth for uploaded media assets

## Phase 1 Constraints
- Single business tenant
- Generic readiness reporting, not school-specific prediction
- No adaptive exams yet
- No payment system in product yet
- No microservices or Kubernetes
- AI remains an internal productivity layer, not a user-facing dependency

## Evolution Path
- Add richer skill analytics and targeted practice in Phase 2
- Add predictive models and adaptive assessment only after enough attempt data exists
- Introduce more advanced content pipelines and multi-school configuration in later phases
- Split services further only when operational or scaling pressure justifies it

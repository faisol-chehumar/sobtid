# ADR 0001: Phase 1 Architecture Baseline

## Status
Accepted

## Date
2026-04-21

## Context
Sobtid is starting as a narrow, validation-focused product for parents preparing young children for competitive elementary school entrance exams in Thailand. The system must support mock exams, scoring, weak-area feedback, content administration, and basic progress tracking without over-engineering the first release.

Several architectural choices affect delivery speed, operational complexity, and long-term flexibility:
- whether frontend and backend should be separate from day 1
- how authentication should work across that boundary
- whether the system should be multi-tenant from the start
- how media assets should be stored
- how the backend should be deployed for the MVP

The chosen baseline should favor fast execution, clean boundaries, and moderate extensibility.

## Decision
Adopt the following Phase 1 architecture baseline:

1. Use a separate `Next.js` frontend and `NestJS` backend in a `pnpm + Turborepo` monorepo.
2. Keep parent and admin interfaces in the same `Next.js` application.
3. Use `Auth.js`/NextAuth in the frontend for login and session management.
4. Use a frontend-to-backend JWT bridge so the backend can verify authenticated calls independently.
5. Use `Postgres` as the primary database.
6. Use S3-compatible object storage for question images and uploaded media.
7. Use `shadcn/ui` as the base UI component system.
8. Treat the business as single-tenant in Phase 1.
9. Deploy the frontend to Vercel.
10. Deploy the backend to a DigitalOcean Droplet using Docker Compose.
11. Use Dockerized local development to keep environments reproducible.

## Rationale

### Separate `Next.js` and `NestJS`
- Keeps frontend and backend responsibilities explicit from the start
- Avoids a later extraction of business-critical backend logic from the frontend app
- Fits the expected product direction of richer admin, reporting, and exam logic

### Monorepo with `pnpm + Turborepo`
- Keeps developer workflow simple while still supporting separate applications
- Makes shared tooling and optional shared contracts practical
- Reduces coordination overhead for a small team

### Same-app admin
- Avoids unnecessary app sprawl in the MVP
- Allows shared auth, layout, and design system usage
- Keeps delivery faster while preserving route-level separation

### `Auth.js`/NextAuth plus JWT bridge
- Provides mature frontend auth/session handling for the web app
- Keeps backend authorization explicit instead of coupling it directly to frontend session tables
- Allows the backend to remain independently verifiable and deployable

### `Postgres`
- Strong fit for relational domain models such as exams, questions, attempts, and reports
- Supports future analytics and reporting without premature specialization

### S3-compatible object storage
- Avoids storing images in the database
- Keeps services stateless and easier to deploy
- Works well across local and production environments

### DigitalOcean Droplet with Docker Compose
- Simpler than Kubernetes for the current stage
- Gives enough control for backend deployment without introducing platform complexity too early
- Matches the preference for Dockerized operation

### Vercel for frontend
- Good fit for `Next.js`
- Reduces operational effort for the web layer

### Single-tenant Phase 1
- Avoids early schema and authorization complexity
- Matches the current business model and validation scope

## Consequences

### Positive
- Fast and pragmatic MVP path
- Clear service boundaries
- Deployment model aligned with preferred hosting platforms
- Room to grow into richer reporting and personalization later

### Negative
- Auth flow is more complex than an all-in-one app
- Operating Vercel plus DigitalOcean introduces cross-platform coordination
- Docker Compose on a Droplet requires some manual infrastructure care

### Deferred
- Multi-tenant architecture
- In-product payments
- Adaptive exams
- School-specific prediction
- Microservices and Kubernetes
- User-facing AI recommendations beyond simple deterministic guidance

## Alternatives Considered

### `Next.js` full-stack app first
Rejected because it would be faster initially but would weaken service boundaries and likely force a backend separation later once exam logic and admin workflows expand.

### Backend-owned auth
Rejected because it adds more work to build sign-in and session UX that `Auth.js` already handles well in the frontend.

### Database blob storage for images
Rejected because it increases database weight and is a poor fit for uploaded media at scale.

### Multi-tenant from day 1
Rejected because it adds unnecessary complexity before the core product loop is validated.

### Kubernetes for backend deployment
Rejected because the operational overhead is not justified for the MVP.

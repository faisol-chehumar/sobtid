# Sobtid

Sobtid is a focused education platform for parents preparing young children for competitive elementary school entrance exams in Thailand.

The product starts with a narrow, validation-first approach: mock exams, scoring, weak-area feedback, and progress tracking. Over time, it is intended to evolve into a more structured learning system with targeted practice, predictive insight, and stronger content operations.

## Current Documentation
- [Project Overview](/Users/sol/Works/sobtid/docs/project-overview.md)
- [Phase 1 Plan](/Users/sol/Works/sobtid/docs/phase1-plan.md)
- [Architecture Overview](/Users/sol/Works/sobtid/docs/architecture-overview.md)
- [ADR 0001: Phase 1 Architecture Baseline](/Users/sol/Works/sobtid/docs/adr/0001-phase1-architecture.md)

## Intended Phase 1 Technical Direction
- `Next.js` frontend deployed on Vercel
- `NestJS` backend deployed on DigitalOcean
- `pnpm + Turborepo` monorepo
- `Auth.js`/NextAuth for authentication
- `shadcn/ui` as the base UI component system
- `Postgres` as the primary database
- S3-compatible object storage for question images and uploaded assets
- Dockerized local development and production-ready backend container workflow

## Product Direction
- Parent-led exam prep workflow
- Child-friendly mock exam experience
- Admin-managed content and exam operations
- AI used as an internal accelerator, not the core product experience

## Status
This repository currently contains planning and product context documents. Application scaffolding has not been created yet.

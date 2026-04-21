# Phase 1 Plan

## Summary
Phase 1 is a validation-focused MVP. The goal is to prove that parents find enough value in the mock exam and feedback loop to use the product repeatedly and eventually pay for it. The release should stay narrow and reliable: parent-led usage, web-first delivery, full mock exams as the main value unit, and generic readiness reporting before school-specific prediction.

The technical direction is a separate `Next.js` frontend and `NestJS` backend in a `pnpm + Turborepo` monorepo. The frontend and admin live in the same app, use `shadcn/ui` as the base component system, deploy to Vercel, and authenticate with `Auth.js`/NextAuth. The backend deploys to a DigitalOcean Droplet with Docker Compose, uses `Postgres`, and stores question images and uploaded assets in S3-compatible object storage.

## Scope
- Web-first product for parents, children, and admins
- Parent dashboard, child exam-taking flow, and admin console
- Full mock exams with multiple-choice and image-based questions
- Basic scoring, weak-area summaries, and attempt history
- Manual content curation with admin review
- AI assistance only for internal drafting workflows
- Manual or off-platform payment validation

## Phase 1 Checklist

### Product
- Parent sign-in and account management
- Child profile creation and management
- Exam assignment and launch flow
- Child-friendly exam runner
- Support for multiple-choice and image-based questions
- Exam submission and score calculation
- Parent results dashboard
- Weak-area summary by skill/category
- Attempt history and basic progress tracking

### Admin and Content
- Admin role and protected admin routes
- Question bank with tags, skills, difficulty, and status
- Manual question creation and editing
- Image upload and attachment for image-based questions
- Exam builder from selected questions
- Publish and unpublish workflow
- AI-assisted internal draft generation for questions and explanations
- Mandatory admin review before publish

### Backend
- Role-based auth integration between frontend and backend
- Child, question, exam, attempt, and report models
- Start, save, resume, and submit attempt endpoints
- Scoring service with per-skill aggregation
- Report snapshot stored at submission time
- Parent data isolation
- Audit logs for admin content changes

### Frontend
- Shared public and private app shell in one `Next.js` app
- Parent dashboard pages
- Child exam-taking pages
- Admin content and exam management pages
- `shadcn/ui` base components and design tokens
- Responsive layouts for mobile and tablet use

### Ops and Delivery
- Monorepo with separate frontend and backend apps
- Shared package(s) for types or config if needed
- Dockerized local development
- Production-ready Docker setup for backend
- Vercel deployment for frontend
- DigitalOcean Droplet and Docker Compose deployment for backend
- Postgres and S3-compatible storage wiring
- Trunk-based branching workflow

## Technical Direction

### Repo and Apps
- Monorepo structure:
  - `apps/web` for `Next.js`
  - `apps/api` for `NestJS`
  - `packages/ui` only if shared UI abstraction becomes necessary after initial setup
  - `packages/types` or `packages/contracts` for shared DTO or schema types if needed
- Use Turborepo pipelines for dev, build, lint, test, and typecheck.
- Keep the admin inside the same `Next.js` app under protected route groups instead of creating a separate admin app.

### Authentication and Auth Boundary
- `Auth.js`/NextAuth lives in the frontend app and handles user login and session UX.
- Backend does not own login screens or session UX.
- Frontend calls backend using a JWT bridge pattern:
  - frontend resolves authenticated user session
  - frontend obtains or signs a backend-facing token
  - backend verifies token and applies role and ownership checks
- Phase 1 roles:
  - `parent`
  - `admin`
  - `child-session` as an application state or session concept, not a full standalone login role unless implementation needs it
- Parent and admin accounts are authenticated users; child exam-taking is launched through a controlled parent or admin flow.

### Data and Storage
- Primary DB: `Postgres`
- ORM: `Prisma` recommended for speed and schema clarity
- Asset storage: S3-compatible object storage for question images and uploaded media
- Core entities:
  - `User`
  - `ChildProfile`
  - `Skill`
  - `Question`
  - `QuestionAsset`
  - `Exam`
  - `ExamQuestion`
  - `ExamAttempt`
  - `AttemptAnswer`
  - `ReportSnapshot`
  - `AuditLog`

### Deployment and Environments
- Local development:
  - Docker Compose for `Postgres`, object-storage-compatible service if needed for local dev, backend app, optional frontend container
  - developers can still run `Next.js` directly outside Docker if preferred, but the Docker path must be maintained and working
- Production:
  - frontend on Vercel
  - backend on DigitalOcean Droplet with Docker Compose
  - managed or self-hosted Postgres can be chosen later, but the plan assumes stable Postgres connectivity from both apps
- Environment strategy:
  - separate env files for web and api
  - shared secret handling for JWT bridge, DB, storage, and CORS or origin config

## Public Interfaces and Behavior

### Frontend Routes
- parent dashboard
- child profile pages
- exam-taking flow
- results and history views
- admin question bank
- admin exam builder

### Backend API Areas
- auth context verification
- child profile management
- question bank CRUD
- exam CRUD and publish
- attempt start, save, resume, and submit
- report retrieval
- asset upload coordination

### Result and Report Output
- total score
- per-skill breakdown
- weak-skill ranking
- simple next-focus recommendations from deterministic templates or rules
- attempt history per child

## Test Plan
- Auth and access:
  - parent cannot access other parents' children or attempts
  - admin routes are protected
  - backend rejects invalid bridged JWTs
- Exam flow:
  - start, autosave, resume, submit
  - one final submission only
  - score correctness for multiple-choice and image-based questions
- Content flow:
  - create, edit, publish, and archive question
  - image upload and render in question and exam flow
  - exam builder only accepts valid published questions
- Reporting:
  - correct per-skill aggregation
  - historical report snapshots remain stable after later content edits
- Deployment and dev:
  - local Docker environment boots cleanly
  - frontend works against backend in local and deployed environments
  - storage URLs and asset access work in both local and prod

## Assumptions and Defaults
- Phase 1 uses generic readiness tracking, not school-specific prediction.
- Full mock exams are the primary product unit.
- Payments are handled off-platform during validation.
- AI is admin-only and never auto-publishes content.
- Trunk-based development is the branch strategy.
- Backend deployment is intentionally simple operationally: one Droplet, Docker Compose, no Kubernetes.

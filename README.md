# OnboardX

OnboardX is a Next.js application for employee onboarding. It brings the new-hire checklist, HR reviews, document signing, and IT asset provisioning into one workflow.

[Deployment guide](deployment.md) · [Environment configuration](.env.example)

## What it does

- Gives HR a cohort dashboard for onboarding progress, reviews, and employee records.
- Gives new hires a portal for onboarding tasks, documents, equipment status, benefits, and training.
- Tracks IT equipment from inventory through provisioning, assignment, and return.
- Organizes job requisitions, approvals, document signatures, compliance workflows, and reporting lines.

## Quick start

Requires Node.js 20 or newer, npm, and Git.

```bash
git clone https://github.com/ahmed-abu-baker/onboard.git
cd onboard
npm ci
npm run db:generate
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The local demo uses the built-in store with `DATABASE_URL` unset. For a PostgreSQL setup, configure the variables in [`.env.example`](.env.example) with your own values and follow the [deployment guide](deployment.md).

## Usage

| Area | Route | What to try |
| --- | --- | --- |
| HR dashboard | `/dashboard` | Review a cohort, check onboarding progress, and inspect employee records |
| New-hire portal | `/portal` | Work through onboarding tasks, documents, and training |
| IT assets | `/assets` | Review inventory and track equipment assignments |
| Requisitions | `/requisitions` | Follow a hiring request through approvals |
| Documents | `/documents` | Assign templates and try the signature workflow |
| Compliance | `/compliance` | Review certification and employment verification workflows |
| Org chart | `/org-chart` | Browse departments and reporting lines |

Use the demo personas to explore the administrator, HR manager, IT provisioner, and employee views. The [role definitions](lib/rbac.ts) describe the access available to each persona. Use sample employee records when exploring local workflows or integrations.

## Validation

```bash
npm test
npx tsc --noEmit
npm run build
```

The [unit tests](test/unit-tests.mjs) cover data masking, audit helpers, onboarding metrics, and currency conversion. TypeScript checks and the production build cover the application code.

## Documentation

| Path | Covers |
| --- | --- |
| [`app/`](app) and [`components/`](components) | Next.js App Router pages, API handlers, and reusable React UI |
| [`lib/`](lib) | Application logic, role definitions, and local storage |
| [`prisma/`](prisma) | PostgreSQL schema and seed data |
| [`package.json`](package.json) | npm scripts and versions for Next.js, React, TypeScript, Tailwind CSS, and Prisma |
| [Deployment guide](deployment.md) | Hosting options, configuration, and database setup |

## License

MIT

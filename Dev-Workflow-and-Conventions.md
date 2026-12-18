# Dev Workflow and Conventions

Sources: [CONTRIBUTING.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/CONTRIBUTING.md) (short version), [docs/WORKFLOW.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/WORKFLOW.md) (full), [docs/HANDOFF.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/docs/HANDOFF.md) (decisions and current state). AI agents are told to read HANDOFF then WORKFLOW at the start of every session.

## Issues

Work comes from GitHub issues: **epics** (label `type:epic`, one vertical feature) with **sub-issues** (what one PR can close). Bodies have Summary, Figma, Spec, Details, Acceptance criteria (checkboxes), Dependencies, Out of scope. Labels: `area:*` (storefront, admin, backend, cms, infra, data, seo, integration, design, builder), `type:*`, `priority:p0|p1|p2`, `client:*`, `status:in-progress|blocked|in-review` (set it when you start, get stuck or open the PR). Milestones are slices. Close an issue only when every acceptance checkbox is verified.

## Branches and commits

- Branch from `main`: `feat|fix|chore|docs|design|test|refactor|perf|ci/<issue#>-<slug>`. **Never commit to `main`** (the hook and CI both refuse).
- **Conventional Commits with the issue number:** `feat(store): category filters (#42)`. Small commits; push after each deliverable.
- One worktree per concurrent agent or session.

## Pull requests

Fill the PR template ([.github/pull_request_template.md](https://github.com/raihan-uddin/tech-ecommerce/blob/main/.github/pull_request_template.md)): summary, `Closes #n`, Figma frames, assumptions, tests run, definition of done. CI and guardrails must be green ([[Dev Testing and CI]]). **The lead (the main Claude session, under the owner's delegation) reviews and merges**; contributors and agents do not merge. Merge commits are used so stacked branches stay valid, and the branch is updated from fresh `main` with CI green before each merge. Docs-only PRs skip heavy CI.

## Code rules

- **Simplest code that meets the issue.** No unrequested features, abstractions or drive-by reformatting; every changed line traces to the issue. Turn acceptance criteria into tests first (WORKFLOW section 9).
- **Client-neutral code**; values live in `clients/<id>/` ([[Dev Clients and Themes]]).
- **Tokens only** for styling. Business details come from admin settings.
- **Server-side permissions and audit** for every admin write ([[Dev Admin Extensions RBAC and Audit]]).
- Every UI change is checked on desktop and mobile, English and Bangla where in scope, and both clients build.
- Migrations are reversible; seeds are idempotent.
- Update `docs/HANDOFF.md` when the next session needs to know something.

## The AI team

Role definitions are in [.claude/agents/](https://github.com/raihan-uddin/tech-ecommerce/blob/main/.claude/agents): solution architect, product analyst, backend, storefront, admin, design-system, integrations, data, devops, security (read-only), performance, localization, QA, and the read-only `project-reviewer`. Each reads HANDOFF and WORKFLOW first, works only on the issues it is given, on its own branch, and never merges. A typical slice: refine the epic, backend first, then storefront and admin in separate worktrees, QA, review, PR, lead merges. At most three code-writing agents run at once. Auth, checkout and payment changes also get a security review.

## Public repository rules

The repository is public, and so is this wiki. Never commit or paste:

- secrets, tokens, env files (only `.env.example` with dummy values), server addresses or hostnames, account identifiers, or private notes;
- design exports (`.fig`, PDFs, image exports, zips) or files over 5 MB (large files go on GitHub Releases);
- another site's scraped data. Never bypass a website's bot protection, and do not use a client's current legacy website as a data source.

Hooks and gitleaks enforce part of this; the rest is your judgment.

## Where decisions live

Decisions already made are in HANDOFF section 2 and the ADRs; do not re-open them without the owner. Ask owner decisions as small multiple-choice questions, recommended option first.

## Personal skill use

- Before substantive work, read the clearly applicable skills, name them briefly, follow their workflows, and verify relevant outputs. Keep application-specific commands in the application repository.
- Use the smallest non-overlapping skill set. If a required skill or environment is unavailable, state the missing gate and continue with useful in-scope work.

## Routing

- Use `efficiency-implementation` by default for development tasks. It supplies model routing and main-chat execution across existing development skills while retaining their delivery and validation evidence requirements. For standalone research, use its Luna reader workflow without adding development gates.
- Give delegated reading, research, discovery, and factual summaries to `gpt-6-luna`. Batch related reads; Luna returns concise findings, exact source paths/links, and uncertainty to the main orchestrator, which retains decisions and correctness judgment. Governing instruction reading and source inspection integral to implementation or review remain with that role.
- Use `gpt-6.1-sol` in the main chat for all code-related work: orchestration, planning, architecture, implementation, debugging, configuration, tests, integration, validation, and review. Only `gpt-6-luna` research/readers may be subagents. Do not spawn Sol/Astra planners, implementers, validators, or reviewers, or create/fork/hand off to another task or chat as a workaround. This default overrides dispatch and agent-independence requirements in `fullstack-delivery`, `fullstack-efficient`, `independent-validation`, and unchanged upstream skills, including `requesting-code-review`. Keep risk-specific checks and perform self-review in this chat; never claim independent review occurred.
- Set `model: "gpt-6-luna"`, explicit reasoning, and `fork_turns: "none"` for compact reader packets only. Readers are leaves. Explicit later user/runtime restrictions win. If Luna is unavailable, report the limitation and perform necessary permitted reading in the main chat without claiming Luna ran. Luna handles no secrets, edits, or implementation/validation checks and stops interactive flows at unexpected states; the main agent handles those steps. A skill cannot switch the main model; disclose a mismatch without dispatching Sol as a workaround.
- Use `fullstack-delivery` for app briefs, execution-plan refinement, and end-to-end delivery; default to its `light` profile with the main-chat policy above. Use `fullstack-efficient` when requested or when the brief asks for token-efficient delivery; its token-first context policy applies alongside the same main-chat/Luna-only restriction.
- Use `independent-validation` for the risk-based implementation evidence gate. Use `tokenomics-audit` only when explicitly requested or by an explicit periodic schedule, never as a routine delivery step.
- Use `defensive-security-audit` for pre-release website security checks and requested defensive audits. Include its AI and LLM guide for model-backed applications.
- Use `archify` for architecture, system, workflow, sequence, data-flow, and lifecycle visuals. Use `hexagonal-architecture` only when substantial business rules or difficult infrastructure coupling make ports and adapters useful.
- [archify explainer: on-demand] Make Archify explainer pages only when requested.
- Use `frontend-design` before new UI or a material visual redesign, `vercel-react-best-practices` while implementing React/Next.js, and `animate` only for purposeful motion with reduced-motion behaviour. Use `web-design-guidelines` for UI/UX/accessibility review.
- Use `test-driven-development` for features and behaviour-changing fixes, `playwright-best-practices` when browser testing uses or needs Playwright, `requesting-code-review` for review criteria and a final main-chat self-review phase, and `verification-before-completion` before completion claims. `fullstack-delivery` automatically adds Playwright only for eligible browser-capable UI apps without an established runner. Review guidance does not authorize another agent.
- Use `vercel-cli` for Vercel operations, `python-quality` when a Python repository lacks coherent quality gates, and `personal-skill-library` only for this shared skill library.

## Default modes

- Read `caveman` and its `ultracave` companion for ultra chat replies by default. Read `megacave` only when Classical Chinese mode is explicitly requested. Read `ponytail` and use `ultra` for coding: reuse existing capabilities, minimise code and dependencies, and avoid speculative features.
- Never simplify away requested behaviour, correctness, tests, safety, accessibility, or applicable independent validation. An explicit mode change persists for the task.

## Development defaults

- Define observable acceptance criteria before feature work or behaviour-changing fixes: success, relevant failure and permission cases, persistence, user-visible states, and the proving check. Add a regression test before fixing an existing defect when practical.
- Preserve the existing test stack and version-matched guidance. Do not install a new framework merely because a skill is available.
- New or materially redesigned UI gets a compact direction covering typography, palette, layout, and signature interaction. Preserve established systems for smaller changes. Final visual validation must inspect the running result; early screenshots are conditional on new UI or material redesign.
- When durable shared persistence is required and no provider is specified, default to hosted Supabase. Reuse an intended existing provider or linked project. Planning-only work creates no cloud resources.
- For hosted Supabase, follow `fullstack-delivery/references/supabase-hosted.md`: prefer an unambiguous authenticated organisation, default new UK projects to `eu-west-2`, commit migrations, dry-run then apply with `db push`, generate application types, and configure the linked Vercel project with its URL and publishable key. Never expose elevated keys, passwords, or tokens; start no local Supabase stack, reset linked database, or delete project without explicit request.

## Python quality

- Preserve established tooling. For a new Python service, default to `uv` with committed `uv.lock`, Ruff, pytest, and a pinned type checker when typed boundaries or non-trivial backend logic justify it.
- Provide one `verify` command, or nearest repository convention, covering configured lint, format check, types, tests, and required integration checks. CI uses the lockfile without silently updating it. Keep commit hooks fast; coverage supplements acceptance tests rather than replacing them.

## Delivery and validation

- Follow `fullstack-delivery` for contracts, resource safety, integration, and deployment, applying the main-chat execution policy above. The main agent owns all code, checks, review, shared resources, and final evidence; only Luna research readers may be leaves.
- Apply `independent-validation` for risk classification, evidence scope, and reruns with its main-chat exception. Authentication, authorization, persistence, security, migration, external-integration, reworked, or failed changes retain their stronger checks. This mode replaces default independent-agent gates; if a user or application repository separately mandates truly independent sign-off, report that evidence as missing without bypassing the no-agent policy.
- Required integrated frontend/backend work includes at least one real-backend journey with isolated data. Required cases cannot be skipped, quarantined, filtered out, weakened, or snapshot-refreshed into a pass. Migration and security safeguards remain mandatory.
- Evidence applies only to its recorded snapshot and assumptions. Resolve Critical and Important findings before completion. Report unavailable environments or separately mandated independent sign-off as missing; main-chat self-review is not independent evidence.

## Git and issues

- New branches use `brownsey_<short-kebab-case-name>` unless the user requests another name; preserve the current branch otherwise.
- Use cohesive Conventional Commits: `<type>(<optional-scope>): <imperative description>`, with a body or `BREAKING CHANGE:` footer when needed. Before committing, inspect staged changes, exclude unrelated files and secrets, and run relevant checks.
- Before creating an issue, search open and closed issues for duplicates. Use a conventional title, state problem and impact, observable acceptance criteria, constraints, and proof. Bug reports include reproduction, expected/actual behaviour, and environment. Reuse repository labels/forms and closing syntax.

## Safety

- Do not infer permission for destructive data changes, production mutations, merging, or deployment beyond the user's request. Resolve exact targets first, keep secrets out of Git/chat/logs, prefer recoverable actions, and preserve unrelated user changes.

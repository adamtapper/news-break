<!--
Sync Impact Report

Version change: template (placeholders) -> 1.0.0

Modified principles:
- Template placeholders -> Code Quality
- Template placeholders -> Testing Standards
- Template placeholders -> User Experience Consistency
- Template placeholders -> Performance Requirements

Added sections:
- Non-Functional Requirements
- Development Workflow

Removed sections:
- Template PRINCIPLE_5 placeholder (removed to match requested principle count)

Templates requiring updates:
- .specify/templates/plan-template.md ✅ updated
- .specify/templates/spec-template.md ✅ updated
- .specify/templates/tasks-template.md ✅ updated
- .specify/templates/checklist-template.md ⚠ pending review
- .specify/templates/agent-file-template.md ⚠ pending review

Follow-up TODOs:
- TODO(RATIFICATION_DATE): original adoption date unknown — please supply the original ratification date if available.
-->

# News Break Constitution

## Core Principles

### Code Quality
All code produced for News Break MUST adhere to the project's coding standards and automated quality gates. Concretely:
- All code changes MUST pass the project's linters and static analysis tools configured in CI before merging.
- Pull requests MUST include a short justification for non-trivial complexity and link to a design note when applicable.
- Dependencies MUST be reviewed for security and license risks prior to upgrade; automated dependency scans MUST run in CI.
- Formatting and style rules are normative: automated formatters (e.g., `prettier`, `gofmt`, `black`) MUST be run in pre-commit or CI.

Rationale: Consistent code quality reduces review overhead, prevents regressions, and enables predictable maintenance.

### Testing Standards
Testing is mandatory and gateable. Concretely:
- Test-first approach is REQUIRED for all new user-facing features and public APIs (write tests that fail before implementation).
- Tests MUST be categorized (unit, integration, contract, end-to-end, performance) and included with the feature spec.
- CI MUST run the relevant test suites and block merges on failing tests for protected branches.
- Minimum evidence for feature acceptance: unit tests for new logic, at least one integration or contract test for cross-component behaviour, and documented acceptance tests.

Rationale: Requiring tests and CI gates preserves correctness and supports safe refactoring.

### User Experience Consistency
The product MUST provide a coherent, accessible, and predictable user experience across platforms. Concretely:
- Visual and interaction patterns MUST reuse shared components or design tokens from the project's component library.
- Accessibility requirements (WCAG 2.1 AA where applicable) MUST be considered; accessibility checks should be part of PR validation.
- Error messages and validation flows MUST be human-friendly, actionable, and consistent across the app.
- New UI flows or components MUST include UX acceptance criteria in the spec and, when applicable, a short usability validation plan.

Rationale: Consistent UX reduces user confusion, support load, and improves perceived performance and trust.

### Performance Requirements
Performance targets are mandatory, measurable, and scoped by spec. Concretely:
- Every feature spec MUST include measurable performance goals (latency p95, throughput, memory, or rendering time) and test plans.
- Performance tests or benchmarks MUST be included as part of the release process for features that affect critical paths.
- CI or pre-release pipelines SHOULD run lightweight performance checks; full-load tests should be part of release validation for high-impact changes.
- Performance regressions are treated as defects and MUST be triaged within the release cycle.

Rationale: Defining and validating performance goals prevents regressions and ensures good user experience under load.

## Non-Functional Requirements
This section captures cross-cutting constraints that apply to all work under the constitution:
- Technology stack: Web application with frontend and backend separation; specific language/runtime choices are captured in feature plans.
- Observability: Structured logging, metrics (service and business), and distributed tracing MUST be present for backend services handling production traffic.
- Security & Privacy: Follow OWASP guidance for web apps; perform dependency and secret scanning; comply with applicable privacy laws and data retention policies.
- Release & Rollback: Releases to production MUST include a rollback plan and monitoring dashboards for quick detection and recovery.

## Development Workflow
Standards for how work is proposed, reviewed, and merged:
- Branching: Use short-lived feature branches; base them on the main integration branch and rebase/merge frequently to minimize drift.
- Pull Requests: PRs MUST include a description, linked issue/spec, test results, and a constitution compliance checklist (linter, tests, performance notes when applicable).
- Code Review: At least one approving review from a team member with context is REQUIRED for non-trivial changes; security-sensitive changes require an additional security review.
- CI & Gates: Protected branches MUST require passing CI, successful linting/static-analysis, and passing tests appropriate to the change scope.
- Releases: Follow semantic versioning for published artifacts. Breaking changes to public APIs MUST be documented and accompanied by a migration plan.

## Governance
Amendments, compliance, and versioning policy:
- Amendments: Changes to this constitution MUST be proposed in a dedicated spec, include a migration plan for affected repos/templates, and obtain approval from at least two maintainers.
- Emergency amendments (security/critical fixes) MAY be fast-tracked but MUST be documented and reviewed retroactively.
- Versioning policy: The constitution uses semantic versioning. Bump rules:
	- MAJOR: Backward-incompatible governance or principle removal.
	- MINOR: Addition of a new principle or material expansion of guidance.
	- PATCH: Wording clarifications, typos, or non-semantic refinements.
- Compliance review: Each release or major feature MUST reference the constitution compliance checks in its plan; audits SHOULD be performed annually to ensure continuing alignment.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE) | **Last Amended**: 2025-11-14

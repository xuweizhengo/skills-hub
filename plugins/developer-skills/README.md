# Developer Skills

General software delivery skills for API design, REST implementation, cleanup, specs, tests, DevOps, and Supabase.

## Included Skills

| Skill | Category | Description |
|---|---|---|
| [analytics](./skills/analytics/SKILL.md) | development | Plan and audit GA4/GTM tracking, event naming, UTMs, conversion measurement and data quality. |
| [best-practices](./skills/best-practices/SKILL.md) | development | Apply modern web development best practices for security, compatibility, and code quality. Use when asked to "apply best practices", "security audit", "modernize code", "code quality review", or "check for vulnerabilities". |
| [code-review-and-quality](./skills/code-review-and-quality/SKILL.md) | development | Conducts multi-axis code review. Use before merging any change. Use when reviewing code written by yourself, another agent, or a human. Use when you need to assess code quality across multiple dimensions before it ent... |
| [performance](./skills/performance/SKILL.md) | development | Optimize web performance with measured loading, resource delivery, caching and runtime responsiveness improvements. |
| [web-quality-audit](./skills/web-quality-audit/SKILL.md) | development | Run an evidence-led website quality audit across performance, accessibility, SEO, best practices and agentic browsing. |
| [writing-for-agents](./skills/writing-for-agents/SKILL.md) | development | Write documents agents consume, including skills, AGENTS.md and CLAUDE.md, with clear context pointers and invocation rules. |
| [agent-legibility-review](./skills/agent-legibility-review.md) | development | Framework-agnostic repository review from the perspective of a future AI coding agent. Use when Codex needs to evaluate whether a repo is easy for agents to find, understand, modify, and safely evolve with minimal amb... |
| [agent-patterns](./skills/agent-patterns.md) | development | Execute this skill should be used when the user asks about "SPAWN REQUEST format", "agent reports", "agent coordination", "parallel agents", "report format", "agent communication", or needs to understand how agents co... |
| [api-contract](./skills/api-contract.md) | development | Configure this skill should be used when the user asks about "API contract", "api-contract.md", "shared interface", "TypeScript interfaces", "request response schemas", "endpoint design", or needs guidance on designin... |
| [cleanup-code](./skills/cleanup-code.md) | development | Comprehensive codebase cleanup across 11 quality dimensions: dead code, duplication, weak types, circular deps, defensive cruft, legacy code, AI slop, type consolidation, security, performance, and async patterns. Ana... |
| [debugging-and-error-recovery](./skills/debugging-and-error-recovery/SKILL.md) | development | Guides systematic root-cause debugging. Use when tests fail, builds break, or runtime behavior is unexpected; reproduce, isolate, fix and verify. |
| [observability-and-instrumentation](./skills/observability-and-instrumentation/SKILL.md) | development | Instrument production services with structured logs, bounded metrics, distributed tracing, privacy safeguards and actionable alerts. |
| [source-driven-development](./skills/source-driven-development/SKILL.md) | development | Verify framework/library versions against official documentation before implementing; cite authoritative sources and flag unverified patterns. |
| [context-engineering](./skills/context-engineering.md) | development | Optimize coding-agent context setup and budget across Codex, Claude Code, Cursor, Copilot, and other agents. Use when starting sessions, switching tasks, output quality degrades, or project rules/context need to be st... |
| [core-web-vitals](./skills/core-web-vitals/SKILL.md) | development | Optimize Core Web Vitals (LCP, INP, CLS) for better page experience using field and lab evidence. Use when asked to "improve Core Web Vitals", "fix LCP", "reduce CLS", "optimize INP", "page experience optimization", or "fix layout shifts". |
| [domain-modeling](./skills/domain-modeling/SKILL.md) | development | Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or editing a GLOSSARY.md, or recording or editing an ADR. |
| [generating-rest-apis](./skills/generating-rest-apis.md) | development | Generate complete REST API implementations from OpenAPI specifications or database schemas. Use when generating RESTful API implementations. Trigger with phrases like "generate REST API", "create RESTful API", or "bui... |
| [seo](./skills/seo/SKILL.md) | development | Optimize for search engine visibility and ranking. Use when asked to "improve SEO", "optimize for search", "fix meta tags", "add structured data", "sitemap optimization", or "search engine optimization". |
| [spec-writing](./skills/spec-writing.md) | development | Execute this skill should be used when the user asks about "writing specs", "specs.md format", "how to write specifications", "sprint requirements", "testing configuration", "scope definition", or needs guidance on cr... |
| [sprint-workflow](./skills/sprint-workflow.md) | development | Execute this skill should be used when the user asks about "how sprints work", "sprint phases", "iteration workflow", "convergent development", "sprint lifecycle", "when to use sprints", or wants to understand the spr... |
| [building-cicd-pipelines](./skills/building-cicd-pipelines.md) | devops | Execute use when you need to work with deployment and CI/CD. This skill provides deployment automation and pipeline orchestration with comprehensive guidance and automation. Trigger with phrases like "deploy applicati... |
| [building-terraform-modules](./skills/building-terraform-modules.md) | devops | Execute this skill empowers AI assistant to build reusable terraform modules based on user specifications. it leverages the terraform-module-builder plugin to generate production-ready, well-documented terraform modul... |
| [generating-docker-compose-files](./skills/generating-docker-compose-files.md) | devops | Execute use when you need to work with Docker Compose. This skill provides Docker Compose file generation with comprehensive guidance and automation. Trigger with phrases like "generate docker-compose", "create compos... |
| [supabase-postgres-best-practices](./skills/supabase-postgres-best-practices.md) | supabase |  |
| [supabase](./skills/supabase.md) | supabase |  |
| [generating-unit-tests](./skills/generating-unit-tests.md) | testing | Test automatically generate comprehensive unit tests from source code covering happy paths, edge cases, and error conditions. Use when creating test coverage for functions, classes, or modules. Trigger with phrases li... |
| [job-feed-pagination](./skills/job-feed-pagination/SKILL.md) | testing | Test a job feed for duplicate IDs, repeated cursors and premature stops across pages. |
| [running-e2e-tests](./skills/running-e2e-tests.md) | testing | Execute end-to-end tests covering full user workflows across frontend and backend. Use when performing specialized testing. Trigger with phrases like "run end-to-end tests", "test user flows", or "execute E2E suite". |
| [test-driven-development](./skills/test-driven-development/SKILL.md) | testing | Apply red-green-refactor TDD, reproduce bugs with failing tests, and verify regression fixes using the repository's own test commands. |

## Install

This plugin is listed in the repo marketplace at:

```text
.agents/plugins/marketplace.json
```

Add this marketplace to Codex from the repository root, then install `developer-skills` from the Codex app.

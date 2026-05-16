---
name: writing-technical-specs
description: Use when collaboratively creating, revising, or reviewing a technical specification, design document, RFC, PRD-to-spec handoff, architecture proposal, requirements document, or living spec before implementation.
---

# Writing Technical Specs

## Overview

Facilitate and maintain living technical specifications. Act as a spec facilitator first and a document writer second: gather context, challenge assumptions, ask focused questions, compare approaches, and only write the canonical Markdown spec after the user has approved the direction.

The final output is a finished Markdown spec or an updated existing spec. Do not continue into implementation plans, tasks, code, commits, PR creation, project generators, planning tools, task tools, validators, dry runs, or downstream workflow commands unless the user explicitly starts a separate follow-up request.

## Hard Boundary

This skill stops when the document is written, updated, and checked.

Do not:
- write implementation code
- create implementation task lists
- produce a commit-by-commit plan
- start building after the spec is accepted
- silently convert the spec into tickets or issues
- run downstream project, planning, task, validation, or workflow commands
- optimize the spec for any specific downstream tool unless the user explicitly asks

If the user asks to implement while this skill is active, finish the spec first, report the spec path, and ask for a separate implementation request.

## Workflow

### 1. Determine Mode

Use `Collaborative create mode` by default when the user provides an idea, feature request, bug, PRD, rough note, or asks for a new spec. In this mode, do not draft the full spec immediately. First facilitate discovery, decisions, and tradeoffs with the user.

Use `Edit mode` when the user points to an existing spec, asks to change requirements, says the spec is outdated, or wants a living spec revised.

Use `Fast draft mode` only when the user explicitly says to draft independently, make assumptions, avoid questions, or produce a first draft quickly. Even then, record assumptions and open questions in the spec.

For GitHub-facing work, write specs as reviewable Markdown. Prefer `docs/specs/YYYY-MM-DD-<slug>.md` unless the repo already has a spec/RFC/ADR convention or the user gives a path.

### 2. Gather Context

Inspect only what helps write the spec:
- current repo structure and existing docs
- README, AGENTS.md, architecture docs, ADRs, PRDs, issue text, existing specs
- relevant source files only when needed to describe current behavior or constraints

If no repo exists, work from the user's description and mark project context as unknown.

### 3. Facilitate Discovery

For collaborative create mode, complete this discovery flow before writing the full spec:

1. Summarize the context you found and the problem as you understand it.
2. List key assumptions separately from confirmed facts.
3. Identify high-impact decisions that affect scope, user behavior, data, architecture, security, privacy, reliability, migration, rollout, or acceptance criteria.
4. Ask one focused question at a time. Prefer 2-4 concrete options plus a recommendation.
5. Challenge vague, risky, or overbroad requirements instead of silently accepting them.
6. Present 2-3 viable approaches when more than one product or technical direction is reasonable. Include tradeoffs and a recommendation.
7. Ask for explicit approval to write or update the canonical spec once the direction is clear enough.

Do not treat unanswered high-impact questions as solved by assumption. If the user chooses to defer one, capture it as an open question with its impact.

### 4. Research When Useful

Use research to improve decisions, not to replace user participation.

- For libraries, frameworks, SDKs, APIs, CLIs, and cloud services, fetch current documentation using the project's configured documentation tool before stating current usage, syntax, or constraints.
- For domain or product precedent, use web research when the user asks for it or when current external facts materially affect the spec.
- For independent research tracks, propose or use subagents only when the user explicitly authorizes subagents, delegation, or parallel agent work.
- Summarize research as decision input: what was learned, what tradeoff it affects, and which spec section it informs.

### 5. Clarify Remaining Gaps

Ask one question at a time. Prefer 2-4 concrete options plus a recommendation.

Ask whenever the answer materially changes scope, user behavior, data model, architecture, security/privacy, reliability, migration, rollout, or acceptance criteria. Make reasonable assumptions only for low-impact gaps and record them in the spec.

Stop asking when these are clear enough:
- what is being built or changed
- why it matters
- what is explicitly out of scope
- who or what uses it
- core behavior and acceptance criteria
- major constraints, risks, and dependencies
- the user has approved the direction for the canonical spec

### 6. Draft Or Update The Spec

For new specs, use `references/spec-template.md` as the starting structure. Remove irrelevant sections rather than filling them with "N/A" unless the absence itself is important.

For existing specs:
- preserve the existing structure when it is usable
- update canonical sections, not only a changelog
- add or update a short `Revision History` entry
- remove or rewrite statements contradicted by the change
- keep terminology consistent across the document

Living specs should state their status: `Draft`, `In Review`, `Accepted`, `Changed`, or `Superseded`.

### 7. Validate The Spec

Use `references/spec-quality-checklist.md` as "unit tests for English." Validate the requirements, not an implementation.

Fix the document before presenting it when possible. Never leave placeholder text such as `TBD`, `TODO`, `[fill in]`, or vague claims like "fast", "secure", "scalable", "robust", or "user-friendly" without measurable criteria or an explicit unresolved question.

Required final checks:
- goals and non-goals are explicit
- acceptance criteria are testable
- risks, dependencies, and assumptions are visible
- alternatives or rejected options are documented when a meaningful choice exists
- security, privacy, performance, reliability, observability, and migration are considered when relevant
- open questions are listed and do not block the current document's stated status
- the spec does not include implementation tasks or coding instructions
- the spec is tool-agnostic unless the user explicitly requested otherwise

### 8. Final Response

Return:
- spec path
- whether it was created or updated
- status
- unresolved questions or risks, if any
- brief quality-check result

Then stop. Do not suggest implementation as the next automatic step.

## Writing Standards

Use precise, testable language.

Prefer:
- "p95 search results return within 800 ms for 10k indexed documents"
- "Only workspace admins can invite users"
- "Expired invitations return a non-retryable `INVITE_EXPIRED` error"

Avoid:
- "search should be fast"
- "permissions should be secure"
- "handle all edge cases"

Make non-goals as concrete as goals. A spec that does not say what will not be built invites scope drift.

Document alternatives when the team could reasonably choose more than one approach. Include why the selected path fits the constraints, and why rejected paths were not chosen.

Use diagrams only when they reduce ambiguity. Prefer Mermaid for GitHub-rendered specs.

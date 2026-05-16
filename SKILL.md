---
name: writing-technical-specs
description: Use when creating, revising, or reviewing a technical specification, design document, RFC, PRD-to-spec handoff, architecture proposal, requirements document, or living spec before implementation.
---

# Writing Technical Specs

## Overview

Create and maintain living technical specifications. The final output is a finished Markdown spec or an updated existing spec; do not continue into implementation plans, tasks, code, commits, or PR creation unless the user explicitly starts a separate follow-up request.

## Hard Boundary

This skill stops when the document is written, updated, and checked.

Do not:
- write implementation code
- create implementation task lists
- produce a commit-by-commit plan
- start building after the spec is accepted
- silently convert the spec into tickets or issues

If the user asks to implement while this skill is active, finish the spec first, report the spec path, and ask for a separate implementation request.

## Workflow

### 1. Determine Mode

Use `Create mode` when the user provides an idea, feature request, bug, PRD, rough note, or asks for a new spec.

Use `Edit mode` when the user points to an existing spec, asks to change requirements, says the spec is outdated, or wants a living spec revised.

For GitHub-facing work, write specs as reviewable Markdown. Prefer `docs/specs/YYYY-MM-DD-<slug>.md` unless the repo already has a spec/RFC/ADR convention or the user gives a path.

### 2. Gather Context

Inspect only what helps write the spec:
- current repo structure and existing docs
- README, AGENTS.md, architecture docs, ADRs, PRDs, issue text, existing specs
- relevant source files only when needed to describe current behavior or constraints

If no repo exists, work from the user's description and mark project context as unknown.

### 3. Clarify High-Impact Gaps

Ask one question at a time. Prefer 2-4 concrete options plus a recommendation.

Ask only when the answer materially changes scope, user behavior, data model, architecture, security/privacy, reliability, migration, rollout, or acceptance criteria. Make reasonable assumptions for low-impact gaps and record them in the spec.

Stop asking when these are clear enough:
- what is being built or changed
- why it matters
- what is explicitly out of scope
- who or what uses it
- core behavior and acceptance criteria
- major constraints, risks, and dependencies

### 4. Draft Or Update The Spec

For new specs, use `references/spec-template.md` as the starting structure. Remove irrelevant sections rather than filling them with "N/A" unless the absence itself is important.

For existing specs:
- preserve the existing structure when it is usable
- update canonical sections, not only a changelog
- add or update a short `Revision History` entry
- remove or rewrite statements contradicted by the change
- keep terminology consistent across the document

Living specs should state their status: `Draft`, `In Review`, `Accepted`, `Changed`, or `Superseded`.

### 5. Validate The Spec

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

### 6. Final Response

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

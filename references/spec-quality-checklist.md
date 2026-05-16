# Spec Quality Checklist

Use this checklist as unit tests for requirements writing. It validates whether the spec is complete, clear, consistent, and reviewable. It does not test code or implementation behavior.

## Completeness

- Are goals and non-goals both explicit?
- Are all functional requirements written as observable behavior?
- Does every requirement have acceptance criteria or a measurable success condition?
- Are primary users, stakeholders, and affected systems named?
- Are dependencies, constraints, assumptions, and open questions visible?
- Are relevant edge cases, empty states, failure modes, and conflict scenarios specified?
- Are security, privacy, performance, reliability, observability, accessibility, and migration considered when relevant?

## Clarity

- Is vague language replaced with measurable criteria?
- Are overloaded terms defined once and used consistently?
- Can an engineer or reviewer tell what is in scope without asking the author?
- Are user-visible behaviors separated from implementation details?
- Are priorities clear enough to guide tradeoffs?

## Consistency

- Do the summary, goals, requirements, interfaces, and success metrics describe the same change?
- Do revised sections remove contradicted old behavior?
- Are data names, status names, roles, permissions, and error codes consistent across sections?
- Do alternatives and decisions align with the stated constraints?

## Reviewability

- Is the document structured for GitHub Markdown review?
- Are tables and diagrams readable without proprietary tooling?
- Are source files, issues, PRDs, ADRs, or previous specs linked where they matter?
- Is the status accurate: Draft, In Review, Accepted, Changed, or Superseded?
- Does the revision history describe meaningful changes?

## Living-Spec Edit Checks

- Did the edit update the canonical requirements, not just append notes?
- Does the updated spec preserve useful prior context?
- Are obsolete statements removed or rewritten?
- Are new risks or open questions added where the change creates uncertainty?
- Has the version, date, status, or revision history been updated?

## Boundary Check

- Does the spec avoid implementation task lists, commit plans, ticket breakdowns, and coding instructions?
- If implementation details are present, are they necessary to define a contract, constraint, interface, or decision?
- Does the final response stop after reporting the written or updated spec?

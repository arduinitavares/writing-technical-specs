# Technical Specification: <Feature Or Change Name>

**Status:** Draft  
**Version:** 0.1  
**Created:** YYYY-MM-DD  
**Last Updated:** YYYY-MM-DD  
**Owner:** <name or team>  
**Reviewers:** <names, teams, or "unknown" if genuinely unavailable>  

## 1. Summary

One short paragraph explaining what is being specified and why it matters.

## 2. Problem Statement

Describe the current problem, missing capability, or changed requirement. Separate observed facts from assumptions.

## 3. Goals And Non-Goals

### Goals

- <specific, measurable outcome>

### Non-Goals

- <explicitly excluded scope and why it is excluded>

## 4. Users And Stakeholders

- **Primary users:** <who uses or is affected by this>
- **Internal stakeholders:** <teams, maintainers, support, operations>
- **External systems:** <integrations, clients, APIs, vendors>

## 5. Current State

Summarize existing behavior, architecture, docs, constraints, or repository evidence. Link to source files, issues, PRDs, ADRs, or previous specs when available.

## 6. Proposed Specification

### 6.1 Functional Requirements

| ID | Requirement | Acceptance Criteria | Priority |
| --- | --- | --- | --- |
| FR-001 | <testable requirement> | <observable success condition> | Must |

### 6.2 User Scenarios

```gherkin
Scenario: <name>
  Given <starting condition>
  When <user or system action>
  Then <observable result>
```

### 6.3 Data And State

Document entities, fields, ownership, lifecycle states, retention, migration needs, and invariants. Include a Mermaid `erDiagram` or `stateDiagram-v2` only if it clarifies the spec.

### 6.4 Interfaces And Integrations

Document APIs, events, webhooks, CLIs, files, user interface contracts, or third-party integrations. Include request/response shapes, validation rules, auth requirements, and error contracts when relevant.

### 6.5 Error Handling And Edge Cases

| Case | Required Behavior | User/System Impact |
| --- | --- | --- |
| <failure, empty state, conflict, invalid input> | <precise behavior> | <impact> |

## 7. Quality Attributes

### Security And Privacy

Authentication, authorization, sensitive data, audit logging, retention, compliance, abuse cases, and privacy constraints.

### Performance And Scale

Latency, throughput, data size, concurrency, resource limits, and degradation behavior.

### Reliability And Operations

Availability expectations, recovery behavior, idempotency, retries, timeouts, observability, metrics, alerts, and support workflows.

### Accessibility And Localization

Accessibility, keyboard behavior, screen reader expectations, language, locale, timezone, currency, and formatting requirements when relevant.

## 8. Alternatives Considered

| Option | Pros | Cons | Decision |
| --- | --- | --- | --- |
| <option> | <benefits> | <costs/risks> | Chosen/rejected because <reason> |

## 9. Dependencies And Constraints

- **Dependencies:** <systems, teams, credentials, data, vendors>
- **Constraints:** <technical, legal, timing, cost, compatibility>
- **Assumptions:** <assumption and how it can be validated>

## 10. Rollout, Migration, And Compatibility

Document compatibility rules, migration approach, rollout guardrails, rollback triggers, and how existing users/data/systems are protected. If no rollout or migration is needed, state why.

## 11. Success Metrics

| Metric | Target | Measurement Source |
| --- | --- | --- |
| <metric> | <target> | <source> |

## 12. Open Questions

| Question | Impact | Owner | Status |
| --- | --- | --- | --- |
| <question> | <what changes depending on answer> | <owner> | Open |

## 13. Revision History

| Date | Version | Change | Author |
| --- | --- | --- | --- |
| YYYY-MM-DD | 0.1 | Initial draft | <name> |

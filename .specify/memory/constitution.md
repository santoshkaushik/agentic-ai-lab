<!--
Sync Impact Report
- Version change: Initial draft -> 1.0.0
- Modified principles:
  - III. Python for AI Experimentation and Specialized Tooling: Python changed from required to optional
  - VII. Secure Agents and Least-Privilege Tools: execution limits expanded
  - XIV. Measurable AI Evaluation: observability requirements expanded
- Added sections: none
- Removed sections: none
- Follow-up TODOs: none
-->

# Agentic AI Lab Constitution

## Core Principles

### I. Specification-First Development
Every change MUST begin with a reviewed specification containing testable acceptance criteria.
Implementation MUST trace to those criteria, and completion MUST demonstrate them through
automated evidence. Rationale: specifications reduce ambiguity and make production behavior
verifiable.

### II. Java 21 and Spring Boot as the Primary Stack
Production application services MUST use Java 21 and Spring Boot unless a documented exception
is approved. Rationale: a consistent primary stack improves maintainability and operational
expertise.

### III. Python for AI Experimentation and Specialized Tooling
Python MAY be used for AI experimentation, model evaluation, and specialized tooling where it
provides capabilities that are appropriate to the task; Python is not mandatory for AI work.
Rationale: Python enables rapid AI iteration without displacing the primary application stack.

### IV. Maven by Default
Maven MUST be the default build system. Gradle MAY be used only with documented justification
for requirements Maven cannot meet efficiently. Rationale: a default build system reduces
onboarding and automation cost.

### V. Modular Architecture and Separation of Concerns
Applications MUST have modular boundaries with clear responsibilities and dependencies.
Cross-cutting concerns MUST be isolated through established interfaces rather than embedded in
unrelated modules. Rationale: modularity enables independent evolution and testing.

### VI. Automated Testing at Every Quality Gate
Unit, integration, and acceptance tests MUST be automated for behavior in scope. Test suites
MUST be runnable from reproducible project commands and MUST pass before completion.
Rationale: automated evidence is required for reliability and regression control.

### VII. Secure Agents and Least-Privilege Tools
AI agents MUST receive the minimum tools, permissions, credentials, and data required for their
task. Tool access MUST be allowlisted and constrained, with sensitive operations denied unless
explicitly authorized. Execution limits, bounded retries, timeouts, concurrency limits, and
resource consumption controls MUST be configurable and enforced. Rationale: least privilege
and bounded execution limit the blast radius of mistakes or compromise.

### VIII. Human Approval for Sensitive or Irreversible Actions
Sensitive or irreversible actions MUST require explicit human approval before execution.
Systems MUST identify approval boundaries and record the approving user and decision.
Rationale: consequential actions cannot be delegated safely to probabilistic agents.

### IX. Prompt Injection and Data Leakage Protection
Agent inputs, retrieved content, tool outputs, and generated instructions MUST be treated as
untrusted. Systems MUST apply content boundaries, prompt-injection defenses, output handling,
and data minimization so confidential or regulated data is not disclosed. Rationale:
untrusted content and model output can bypass ordinary application trust assumptions.

### X. GitHub Source Control and Jira Traceability
All changes MUST be version-controlled in GitHub and traceable to Jira work items when Jira is
used for delivery tracking. Rationale: source history and issue traceability connect
implementation decisions to accountable delivery work.

### XI. GitHub Actions for CI/CD
Continuous integration and deployment automation MUST use GitHub Actions unless an exception
is documented and approved. Rationale: repository-native automation provides consistent review,
build, test, and delivery controls.

### XII. Reproducible Local Development and Deployment
Local development and deployment MUST be reproducible from version-controlled instructions,
dependency definitions, configuration, and environment definitions. Rationale: reproducibility
reduces drift and accelerates diagnosis.

### XIII. Architecture and Decision Documentation
Architecture documentation and significant engineering decisions MUST be maintained with
project changes. Non-obvious decisions MUST record context, alternatives, and consequences.
Rationale: durable records preserve rationale and avoid repeated analysis.

### XIV. Measurable AI Evaluation and Observability
AI features MUST define measurable targets and evidence for accuracy, reliability, latency,
and operational cost appropriate to the use case. Evaluation results MUST be repeatable and
reported before acceptance. Production agents MUST emit structured logs and execution traces
that identify agent runs, tool invocations and outcomes, latency, token usage, operational costs,
and failure diagnostics. Rationale: production-oriented AI behavior requires observable,
measured operation rather than anecdotal quality claims.

### XV. Small, Independently Deployable Learning Projects
Learning projects SHOULD remain small and independently deployable. Shared foundations MUST
not impose avoidable coupling across projects. Rationale: bounded projects make experiments
practical and independently reusable.

## Technology and Delivery Constraints

- Java 21 and Spring Boot are the primary application stack; Python MAY be used optionally for
  AI experimentation and specialized tooling.
- Maven is the default build system; Gradle exceptions require documented justification.
- GitHub is the source-control system and GitHub Actions is the CI/CD platform, subject to
  documented exceptions.
- Jira work items MUST provide delivery traceability where Jira is used.
- Local development and deployment assets MUST be version-controlled and reproducible.

## Development Workflow and Quality Gates

Spec-Driven Development MUST progress through these quality gates:

1. Specification review and approval.
2. Clarification of unresolved requirements and risks.
3. Technical planning and constitution compliance review.
4. Task review and dependency validation.
5. Implementation.
6. Automated unit, integration, and acceptance testing.
7. Acceptance verification against testable specification criteria.
8. Pull request review and merge authorization.

Exceptions MUST include scope, rationale, risk, owner, and an expiration or review condition.
All changes MUST be version-controlled and reviewed through the project delivery workflow.
Sensitive or irreversible actions MUST have explicit human approval. Architecture documentation
and engineering decisions MUST remain synchronized with material changes.

## Governance

This constitution supersedes conflicting project practices. Amendments require a documented
proposal, review, approval, and synchronized update to dependent guidance. Technical plans
and specifications MUST comply with the constitution; deviations require an approved exception.

Version identifiers MUST follow semantic versioning: MAJOR for backward-incompatible governance
or principle removals/redefinitions, MINOR for new or materially expanded principles or sections,
and PATCH for clarifications or non-semantic refinements. Compliance reviews MUST verify
principles, acceptance criteria, tests, traceability, security controls, observability,
and exception records for material changes. Exception requests MUST document justification
and remain reviewable.

**Version**: 1.0.0 | **Ratified**: 2026-12-19 | **Last Amended**: 2026-12-19

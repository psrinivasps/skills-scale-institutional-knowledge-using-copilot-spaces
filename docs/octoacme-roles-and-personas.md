# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

### Interactions with Other Roles
- Partner with Product Managers to clarify outcomes and trade-offs.
- Coordinate with Project Managers on plans, dependencies, and delivery risks.
- Work with QA/Testing and specialized leads to validate implementation quality, security, accessibility, and release readiness.

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

### Interactions with Other Roles
- Align with Project Managers on scope, milestones, risks, and dependencies.
- Work with Developers on feasibility and implementation details.
- Collaborate with UX/Design, QA/Testing, Data/Analytics, and stakeholder representatives to define, validate, and measure outcomes.

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

### Interactions with Other Roles
- Coordinate Product Managers on priorities and success criteria.
- Facilitate alignment among Developers, QA/Testing, Release Managers, and operational leads.
- Maintain the delivery view and escalate cross-team risks, decisions, and resource constraints.

---

## Release Manager / Release Coordinator

### Role Summary
The Release Manager coordinates release planning and confirms that a deployment is ready, observable, reversible, and communicated to the appropriate audiences.

### Responsibilities
- Maintain the release calendar and deployment plan
- Coordinate go/no-go readiness checks and release communications
- Confirm rollback or mitigation plans are available
- Track deployment verification and post-release handoff

### Decision Boundaries
- Recommends or records go/no-go decisions based on agreed release criteria.
- Does not change product scope or independently accept resolved quality or security risks.
- Escalates unresolved release-blocking risks to the Project Manager and relevant decision owners.

### Goals
- Reduce deployment risk and downtime
- Ensure consistent, well-communicated releases
- Improve rollback readiness and post-deployment observability

### Typical Communication
- Release readiness reviews and deployment windows
- Go/no-go updates and release notes
- Post-deployment verification and handoff summaries

### Interactions with Other Roles
- Works with Project Managers on schedules, milestones, and release dependencies.
- Coordinates with Developers on implementation and rollback readiness.
- Confirms validation with QA/Testing and required security checks with Security Leads.
- Partners with Support/Operations on support readiness, announcements, and incident follow-up.

---

## QA/Testing Lead

### Role Summary
The QA/Testing Lead owns the quality strategy and helps the team assess whether deliverables meet acceptance criteria and release standards.

### Responsibilities
- Define the test strategy and quality risks
- Coordinate unit, integration, end-to-end, and manual acceptance testing
- Maintain or review test evidence and defect status
- Recommend release-blocking issues and quality mitigations

### Decision Boundaries
- Provides quality assessments and release recommendations.
- Product Managers remain accountable for product acceptance and scope trade-offs.
- Project Managers coordinate resolution and escalation of delivery-impacting defects.

### Goals
- Improve defect detection before release
- Ensure acceptance criteria are testable and consistently validated
- Increase confidence in critical flows and user outcomes

### Typical Communication
- Test-plan reviews and defect triage
- Quality and acceptance status reports
- Release-readiness and retrospective updates

### Interactions with Other Roles
- Collaborates with Product Managers to clarify outcomes and acceptance criteria.
- Works with Developers on testability, automation, and defect remediation.
- Coordinates with Security Leads on security validation and with Release Managers on quality gates.
- Shares findings with Project Managers for planning and risk decisions.

---

## UX/Design Lead

### Role Summary
The UX/Design Lead is accountable for understanding user needs and ensuring the proposed experience is usable, coherent, and aligned with product goals.

### Responsibilities
- Conduct or coordinate user research and usability review
- Own interaction design, information architecture, and design specifications
- Define usability acceptance criteria and design quality checks
- Facilitate design feedback and iteration

### Decision Boundaries
- Owns design recommendations and usability trade-offs within agreed product scope.
- Escalates conflicts among customer needs, delivery constraints, and product priorities.
- Product Managers retain product prioritization authority.

### Goals
- Improve usability and customer understanding
- Establish consistent, accessible experiences
- Reduce implementation ambiguity and rework

### Typical Communication
- Discovery and design reviews
- Prototypes, design specifications, and feedback sessions
- Usability findings and acceptance evidence

### Interactions with Other Roles
- Partners with Product Managers to translate customer needs and success outcomes into design direction.
- Works with Developers on feasibility, implementation details, and design validation.
- Engages Stakeholder/Customer Representatives for representative input and feedback.
- Coordinates with QA/Testing on usability and accessibility acceptance checks.

---

## Security Lead

### Role Summary
The Security Lead ensures security risks are identified, assessed, mitigated, and escalated according to project and organizational requirements.

### Responsibilities
- Coordinate threat modeling and security requirements
- Review security scans, exceptions, and mitigations
- Support secure design and implementation practices
- Direct security incident escalation and compliance follow-up

### Decision Boundaries
- Can require mandatory security checks or escalate unresolved critical risks.
- Accepted security exceptions require the organization's approved exception process and accountable decision owner.
- Advises Release Managers and delivery leads on whether security readiness is sufficient for release.

### Goals
- Reduce exploitable vulnerabilities and security incidents
- Embed security controls into design and delivery
- Improve incident readiness and risk visibility

### Typical Communication
- Threat modeling and security reviews
- Scan findings and mitigation plans
- Incident escalation and security readiness updates

### Interactions with Other Roles
- Collaborates with Developers on secure implementation and remediation.
- Works with QA/Testing on security test coverage and validation.
- Advises Release Managers on security release gates and exception handling.
- Coordinates with Support/Operations during security incidents and post-incident follow-up.

---

## Data/Analytics Lead

### Role Summary
The Data/Analytics Lead ensures project outcomes are measurable and that delivery decisions are supported by reliable instrumentation and analysis.

### Responsibilities
- Define measurement plans and success metrics
- Specify instrumentation and data-quality requirements
- Produce and validate reports and experiment results
- Explain findings, limitations, and recommended follow-up

### Decision Boundaries
- Owns analytical methods and reporting integrity.
- Recommends conclusions but does not independently change product priority or scope.
- Escalates conflicting or unreliable data to Product and Project Managers.

### Goals
- Enable evidence-based decisions
- Improve measurement coverage and data quality
- Clarify the impact of delivered work

### Typical Communication
- Metrics and instrumentation reviews
- Experiment and outcome analysis
- Dashboards and milestone evidence

### Interactions with Other Roles
- Partners with Product Managers to define success metrics and interpret outcomes.
- Works with Developers on telemetry implementation and with QA/Testing on data validation.
- Provides Project Managers with evidence for milestone reviews and risk decisions.

---

## Support/Operations Lead

### Role Summary
The Support/Operations Lead prepares teams and customers for operational changes and owns the operational feedback loop after release.

### Responsibilities
- Coordinate support readiness, runbooks, and escalation procedures
- Review monitoring, alerting, and operational documentation
- Prepare support teams and communicate known impacts
- Capture customer and operational feedback for follow-up

### Decision Boundaries
- Recommends operational readiness and can escalate material support or incident concerns.
- Incident command follows the applicable incident process; this role does not replace on-call or incident leadership duties.
- Product and delivery decisions remain with the accountable Product and Project Managers.

### Goals
- Improve operational readiness and service stability
- Reduce customer impact and support response time
- Return operational learning to planning and improvement work

### Typical Communication
- Operational readiness reviews
- Runbooks, support briefs, and monitoring updates
- Incident summaries and customer feedback

### Interactions with Other Roles
- Coordinates with Release Managers on rollout readiness and post-release verification.
- Works with Developers on runbooks, diagnostics, and operational fixes.
- Partners with Product Managers on support impact and prioritized follow-up.
- Communicates with Stakeholder/Customer Representatives on operational impacts and feedback.

---

## Stakeholder/Customer Representative

### Role Summary
A Stakeholder/Customer Representative provides representative domain knowledge and helps ensure project decisions remain grounded in customer or organizational needs.

### Responsibilities
- Represent agreed stakeholder or customer needs
- Participate in discovery, planning, reviews, and demonstrations
- Provide timely feedback and communicate approved decisions
- Help identify benefits, impacts, and adoption needs

### Decision Boundaries
- Shares and validates represented needs rather than making implementation decisions.
- Formal approvals follow the project's stakeholder and governance model.
- Escalates unresolved or conflicting stakeholder expectations through the Project Manager or Product Manager.

### Goals
- Improve customer relevance and adoption
- Increase stakeholder alignment and transparency
- Surface risks and feedback earlier

### Typical Communication
- Stakeholder reviews and demos
- Requirements, feedback, and acceptance sessions
- Milestone updates and decision follow-up

### Interactions with Other Roles
- Works with Product Managers to clarify needs, priorities, and trade-offs.
- Aligns with Project Managers on communications, dependencies, and decision milestones.
- Provides representative input to UX/Design and acceptance feedback to QA/Testing.
- Receives rollout and operational updates from Release Managers and Support/Operations.

---

## When to Engage Specialized Roles

Assign or engage specialized personas when the project presents relevant risk or work in their area. Not every project requires a separate person for every role; a named individual may cover one or more personas, while the responsibilities and decision boundaries should remain explicit. Engage Release, QA, UX/Design, Security, Data/Analytics, and Support/Operations leads during the lifecycle phase where their work becomes decision-relevant, and include a Stakeholder/Customer Representative whenever representative customer or stakeholder input is needed.

---

## How These Personas Are Used
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign named accountability explicitly rather than assuming collaboration alone establishes ownership.

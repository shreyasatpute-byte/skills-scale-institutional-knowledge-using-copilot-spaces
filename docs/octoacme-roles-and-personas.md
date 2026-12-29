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

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and deployment activities. They help teams deliver changes predictably while managing rollback, communication, and operational risk.

### Responsibilities
- Confirm that release criteria and required approvals are met
- Coordinate deployment windows, owners, and rollback plans
- Maintain release notes and stakeholder announcements
- Recommend release readiness and coordinate the go/no-go decision with the accountable approvers
- Track unresolved release risks and escalate them until resolved or explicitly accepted

### Goals
- Deliver reliable releases with minimal disruption
- Make release readiness and ownership visible
- Reduce recovery time for failed deployments

### Typical Communication
- Release planning and go/no-go meetings
- Deployment checklists and release notes
- Post-deployment verification and incident updates

### Interactions with Existing Roles
- Work with Developers to confirm implementation readiness and rollback steps.
- Partner with QA/Testing to verify acceptance and smoke-test results.
- Coordinate with Project Managers on schedules, dependencies, and release risks.
- Align with Product Managers on release scope and customer impact.
- Work with Support/Operations Leads on launch readiness and production monitoring.
- Own release-readiness coordination; Project Managers communicate delivery risk and timeline impacts, while required approvers remain accountable for their go/no-go decisions.

---

## Support / Operations Leads

### Role Summary
Support / Operations Leads represent operational readiness and production health. They connect customer-impact information and incident response with delivery and product decisions.

### Responsibilities
- Prepare support, monitoring, and escalation plans
- Triage production issues and coordinate incident response
- Track recurring issues and communicate customer impact
- Recommend operational fixes and improvements

### Goals
- Improve service reliability and supportability
- Reduce mean time to triage and recovery
- Keep operational feedback visible to delivery teams

### Typical Communication
- Operational readiness reviews
- Incident channels, status updates, and post-incident reviews
- Support trends and production-health reports

### Interactions with Existing Roles
- Work with Developers to investigate issues and validate fixes.
- Share customer-impact trends and priorities with Product Managers.
- Surface operational risks and dependencies to Project Managers.
- Coordinate release monitoring and rollback support with Release Managers.
- Partner with the Security Lead during security incidents.

---

## Security Leads

### Role Summary
Security Leads provide security guidance and oversight across planning, implementation, release, and incident response. They help teams make risk-informed decisions and address vulnerabilities.

### Responsibilities
- Define applicable security requirements and risk criteria
- Review designs, changes, and dependencies for security concerns
- Coordinate vulnerability remediation and security incident response
- Advise teams on compliance and control tradeoffs

### Goals
- Reduce security risk without blocking appropriate delivery
- Ensure required controls and reviews are complete
- Improve consistent, risk-based security decisions

### Typical Communication
- Threat and design reviews
- Security findings and remediation plans
- Incident and escalation updates

### Interactions with Existing Roles
- Advise Product Managers and Project Managers on security tradeoffs, risk, and prioritization.
- Guide Developers on secure implementation and remediation.
- Work with QA/Testing on security test coverage and acceptance criteria.
- Coordinate release exceptions and verification with Release Managers.
- Partner with Support / Operations Leads during security incidents.

---

## UX / Design Leads

### Role Summary
UX / Design Leads own the user experience, interaction design, and usability validation for project outcomes. They turn customer and business needs into coherent, testable experiences.

### Responsibilities
- Define experience goals, workflows, and interaction patterns
- Create and maintain prototypes, designs, and design specifications
- Facilitate usability research and incorporate feedback
- Validate implementation against approved design and accessibility expectations

### Goals
- Improve usability and accessibility
- Deliver consistent experiences across product surfaces
- Resolve design tradeoffs early

### Typical Communication
- Design reviews and usability sessions
- Prototypes, specifications, and design feedback
- Acceptance and refinement discussions

### Interactions with Existing Roles
- Translate customer needs from Product Managers into experience decisions and priority tradeoffs.
- Work with Developers on feasibility, implementation, and design-system consistency.
- Collaborate with QA/Testing on usability and accessibility acceptance criteria.
- Review scope and usability risks with Project Managers.
- Gather domain and customer feedback from stakeholder representatives.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads define how project outcomes are measured and ensure teams can collect reliable evidence. They support prioritization and learning through data.

### Responsibilities
- Translate Product Manager success-metric intent into measurement plans
- Define instrumentation and data-quality requirements
- Analyze experiments, adoption, and product behavior
- Communicate findings and limitations to project stakeholders

### Goals
- Make success measurable and observable
- Improve the quality and reliability of project evidence
- Connect delivery activity to customer and business outcomes

### Typical Communication
- Metric and instrumentation reviews
- Dashboards, analysis reports, and experiment readouts
- Data-quality and learning discussions

### Interactions with Existing Roles
- Partner with Product Managers, who own outcome and success-metric intent, to define measurement methods and evaluate outcomes.
- Work with Developers to establish reliable event and telemetry instrumentation.
- Help Project Managers report evidence-based progress and risks.
- Coordinate validation and data checks with QA/Testing.
- Present findings and tradeoffs to stakeholder representatives.

---

## Customer / Business Stakeholders

### Role Summary
Customer / Business Stakeholders represent affected users or business units. They provide domain context, validate requirements, and help resolve decisions that affect customer or organizational outcomes.

### Responsibilities
- Provide domain knowledge and customer context
- Review requirements, priorities, and acceptance needs
- Participate in decisions that require business or customer approval
- Communicate feedback and validate delivered outcomes

### Goals
- Keep the solution aligned with real customer and business needs
- Surface assumptions and approval needs early
- Improve adoption and measurable outcome value

### Typical Communication
- Requirements and prioritization reviews
- Demonstrations and acceptance sessions
- Stakeholder updates and decision records

### Interactions with Existing Roles
- Work with Product Managers to clarify needs, priorities, acceptance, and outcome measures.
- Support Project Managers by confirming decisions, priorities, and stakeholder constraints.
- Provide Developers and UX / Design Leads with domain and customer feedback.
- Help QA/Testing understand real-world scenarios and acceptance expectations.
- Receive release impact and support readiness updates from Release Managers and Support / Operations Leads.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


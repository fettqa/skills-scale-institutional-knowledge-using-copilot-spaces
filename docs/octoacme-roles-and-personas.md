# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Roles may be combined or adapted to fit a team's size and delivery model. When responsibilities overlap, the Project Manager and Product Manager should make decision ownership explicit during planning.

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
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure success.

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
- Weekly alignment with the Project Manager and engineering leads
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

## QA/Testing

### Role Summary
QA/Testing validates that delivered work meets acceptance criteria and quality expectations. A QA/Testing Lead may coordinate this work when the project needs a dedicated quality owner.

### Responsibilities
- Plan and perform appropriate unit, integration, end-to-end, and manual tests with the delivery team
- Validate features against acceptance criteria and report defects clearly
- Identify quality risks and recommend mitigations before release
- Confirm test evidence and unresolved issues are visible to release decision-makers

### Goals
- Find important issues early and support reliable releases
- Make quality status and residual risk transparent

### Typical Communication
- Test plans, defect reports, and acceptance reviews
- Collaboration during refinement, sprint reviews, and release readiness checks

### Interactions with Other Roles
- Work with Developers to design testable changes, investigate defects, and improve coverage
- Align with Product Managers on acceptance criteria and expected behavior
- Share quality risks with the Project Manager and Release Manager so schedule and go/no-go decisions account for evidence

---

## Stakeholders

### Role Summary
Stakeholders provide domain expertise, user or business perspectives, and approvals needed to guide project decisions. The specific stakeholders vary by project.

### Responsibilities
- Share relevant needs, constraints, and feedback
- Review milestones or decisions when their input or approval is required
- Raise material changes in business context or impact

### Goals
- Ensure project outcomes address agreed business and customer needs
- Make timely, informed decisions within their area of responsibility

### Typical Communication
- Kickoff and milestone reviews
- Monthly or milestone-based updates and decision requests
- Release announcements or incident communications when relevant

### Interactions with Other Roles
- Work with Product Managers to clarify needs, priorities, and success measures
- Provide the Project Manager with decision owners, dependencies, and timely approvals
- Give UX/Design and Support leads relevant user or operational feedback

---

## UX/Design Lead

### Role Summary
The UX/Design Lead guides user research and experience design so that proposed solutions are usable, accessible, and aligned with user needs.

### Responsibilities
- Plan and synthesize user research and usability feedback
- Create or review workflows, prototypes, and design specifications
- Identify usability and accessibility risks early
- Support validation of the delivered experience

### Goals
- Make the product understandable, usable, and inclusive
- Reduce late rework by validating experience decisions early

### Typical Communication
- Research findings, design reviews, prototypes, and usability sessions
- Collaboration during discovery, backlog refinement, and feature acceptance

### Interactions with Other Roles
- Partner with Product Managers to frame user problems and prioritize experience improvements
- Work with Developers and Technical Leads to assess feasibility and preserve design intent during implementation
- Coordinate with QA/Testing on usability and accessibility acceptance checks
- Gather domain feedback from Stakeholders and Support

---

## Technical Lead/Architect

### Role Summary
The Technical Lead/Architect provides technical direction for a project or system area and helps the team make maintainable, secure, and operable design choices.

### Responsibilities
- Guide architecture and technical design decisions
- Identify integration, scalability, maintainability, and operational risks
- Help break down technical work and inform estimates
- Support code quality and consistency without replacing team ownership of implementation

### Goals
- Enable a coherent, reliable technical solution
- Surface technical trade-offs and dependencies early

### Typical Communication
- Design proposals, technical reviews, and architecture decision records
- Planning and dependency discussions with delivery and product leads

### Interactions with Other Roles
- Collaborate with Developers on design, implementation, and technical risk mitigation
- Explain feasibility, dependencies, and trade-offs to Product Managers and Project Managers
- Coordinate with Security and Operations/SRE on secure design and production readiness
- Work with QA/Testing to ensure integration and reliability risks are covered

---

## Security Lead

### Role Summary
The Security Lead advises on security requirements and risks, and coordinates security review appropriate to the project's exposure and release needs.

### Responsibilities
- Identify applicable security requirements and threat areas
- Review security-sensitive designs and findings from scans or testing
- Recommend mitigations and clarify when unresolved findings require escalation
- Ensure security considerations are included in release readiness

### Goals
- Reduce security risk while enabling teams to deliver
- Make security requirements and residual risks visible before release

### Typical Communication
- Threat or risk reviews, security scan findings, and mitigation tracking
- Consultation during design, implementation, incident response, and release readiness

### Interactions with Other Roles
- Advise Developers and Technical Leads on secure implementation and design choices
- Coordinate with QA/Testing on security test coverage
- Communicate security gates and escalations to Project Managers and Release Managers
- Engage Operations/SRE and relevant stakeholders when operational response or customer impact is involved

---

## Operations/Site Reliability Engineer (SRE)

### Role Summary
Operations/SRE supports the reliability and operability of services, including observability, capacity, deployment readiness, and incident response.

### Responsibilities
- Define or advise on monitoring, alerting, capacity, and reliability needs
- Review operational readiness, runbooks, and rollback or mitigation plans
- Support deployment verification and incident triage as needed
- Share reliability risks and service-health signals with the delivery team

### Goals
- Keep services reliable and observable in production
- Make operational ownership and response expectations clear

### Typical Communication
- Readiness reviews, dashboards, runbooks, and incident channels
- Coordination during deployment planning and post-deployment verification

### Interactions with Other Roles
- Work with Developers and Technical Leads to build operable, observable services
- Coordinate with QA/Testing on reliability and failure-mode checks
- Partner with the Release Manager on deployment verification and rollback readiness
- Share capacity and service risks with the Project Manager and relevant stakeholders

---

## Support Lead

### Role Summary
The Support Lead represents customer-facing support needs and prepares support teams to respond to product changes and known issues.

### Responsibilities
- Identify support impacts, common customer questions, and readiness needs
- Review release notes, known issues, and customer-facing guidance
- Route customer feedback and incident trends to the appropriate product or delivery owners
- Coordinate support preparation for significant releases

### Goals
- Help customers and support teams navigate product changes
- Ensure customer-impacting issues reach the right owners promptly

### Typical Communication
- Support briefings, knowledge-base updates, release notes, and issue trends
- Coordination around launches, incidents, and customer communications

### Interactions with Other Roles
- Work with Product Managers to share customer needs and feedback
- Coordinate with Release Managers on release timing, known issues, and support readiness
- Partner with Developers and QA/Testing to clarify defects and verify fixes
- Align with Stakeholders on customer impact and external communications

---

## Release Manager

### Role Summary
The Release Manager coordinates release readiness and deployment logistics. The role facilitates readiness decisions; product, security, and operational decision owners retain their respective approval authority.

### Responsibilities
- Coordinate release scope, schedule, readiness reviews, and deployment communications
- Confirm required acceptance, CI, security, smoke-test, and rollback evidence is available
- Track release blockers and make go/no-go inputs and decision ownership explicit
- Coordinate post-deployment verification and stakeholder announcements

### Goals
- Deliver predictable releases with clear readiness evidence
- Reduce deployment risk and make release status transparent

### Typical Communication
- Release plans, readiness checklists, go/no-go reviews, and release notes
- Deployment coordination with delivery, operations, and support teams

### Interactions with Other Roles
- Coordinate timelines and risk tracking with the Project Manager, and confirm scope with the Product Manager
- Gather readiness evidence from Developers, QA/Testing, Security, and Operations/SRE
- Work with the Support Lead on customer-facing notes and support preparation
- Escalate unresolved blockers to the appropriate accountable lead rather than deciding outside the role's authority

---

## Scrum Master/Delivery Facilitator (where applicable)

### Role Summary
The Scrum Master/Delivery Facilitator supports the team's delivery process by facilitating agreed ceremonies and helping remove impediments. This role is optional and does not replace the Project Manager's project coordination responsibilities.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help identify and resolve team-level impediments or route them to the right owner
- Encourage clear work items, sustainable flow, and continuous improvement
- Make recurring delivery friction visible to the Project Manager and team

### Goals
- Help the team collaborate effectively and deliver in manageable increments
- Turn process feedback into practical improvements

### Typical Communication
- Team ceremonies, delivery-board discussions, and retrospective action tracking
- Regular coordination with the Project Manager and Product Manager on impediments and backlog readiness

### Interactions with Other Roles
- Partner with the Project Manager on delivery risks and cross-team blockers while leaving project status and stakeholder coordination with the PM
- Work with Developers and QA/Testing to improve team flow and surface impediments
- Coordinate with the Product Manager on backlog readiness without taking over product priority decisions

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Not every project needs a distinct person for every role; assign responsibilities explicitly and adapt the roles to project size and context.

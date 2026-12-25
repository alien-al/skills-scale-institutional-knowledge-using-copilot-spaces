# OctoAcme Project Management Docs

## Brief overview

OctoAcme manages projects through a lifecycle of initiation, planning, execution, release, and retrospective review. Initiation validates the business need through a project one-pager, stakeholder analysis, success metrics, initial risks, resource needs, and a go/no-go decision. Planning then turns approved work into a prioritized backlog with estimates, owners, acceptance criteria, dependencies, a Definition of Done, and a release timeline.

Delivery uses iterative, small-scale execution supported by a project board with Backlog, Ready, In Progress, In Review, QA, and Done stages. The Project Manager coordinates schedules, risks, resources, dependencies, and stakeholder communication, while the Product Manager defines outcomes, prioritizes work, and measures success. Developers implement and test features, and QA validates quality and acceptance criteria. Stakeholders provide approvals and context throughout the project.

Communication emphasizes consistent, transparent coordination: PM–PdM alignment, twice-weekly delivery standups or an agreed equivalent, weekly delivery syncs, demos, monthly stakeholder updates, and ad-hoc escalations. Risks and dependencies are maintained in a shared register and communicated through weekly status updates covering progress, next steps, blockers, and decisions needed. Escalation moves from team triage to PM and Product Lead coordination and, for business-critical issues, to sponsor-level resolution.

Quality assurance is integrated across planning and delivery rather than deferred to release. Teams use unit and integration tests, automated CI testing and linting, security scans, end-to-end smoke tests, and manual acceptance testing when appropriate. Pull requests remain small when possible, include linked issues and acceptance criteria, and require at least one approval. Releases require passing CI and scans, completed acceptance criteria, release notes, rollback planning, staging smoke tests, post-deployment verification, and stakeholder communication; retrospectives capture improvement actions with owners and due dates.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution and Tracking](octoacme-execution-and-tracking.md)
- [Risk Management and Communication](octoacme-risks-and-communication.md)
- [Release and Deployment](octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](octoacme-roles-and-personas.md)

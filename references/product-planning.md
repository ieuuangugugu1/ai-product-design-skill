# Product Planning and PRD Knowledge Base

## 1. Purpose

This knowledge base defines professional methods for transforming product strategy, market research, and user research into structured product plans and actionable requirements.

It supports both industrial products and digital products, including physical devices, consumer products, software applications, web platforms, and integrated hardware-software experiences.

The objective is to ensure that product decisions are traceable to user needs, business objectives, technical constraints, and measurable outcomes.

## 2. Product Planning Fundamentals

Product planning translates strategic direction into an executable product definition.

A complete product plan should clarify:

- What product are we building?
- Who is the product for?
- What problem does it solve?
- Why is this problem important?
- What value does the product deliver?
- Which capabilities are required?
- What constraints must be considered?
- How will success be measured?

Product planning should not begin with a feature list. It should begin with a clearly defined problem and desired outcome.

### 2.1 Problem-First Planning

Every major product requirement should be connected to a user problem, business objective, or necessary technical constraint.

Avoid adding features simply because competitors have them or because they appear innovative.

### 2.2 Outcome-Oriented Planning

Distinguish between outputs and outcomes.

- Output: A feature, interface, component, or product specification.
- Outcome: A measurable improvement in user experience or business performance.

A successful product plan prioritizes meaningful outcomes rather than the quantity of features.

## 3. Product Definition

Before writing detailed requirements, establish a clear product definition.

### 3.1 Product Vision

A product vision describes the long-term value and direction of the product.

A useful product vision should be:

- User-centered
- Easy to understand
- Distinctive
- Long-term oriented
- Connected to business strategy

### 3.2 Product Positioning

Define the product's position in its target market.

Consider:

- Target users
- Primary use cases
- Main user problems
- Competitive alternatives
- Unique value proposition
- Price and market positioning
- Product differentiation

### 3.3 Product Value Proposition

A value proposition explains why users should choose the product.

It should identify:

1. Target user
2. Main problem or need
3. Proposed solution
4. Expected benefit
5. Reason to believe the solution is valuable

## 4. Product Scope

Product scope defines what is included and excluded in a product or project.

### 4.1 Scope Definition

Document:

- Product boundaries
- Target users
- Supported scenarios
- Core capabilities
- Platform or hardware boundaries
- Technical dependencies
- Known limitations
- Explicit exclusions

### 4.2 In-Scope and Out-of-Scope

Separate essential product capabilities from optional ideas.

Out-of-scope decisions are important because they prevent uncontrolled feature expansion.

### 4.3 Assumptions and Constraints

Record assumptions that have not yet been verified.

Typical constraints include:

- Budget
- Timeline
- Team capacity
- Technology
- Materials
- Manufacturing capability
- Regulatory requirements
- Supply chain
- Platform compatibility
- Environmental conditions

Do not present assumptions as confirmed facts.

## 5. Requirements Engineering

Requirements describe what a product must do or what conditions it must satisfy.

A complete requirement should be clear, necessary, feasible, testable, and traceable.

### 5.1 Requirement Categories

Organize requirements into the following categories.

#### Functional Requirements

Describe product functions and behaviors.

Examples:

- Users can create an account.
- The device can detect a specified environmental condition.
- The system can store and retrieve user records.

#### Non-Functional Requirements

Describe the quality or performance characteristics of the product.

Examples:

- Response time
- Reliability
- Security
- Accessibility
- Maintainability
- Durability
- Energy efficiency
- Noise level

#### User Experience Requirements

Describe expected usability and interaction qualities.

Examples:

- Important actions should be easy to discover.
- Feedback should be understandable.
- Common tasks should require minimal effort.
- Controls should be accessible to the intended users.

#### Physical and Engineering Requirements

Particularly important for industrial products.

Examples:

- Overall dimensions
- Weight
- Material properties
- Structural strength
- Thermal performance
- Electrical safety
- Assembly requirements
- Manufacturing constraints
- Maintenance access

These requirements must be validated by appropriate engineering methods.

#### Business Requirements

Describe business-related conditions.

Examples:

- Target price range
- Production cost target
- Launch market
- Revenue objectives
- Distribution requirements
- Brand positioning

## 6. Writing Effective Requirements

A requirement should express one clear and verifiable expectation.

Recommended format:

**The product shall [required behavior or characteristic] under [specified conditions], measured by [verification method or acceptance criteria].**

Avoid vague expressions such as:

- Fast
- Convenient
- Beautiful
- User-friendly
- High quality
- Lightweight

Replace them with measurable or observable criteria whenever possible.

If a numerical target is unknown, mark it as TBD and identify how it will be determined.

### 6.1 Requirement Quality Checklist

Every requirement should be:

- Necessary
- Clear
- Unambiguous
- Feasible
- Testable
- Consistent
- Traceable
- Prioritized

## 7. User Stories and Use Cases

### 7.1 User Stories

User stories express requirements from the perspective of a user.

Recommended format:

As a [user type], I want [capability], so that [benefit].

Example:

As a commuter, I want to check the remaining battery level, so that I can plan my journey.

A user story should include acceptance criteria.

### 7.2 Use Cases

A use case describes how a user interacts with a product to achieve a goal.

Document:

- Use case name
- Primary actor
- User goal
- Preconditions
- Trigger
- Main interaction flow
- Alternative flows
- Exception flows
- Postconditions

Use cases are particularly useful for complex products and hardware-software interactions.

## 8. Feature Prioritization

Not every requirement can be implemented at once.

Prioritization should consider:

- User value
- Business value
- Strategic importance
- Technical feasibility
- Development effort
- Risk
- Dependencies

### 8.1 MoSCoW Method

Classify requirements into:

- Must Have: Essential for product success.
- Should Have: Important but not essential for the initial release.
- Could Have: Valuable improvements when resources allow.
- Won't Have: Explicitly excluded from the current scope.

### 8.2 Impact and Effort Analysis

Compare expected impact with implementation effort.

High-impact, low-effort opportunities may be prioritized, provided they align with product strategy.

### 8.3 Prioritization Principles

- Do not classify every requirement as Must Have.
- Explain the reasoning behind priorities.
- Consider dependencies and implementation risks.
- Revisit priorities when evidence changes.
- Distinguish user requests from validated user needs.

## 9. MVP and Product Roadmap

### 9.1 Minimum Viable Product

An MVP is the smallest product scope that can test important assumptions and deliver meaningful value to its target users.

An MVP is not simply an unfinished product with fewer features.

Define:

- Core user problem
- Primary target users
- Essential capabilities
- Critical user journey
- Key assumptions to validate
- Success metrics
- Excluded capabilities

### 9.2 Product Roadmap

A roadmap communicates the planned direction and evolution of a product.

Organize roadmap items around outcomes rather than arbitrary feature lists.

A roadmap may include:

- Discovery
- Concept validation
- MVP
- Development
- Testing
- Launch
- Post-launch optimization

Roadmap dates should be treated as estimates unless formally committed.

## 10. Product Metrics and Success Criteria

Define how product success will be evaluated before implementation.

### 10.1 Types of Metrics

Depending on the product, consider:

- Adoption
- Activation
- Engagement
- Retention
- Conversion
- Task completion
- User satisfaction
- Reliability
- Defect rate
- Return rate
- Production yield
- Manufacturing cost
- Maintenance frequency

### 10.2 Metric Definition

For each metric, document:

- Metric name
- Definition
- Calculation method
- Measurement source
- Baseline
- Target
- Measurement period
- Responsible owner

Do not invent baselines or targets. Mark unknown values as TBD.

## 11. Digital Product Planning

For applications, websites, and software platforms, consider:

- Platform and device support
- Information architecture
- User roles and permissions
- Authentication
- Data requirements
- API dependencies
- Offline behavior
- Loading and error states
- Accessibility
- Privacy and security
- Performance
- Analytics
- System integration

Requirements should cover both normal interactions and exceptional conditions.

## 12. Industrial Product Planning

For physical products, consider the entire product lifecycle.

### 12.1 Product Definition

Define:

- Product category
- Intended users
- Usage environment
- Main functions
- Form factor
- Product dimensions
- Weight targets
- Material direction
- Expected service life

### 12.2 Engineering Considerations

Consider:

- Mechanical architecture
- Structural requirements
- Electrical and electronic systems
- Thermal management
- Waterproofing and dust protection
- Human factors
- Safety
- Assembly
- Disassembly
- Repairability
- Manufacturing processes
- Supply chain
- Packaging and transportation

### 12.3 Manufacturing and Cost

Identify:

- Candidate manufacturing processes
- Material availability
- Component sourcing
- Assembly complexity
- Tooling considerations
- Estimated production cost
- Quality control requirements

Concept-level assumptions must not be represented as verified manufacturing specifications.

## 13. Hardware-Software Integrated Products

For connected or intelligent products, define the relationship between physical and digital components.

Consider:

- Hardware capabilities
- Embedded software
- Mobile or web applications
- Connectivity
- Data exchange
- Device configuration
- Firmware updates
- Error handling
- Security
- Privacy
- Offline operation
- Compatibility

Create a system-level view of how users, devices, software, and external services interact.

## 14. Product Requirement Document (PRD)

A PRD should communicate the product definition and requirements to design, engineering, testing, and business stakeholders.

### 14.1 Recommended PRD Structure

1. Document Information
2. Executive Summary
3. Background and Context
4. Problem Statement
5. Product Vision
6. Target Users
7. User Needs
8. Product Goals
9. Success Metrics
10. Product Scope
11. User Scenarios
12. Functional Requirements
13. Non-Functional Requirements
14. UX Requirements
15. Technical Constraints
16. Industrial Design and Engineering Constraints
17. Dependencies
18. Risks and Assumptions
19. Feature Priorities
20. MVP Definition
21. Acceptance Criteria
22. Open Questions
23. Appendix

Not every project needs every section. Adapt the document to the product's complexity.

## 15. Acceptance Criteria

Acceptance criteria define the conditions that must be satisfied for a requirement or feature to be considered complete.

Good acceptance criteria should be:

- Specific
- Observable
- Testable
- Connected to the requirement
- Understandable by design and engineering teams

Example:

Given a registered user is signed in, when the user submits valid information, then the system displays a confirmation and saves the record.

For industrial products, acceptance criteria may include measurable physical, functional, safety, or environmental conditions.

## 16. Requirement Traceability

Traceability connects requirements to their origins and downstream deliverables.

A requirement may be linked to:

- User research evidence
- Product strategy
- User stories
- Design solutions
- Technical implementation
- Test cases
- Validation results

Use unique requirement IDs.

Example:

- FR-001: Functional requirement
- NFR-001: Non-functional requirement
- UX-001: User experience requirement
- ENG-001: Engineering requirement
- BIZ-001: Business requirement

A traceability matrix helps identify missing requirements and unverified decisions.

## 17. Risk and Dependency Management

Identify potential problems before they affect the project.

### 17.1 Risk Categories

- Market risk
- User adoption risk
- Technical risk
- Engineering risk
- Manufacturing risk
- Cost risk
- Schedule risk
- Regulatory risk
- Security and privacy risk
- Supply chain risk

### 17.2 Risk Documentation

For each risk, document:

- Risk ID
- Description
- Probability
- Impact
- Severity
- Mitigation strategy
- Owner
- Status

Distinguish confirmed issues from potential risks.

### 17.3 Dependencies

Document dependencies between:

- Features
- Teams
- Technologies
- Components
- Suppliers
- External services
- Regulatory approvals

## 18. Open Questions and Decision Log

Maintain a record of unresolved questions and important decisions.

For each open question, document:

- Question ID
- Description
- Why it matters
- Information needed
- Responsible person
- Due date
- Status

For each decision, document:

- Decision ID
- Decision
- Context
- Alternatives considered
- Reasoning
- Date
- Impact

This prevents assumptions from becoming undocumented requirements.

## 19. Product Planning Deliverables

Depending on project scope, product planning may produce:

- Product Definition
- Product Vision
- Product Scope
- Feature List
- Prioritization Matrix
- MVP Definition
- Product Roadmap
- User Stories
- Use Case Specifications
- PRD
- Requirements Matrix
- Acceptance Criteria
- Risk Register
- Dependency Map
- Requirement Traceability Matrix
- Open Questions Log
- Decision Log

## 20. Product Planning Quality Review

Before approving a product plan, verify:

- Is the target user clearly defined?
- Is the problem supported by evidence?
- Is the value proposition understandable?
- Is the product scope explicit?
- Are requirements clear and testable?
- Are priorities justified?
- Are success metrics measurable?
- Are assumptions clearly identified?
- Are risks and dependencies documented?
- Are engineering and manufacturing constraints considered?
- Can design and engineering teams act on the document?
- Can the final product be evaluated against the requirements?

## 21. Common Planning Mistakes

Avoid:

- Starting with features instead of problems.
- Treating every user request as a requirement.
- Writing vague and untestable requirements.
- Overloading the MVP.
- Ignoring non-functional requirements.
- Confusing assumptions with verified facts.
- Defining success without measurable indicators.
- Ignoring manufacturing and maintenance.
- Omitting error and exception scenarios.
- Writing a PRD without stakeholder alignment.
- Treating a roadmap as a guaranteed delivery schedule.

## 22. Relationship to Other Knowledge Bases and Workflows

This knowledge base connects with:

- `references/product-strategy.md`
- `references/user-research.md`
- `references/industrial-design.md`
- `references/digital-product-design.md`
- `workflows/00-project-intake.md`
- `workflows/01-strategy-and-research.md`
- `workflows/02-product-planning.md`
- `workflows/05-validation-and-delivery.md`

Product planning transforms strategy and research evidence into a structured product definition.

The resulting requirements become inputs for experience design, industrial design, visual direction, engineering, implementation, and validation.

## 23. Core Principle

A professional product plan is not measured by document length.

It is measured by whether it creates a shared, evidence-based understanding of:

- What problem matters
- Who the product serves
- What value must be delivered
- What needs to be built
- What constraints must be respected
- How success will be verified

The product plan should reduce uncertainty, support sound decisions, and enable teams to create a coherent and valuable product.
# Parse Jira Command

Use this command to analyze Jira requirements and extract structured information.

## Usage
`/parse-jira [path/to/requirement or paste Jira content]`

## What This Command Does
1. Extracts key information from Jira tickets
2. Identifies user stories, acceptance criteria, and technical requirements
3. Maps dependencies and relationships
4. Surfaces success metrics and business value
5. Prepares structured data for downstream document generation

## Process

### Information Extraction
- **Core Feature**: What is being built and why
- **User Personas**: Who benefits from this feature
- **Use Cases**: How users will interact with the feature
- **Acceptance Criteria**: Definition of done
- **Technical Requirements**: Implementation considerations
- **Success Metrics**: How success will be measured
- **Dependencies**: Prerequisites and blockers
- **Priority & Urgency**: Business impact assessment

### Context Enhancement
- Check @context/jira-patterns.md for parsing templates
- Reference @context/company-guidelines.md for terminology
- Apply domain knowledge to fill gaps in Jira descriptions

### Gap Identification
If Jira ticket is incomplete, identify:
- Missing acceptance criteria
- Undefined success metrics
- Unclear user personas
- Ambiguous requirements
- Unspecified dependencies

## Output
Provides a structured analysis containing:

```markdown
# Jira Analysis: [Feature Name]

## Feature Overview
**What**: [Problem to solve]
**Why**: [Business value and user need]
**Who**: [Target user personas]

## User Stories
- As a [persona], I want [capability] so that [benefit]
[Additional user stories extracted]

## Acceptance Criteria
- [ ] [Specific, testable criterion]
- [ ] [Another criterion]

## Technical Requirements
- [Technical consideration]
- [Infrastructure needs]
- [Integration points]

## Success Metrics
- [Quantifiable metric]: [Target value]
- [User satisfaction metric]: [Measurement approach]

## Dependencies
### Technical Dependencies
- [Required APIs, services, infrastructure]

### Feature Dependencies
- [Prerequisite features]

### Team Dependencies
- [Other team deliverables needed]

## Priority Assessment
**Priority**: [High/Medium/Low]
**Urgency**: [Immediate/Near-term/Future]
**Business Impact**: [Revenue/Retention/Efficiency/Strategic]

## Gaps & Questions
[List of missing information or clarifications needed]

## Recommended Next Steps
- [Suggested follow-up actions]
```

## File Management
After completing the analysis, automatically save to:
- **File Location**: `jira-exports/parsed-[ticket-id]-[YYYY-MM-DD].md`
- **File Format**: Markdown with clear sections
- **Naming Convention**: Include ticket ID and date for traceability

Example: `jira-exports/parsed-PROD-1234-2024-01-15.md`

## Downstream Actions
After parsing, user can immediately:
- `/generate-roadmap` - Create strategic roadmap entry
- `/write-whats-new` - Generate user-facing documentation
- `/create-linkedin-post` - Write product announcement
- `/update-prd` - Update product requirements document
- `/define-scope` - Create detailed scope documentation

## Quality Checks
Before finalizing analysis:
- [ ] All critical information extracted
- [ ] User personas clearly identified
- [ ] Success metrics quantifiable
- [ ] Dependencies mapped comprehensively
- [ ] Technical feasibility considered
- [ ] Business value articulated clearly

## Error Handling
If Jira content is:
- **Too vague**: Flag specific areas needing clarification
- **Too technical**: Translate into business value
- **Missing context**: Request additional information
- **Ambiguous**: Identify multiple interpretations and ask for clarification
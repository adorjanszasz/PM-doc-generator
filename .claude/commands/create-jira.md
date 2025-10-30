# Create Jira Command

Use this command to generate well-structured Jira tickets from raw content.

## Usage
`/create-jira [paste raw notes, transcript, or requirements]`

## What This Command Does
1. Analyzes raw input to identify discrete features and requirements
2. Determines if each requirement is functional or non-functional
3. Creates properly formatted Jira tickets using the appropriate XML template
4. Populates all template fields including labels, stakeholders, acceptance criteria
5. Ensures clarity and actionability for development teams

## Process

### Input Analysis
- **Feature Identification**: Extract distinct features from raw content
- **Requirement Classification**: Determine if each is functional or non-functional
- **User Need Recognition**: Identify user problems and motivations
- **Scope Definition**: Determine boundaries for each ticket
- **Complexity Assessment**: Evaluate technical complexity
- **Priority Determination**: Assess business value and urgency
- **Stakeholder Identification**: Identify who needs to be involved

### Requirement Classification

**Functional Requirements** → Use @context/Jira_template_functional.xml
- User-facing features and capabilities
- User interactions and workflows
- Business logic and rules
- Data processing and transformations
- API endpoints and integrations

**Non-Functional Requirements** → Use @context/Jira_template_nonfunctional.xml
- Performance and scalability
- Security and compliance
- Reliability and availability
- Usability and accessibility
- Maintainability and technical debt
- Infrastructure and DevOps

### Template Population

For each identified requirement:
1. **Load appropriate template**: @context/Jira_template_functional.xml or @context/Jira_template_nonfunctional.xml
2. **Fill all template fields**: Following the structure and guidance in the template
3. **Apply context**: Use @context/pm-voice-samples.md for writing style
4. **Apply standards**: Use @context/company-guidelines.md for terminology
5. **Reference patterns**: Use @context/jira-patterns.md for company-specific conventions

## Output Format

Output will be properly formatted XML following either:
- @context/Jira_template_functional.xml for functional requirements
- @context/Jira_template_nonfunctional.xml for non-functional requirements

Each template includes:
- All required fields
- Pre-defined labels and guidance
- Stakeholder assignment fields
- Acceptance criteria structure
- Story points and priority
- Dependencies section
- All other company-standard fields

## File Management
After creating Jira tickets, automatically save to:
- **File Location**: `drafts/jira-tickets-[feature-slug]-[YYYY-MM-DD].xml`
- **File Format**: XML formatted according to Jira templates
- **Naming Convention**: Descriptive feature slug with date
- **Multiple tickets**: If creating multiple tickets, save as separate XML files or combined in one file with clear delimiters

Example:
- `drafts/jira-tickets-sso-authentication-2024-01-15.xml`
- `drafts/jira-ticket-functional-sso-login-2024-01-15.xml`
- `drafts/jira-ticket-nonfunctional-sso-performance-2024-01-15.xml`

## Context Integration

**ALWAYS reference these files:**
- @context/Jira_template_functional.xml - Template for functional requirements
- @context/Jira_template_nonfunctional.xml - Template for non-functional requirements
- @context/pm-voice-samples.md - PM's writing style
- @context/company-guidelines.md - Company terminology and standards
- @context/jira-patterns.md - Jira-specific conventions and patterns

## Quality Checklist

Before finalizing Jira tickets:
- [ ] Correct template selected (functional vs non-functional)
- [ ] All template fields populated appropriately
- [ ] Labels applied according to template guidance
- [ ] Stakeholders identified and assigned
- [ ] Acceptance criteria specific and testable
- [ ] Story points/effort estimation included
- [ ] Priority assessment complete
- [ ] Dependencies identified
- [ ] XML structure valid and complete
- [ ] Writing matches @context/pm-voice-samples.md style
- [ ] Terminology aligns with @context/company-guidelines.md

## Estimation Guidelines

Use T-shirt sizes for estimates:
- **XS**: Trivial change, <1 day, no unknowns
- **S**: Simple task, <8 days, well-understood
- **M**: Straightforward feature, 2-5 sprints (1 sprint = 10 days)
- **L**: Moderate complexity, 5-8 sprints
- **XL**: Complex problem, 9-12 sprints

## Priority Assessment

**High Priority**:
- Critical business impact
- Blocking other work
- Customer commitment
- Competitive necessity

**Medium Priority**:
- Important but not urgent
- Planned roadmap item
- Quality of life improvement

**Low Priority**:
- Nice to have
- Future enhancement
- Technical debt (non-critical)

## Best Practices

### Requirement Quality
- **Be specific**: "Export completes in <60 seconds" not "Export is fast"
- **Be testable**: Clear pass/fail conditions
- **Be user-centric**: Focus on user benefit, not just technical implementation
- **Be complete**: Include success and error scenarios

### Template Field Population
- **Follow template guidance**: Templates contain labels and instructions
- **Maintain consistency**: Use standard terminology from company guidelines
- **Be thorough**: Don't leave template fields empty without good reason
- **Preserve structure**: Keep XML structure intact

### Writing Style
- **Active voice**: "User clicks button" not "Button is clicked by user"
- **Present tense**: "System sends email" not "System will send email"
- **Consistent terminology**: Use company's standard terms
- **Clear structure**: Follow template's organizational structure

## Downstream Actions

After creating Jira tickets:
- Import directly into Jira system
- `/create-prd` - Generate comprehensive PRD from tickets
- `/generate-roadmap` - Create roadmap entries
- `/stakeholder-summary` - Create executive summary
- Refine individual tickets with follow-up prompts

## Error Handling

If raw content is:
- **Too vague**: Fill known fields, mark unclear fields with "TBD - needs clarification"
- **Too broad**: Break into multiple tickets (functional + non-functional)
- **Missing user perspective**: Make reasonable assumptions and document them
- **Highly technical**: Translate into user-facing benefits where applicable
- **Incomplete**: Create tickets for what's clear, document gaps in notes section
- **Ambiguous classification**: Create both functional and non-functional tickets if needed
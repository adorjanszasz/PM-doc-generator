# Create PRD Command

Use this command to generate comprehensive Product Requirements Documents (SRS - Software Requirements Specification) from raw content or requirements.

## Usage
`/create-prd [paste raw content, requirements, or Jira tickets]`

## What This Command Does
1. Synthesizes input from various sources into a cohesive SRS/PRD document
2. Structures content following @context/srs-template.md format
3. Ensures all critical sections are covered comprehensively
4. Maintains PM's authentic voice throughout
5. Creates actionable, detailed product specifications in markdown

## Process

### Input Analysis
- **Source Processing**: Analyze raw notes, Jira tickets, meeting transcripts, images, or research
- **Feature Extraction**: Identify core features and capabilities
- **User Journey Mapping**: Understand end-to-end user experience
- **Technical Scope**: Determine technical requirements and constraints
- **Success Criteria**: Define measurable outcomes
- **Stakeholder Needs**: Identify what different stakeholders need to know

### Context Integration
- **Template Structure**: Follow @context/srs-template.md structure exactly
- **Voice Consistency**: Reference @context/pm-voice-samples.md for writing style
- **Terminology Standards**: Apply @context/company-guidelines.md for terminology and branding
- **Jira Patterns**: Consider @context/jira-patterns.md for requirements alignment
- **Requirement Templates**: Use @context/Jira_template_functional.xml and @context/Jira_template_nonfunctional.xml for detailed requirements

### SRS Document Structure

Following @context/srs-template.md, the PRD will include:

1. **Document Status**
   - Version history table
   - Date, author, remarks for each version

2. **General Information**
   - Stakeholders and roles table
   - References and preceding documents
   - Miscellaneous/disclaimer/context information

3. **Business Context and Scope**
   - Business context overview
   - Viable scope (MVP/minimum requirements)
   - Extended scope (nice-to-haves)
   - Out-of-scope / future scope

4. **Glossary and Terms**
   - Terms, abbreviations, definitions table
   - Reference to central glossary if applicable

5. **Personas / Roles**
   - List of affected personas/roles
   - Link to detailed persona descriptions

6. **User Stories and Detailed Requirements**
   - Overview and navigation to Jira items
   - Links to portfolio epics, business processes, themes
   - High-level requirement summaries

7. **Non-Functional Requirements / Product Standards**
   - Performance KPIs
   - Operations considerations
   - Links to detailed NFR Jira items

## Output Format

Output will be a complete markdown document following @context/srs-template.md structure with all instructional comments removed and all sections populated with relevant content.

The document will:
- Use markdown formatting for headers, tables, lists
- Include table of contents with anchor links
- Populate all template sections appropriately
- Remove template instruction blocks after filling content
- Maintain professional, clear writing style
- Include proper version tracking and stakeholder information

## File Management
After creating the SRS/PRD, automatically save to:
- **File Location**: `drafts/srs-[feature-slug]-[YYYY-MM-DD].md`
- **File Format**: Markdown following SRS template structure
- **Naming Convention**: `srs-` prefix + descriptive feature slug + date
- **Version Control**: Update document status table with version info

Examples:
- `drafts/srs-sso-authentication-2024-01-15.md`
- `drafts/srs-export-system-2024-01-15.md`

## Quality Checklist

Before finalizing SRS/PRD:
- [ ] Document follows @context/srs-template.md structure exactly
- [ ] Document status table includes version, date, author, remarks
- [ ] All stakeholder roles identified and assigned
- [ ] References and preceding documents listed
- [ ] Business context clearly explained
- [ ] Viable scope (MVP) clearly defined
- [ ] Extended scope and out-of-scope explicitly stated
- [ ] Glossary includes all new or domain-specific terms
- [ ] Personas/roles relevant to this scope listed
- [ ] User stories overview provided with links to Jira
- [ ] Non-functional requirements addressed
- [ ] All template instruction blocks removed
- [ ] Table of contents updated with actual section links
- [ ] Voice matches @context/pm-voice-samples.md
- [ ] Terminology aligns with @context/company-guidelines.md
- [ ] Document is concise and focused on key requirements
- [ ] Easy to understand and review

## Best Practices

### Writing Quality
- **Concise over comprehensive**: Less is better - focus on key requirements
- **Clarity over completeness**: Write for ease of understanding
- **Data-driven**: Support claims with research, metrics, user feedback
- **Visual aids**: Include diagrams, process flows, screenshots where helpful
- **Scannable structure**: Use headers, bullets, tables for easy navigation

### Scope Management
- **Clear boundaries**: Explicitly state what's in and out of scope
- **Viable first**: Define minimum viable scope clearly
- **Extended scope**: Separate nice-to-haves from must-haves
- **Future scope**: Document what's explicitly deferred

### Stakeholder Communication
- **Assign responsibility**: Each role should have a named person
- **Document dependencies**: Link to all relevant preceding documents
- **Version tracking**: Maintain clear version history with change summaries
- **Review-ready**: Structure for easy review and sign-off

### Jira Integration
- **Overview only**: Detailed requirements live in Jira
- **Provide navigation**: Clear links to relevant Jira items
- **Maintain consistency**: Ensure SRS and Jira requirements align
- **Reference patterns**: Follow @context/jira-patterns.md conventions

## Template Guidelines

From @context/srs-template.md, remember:

**Purpose:**
1. Specify requirements for target group
2. Enable review of key requirements
3. Support alignment between stakeholders
4. Consider non-functional requirements

**Guidelines:**
- Document only what reviewers need and what's required for high-quality software
- Less is better - write short and concise
- Focus on key requirements, not completeness
- Template is guidance, not a rigid form
- Remove all instructions when sections are complete

## Downstream Actions

After creating SRS/PRD:
- Share with stakeholders for review and sign-off
- `/create-jira` - Break down into detailed Jira tickets
- `/generate-roadmap` - Create roadmap entry for communication
- `/write-whats-new` - Draft user-facing documentation
- `/stakeholder-summary` - Create executive presentation
- Track document version as stakeholders provide feedback

## Error Handling

If input is:
- **Sparse**: Create SRS with sections marked for follow-up research
- **Highly technical**: Balance with user/business perspective in business context
- **Vague on scope**: Define boundaries clearly and note assumptions
- **Missing user research**: Note gaps and suggest research approach
- **Unclear stakeholders**: Propose stakeholder roles for validation
- **No metrics**: Suggest reasonable success metrics for validation

# Extract Requirements Command

Use this command to analyze raw notes, meeting transcripts, images, or voice notes to identify product requirements.

## Usage
`/extract-requirements [paste raw content or reference files in /rawnotes]`

## What This Command Does
1. Analyzes unstructured content to identify features and requirements
2. Extracts user needs, pain points, and desired capabilities
3. Identifies personas and use cases
4. Surfaces business value and success criteria
5. Organizes findings into structured requirement briefs
6. Prepares content for downstream Jira or PRD creation

## Process

### Input Analysis
- **Content Types**: Process meeting notes, transcripts, images, screenshots, voice notes, emails
- **Pattern Recognition**: Identify recurring themes and user needs
- **Pain Point Extraction**: Surface explicit and implicit problems
- **Feature Identification**: Recognize desired capabilities and solutions
- **Persona Mapping**: Identify who is affected and how
- **Priority Signals**: Detect urgency, business impact, frequency of mention

### Multi-Modal Processing

**Text Content**:
- Meeting notes and minutes
- Email threads and conversations
- Voice transcription output
- Chat logs and discussions
- Customer feedback compilations

**Visual Content**:
- Screenshots of existing systems
- UI mockups and wireframes
- Whiteboard photos from brainstorming
- Process diagrams and flowcharts
- Competitive product screenshots

**Structured Content**:
- Survey results
- User research findings
- Customer interview notes
- Support ticket summaries

### Context Integration
- Reference @context/pm-voice-samples.md for consistency
- Apply @context/company-guidelines.md for terminology
- Consider @context/jira-patterns.md for requirement structure
- Use @context/Jira_template_functional.xml and @context/Jira_template_nonfunctional.xml as structure guides

## Output Format

```markdown
# Requirements Analysis: [Topic/Feature Area]

**Source**: [Meeting date, document name, or content source]
**Analyzed**: [YYYY-MM-DD]
**Analyst**: [PM name]

---

## Executive Summary

[2-3 sentence overview of key findings and recommended actions]

---

## Identified Requirements

### Requirement 1: [Requirement Name]

**Type**: [Functional / Non-Functional]

**User Need**: [What users are trying to achieve or problem they're solving]

**Description**: [Clear description of what's needed]

**User Personas**:
- [Persona 1]: [How they're affected]
- [Persona 2]: [Their specific need]

**Use Cases**:
1. [Scenario 1]: [User does X to achieve Y]
2. [Scenario 2]: [Another usage pattern]

**Business Value**:
- [Impact on revenue, retention, efficiency, or strategic goals]
- [Quantified where possible]

**Success Criteria**:
- [How we'll know this is successful]
- [Measurable outcomes]

**Priority Signals**: [High/Medium/Low based on frequency, urgency, business impact]

**Quotes/Evidence**:
> "[Verbatim quote from source material supporting this requirement]"
> "[Another relevant quote or data point]"

**Dependencies**:
- [Related requirements or prerequisites]

---

### Requirement 2: [Next Requirement]
[Same structure repeated]

---

## Personas Identified

### [Persona Name]
**Role**: [Job title or role]
**Pain Points**:
- [Pain point 1]
- [Pain point 2]

**Goals**:
- [What they want to achieve]

**Requirements They Care About**: [List of relevant requirements from above]

---

## Business Context

**Problems Solved**:
- [Key problem 1]
- [Key problem 2]

**Opportunities**:
- [Market opportunity or competitive advantage]

**Risks If Not Addressed**:
- [Churn risk, competitive risk, etc.]

---

## Prioritization Recommendation

### High Priority (Immediate Action)
- [Requirement name]: [Rationale]
- [Requirement name]: [Rationale]

### Medium Priority (Near-term)
- [Requirement name]: [Rationale]

### Low Priority (Future Consideration)
- [Requirement name]: [Rationale]

---

## Gaps and Open Questions

- [ ] [Question needing clarification]
- [ ] [Missing information needed]
- [ ] [Assumption to validate]

---

## Recommended Next Steps

1. **Immediate**: [Action to take now]
2. **Short-term**: [Follow-up research or validation needed]
3. **Documentation**: [Create Jira tickets / PRD / stakeholder summary]

---

## Appendix: Source Material Summary

[Brief overview of source material analyzed, key participants, context]
```

## Analysis Techniques

### For Meeting Notes
- Identify action items and commitments
- Extract pain points mentioned
- Note frequency of topics discussed
- Capture stakeholder priorities
- Flag unresolved questions

### For Transcripts
- Look for emotional language indicating pain points
- Identify workflows described
- Extract specific examples and scenarios
- Note quantified impacts (time, cost, frequency)
- Capture "I wish I could..." statements

### For Images/Screenshots
- Identify UI patterns and workflows
- Extract data fields and structures
- Note user interaction patterns
- Recognize integration points
- Document visual requirements

### For Customer Feedback
- Group similar requests/complaints
- Quantify frequency of mentions
- Identify root causes vs. symptoms
- Recognize workarounds users have created
- Priority based on customer value

## File Management
After completing analysis, automatically save to:
- **File Location**: `research/requirements-analysis-[topic-slug]-[YYYY-MM-DD].md`
- **File Format**: Markdown with structured findings
- **Naming Convention**: `requirements-analysis-` prefix + topic + date
- **Link source files**: Reference original source materials in /rawnotes

Examples:
- `research/requirements-analysis-export-improvements-2024-01-15.md`
- `research/requirements-analysis-customer-interviews-q1-2024-01-15.md`

## Quality Checklist

Before finalizing analysis:
- [ ] All major themes from source material captured
- [ ] Requirements clearly articulated and distinct
- [ ] Functional vs. non-functional classification correct
- [ ] User personas identified and described
- [ ] Business value articulated for each requirement
- [ ] Priority signals based on evidence
- [ ] Quotes/evidence support each requirement
- [ ] Open questions and gaps documented
- [ ] Recommended next steps actionable
- [ ] Source material properly referenced
- [ ] Ready for downstream Jira or PRD creation

## Best Practices

### Thoroughness
- **Review multiple times**: First pass for themes, second for details
- **Cross-reference**: Look for connections between requirements
- **Capture verbatim**: Include actual quotes to preserve intent
- **Note frequency**: Track how often something is mentioned
- **Context matters**: Preserve context around requirements

### Clarity
- **Distinct requirements**: Each requirement should be independent
- **Clear user benefit**: Always articulate "so that [benefit]"
- **Specific not vague**: "Export in <60 seconds" not "fast export"
- **Assumption transparency**: Document what you're inferring vs. what's explicit

### Prioritization
- **Evidence-based**: Priority should reflect actual signals from content
- **Business impact**: Consider strategic value and user impact
- **Feasibility**: Note if technical complexity affects priority
- **Urgency**: Identify time-sensitive requirements

### Actionability
- **Ready for next step**: Analysis should enable immediate action
- **Clear recommendations**: Don't just analyze, recommend
- **Assigned ownership**: Suggest who should take next actions
- **Timeline guidance**: Indicate which items need immediate attention

## Downstream Actions

After extracting requirements:
- `/create-jira` - Generate Jira tickets from identified requirements
- `/create-prd` - Build comprehensive SRS/PRD document
- `/stakeholder-summary` - Create executive briefing
- Schedule validation sessions for open questions
- Prioritization workshop with stakeholders
- Technical feasibility assessment with engineering

## Error Handling

If source content is:
- **Highly disorganized**: Create multiple passes, organize by theme first
- **Contains contradictions**: Document both views, flag for resolution
- **Missing key info**: Document gaps explicitly, recommend research
- **Very technical**: Translate to user value, flag for technical validation
- **Anecdotal only**: Note that validation research is recommended
- **Multiple sources**: Synthesize and note where sources align/differ

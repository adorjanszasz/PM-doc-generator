# Generate Roadmap Command

Use this command to create IFR feature entries from requirements, Jira tickets, or SRS documents.

## Usage
`/generate-roadmap [paste Jira content, SRS/PRD, or requirements]`

## What This Command Does
1. Transforms technical requirements into strategic roadmap entries
2. Emphasizes business value and user impact over implementation details
3. Positions features in strategic context
4. Creates content appropriate for executive and stakeholder audiences
5. Provides timeline and dependency visibility

## Process

### Input Analysis
- **Feature Extraction**: Identify core features from technical requirements or SRS
- **Value Translation**: Convert technical capabilities into business value
- **Impact Assessment**: Quantify user and business impact
- **Strategic Positioning**: Connect to company strategy and market context
- **Timeline Estimation**: Provide realistic delivery timeline
- **Dependency Mapping**: Identify critical path items
- **Scope Clarification**: Extract viable vs. extended scope

### Context Integration
- Reference @context/pm-voice-samples.md for strategic communication voice
- Apply @context/company-guidelines.md for positioning and messaging
- Use @context/srs-template.md section 3 (Business Context and Scope) for structure guidance
- Consider company's strategic priorities and OKRs

### Roadmap Entry Components

A compelling roadmap entry should include:

1. **Product Feature Name**: Clear, memorable name that conveys value
2. **Description**: High-level feature overview (not technical specs)

## Output Format

### Format: Product Roadmap Entry (Feature-Focused)

```markdown
## [Product Feature Name]

### Overview
- [2-3 sentence description of what this feature enables]
- [May use bullet points to list the key capabilities] 
```

## Further Instructions
- Focus on user benefits and solved problems
- Use clear, non-technical language
- Emphasize "what" not "how"
- Set realistic expectations with viable scope
- Show you understand their needs
- Be transparent about what's not included

## File Management
After generating roadmap entry, automatically save to:
- **File Location**: `drafts/ifr-roadmap-[feature-slug]-[YYYY-MM-DD].md`
- **File Format**: Markdown optimized for presentation tools
- **Naming Convention**: Feature slug with date
- **Audience indicator**: Optionally include audience in filename

Examples:
- `drafts/ifr-roadmap-sso-authentication-executive-2024-01-15.md`
- `drafts/ifr-roadmap-q2-2024-customer-facing-2024-01-15.md`
- `drafts/ifr-roadmap-export-system-mvp-2024-01-15.md`

## Quality Checklist

Before finalizing roadmap entry:
- [ ] Value proposition clear and compelling
- [ ] Business impact quantified where possible
- [ ] User benefit articulated clearly
- [ ] Language appropriate for target audience
- [ ] Scope boundaries crystal clear
- [ ] Voice matches @context/pm-voice-samples.md strategic style
- [ ] Terminology aligns with @context/company-guidelines.md
- [ ] No technical jargon
- [ ] Proofread for clarity and professionalism

## Best Practices

### Scope Communication
- **MVP first**: Always lead with viable scope - what's truly necessary
- **Clear separation**: Distinguish must-haves from nice-to-haves
- **Explicit exclusions**: State what's out-of-scope to prevent misalignment
- **Realistic expectations**: Don't overpromise extended scope

### Strategic Communication
- **Start with why**: Lead with value, not features
- **Show, don't just tell**: Use metrics, customer quotes, competitive data
- **Be honest about uncertainty**: Use confidence levels for timelines
- **Connect to strategy**: Explicitly link to company goals
- **Set boundaries**: Clear scope prevents misalignment

### Quantification
- **Be specific**: "40% faster" not "much faster"
- **Show before/after**: Current state vs. future state
- **Use ranges when uncertain**: "15-20% improvement"
- **Source your numbers**: Reference research, data, benchmarks
- **Make it tangible**: Translate metrics into real-world impact

### Timeline Communication
- **Quarter over exact dates**: Reduces pressure, allows flexibility
- **Show phases**: Discovery, Design, Development, Launch
- **Flag dependencies**: "Pending X completion" or "Assumes Y available"
- **Provide confidence**: High/medium/low confidence in estimate
- **Update regularly**: Roadmaps are living documents
- **Separate timelines**: Viable scope timeline vs. extended scope

## Downstream Actions

After generating roadmap entry:
- Share with stakeholders for alignment
- Present in roadmap review meetings
- Update public roadmap (if applicable)
- Create sprint planning materials focused on viable scope
- Track delivery against committed timeline
- `/write-whats-new` - Draft user-facing announcement for viable scope
- `/create-linkedin-post` - Create social media announcement

## Error Handling

If input is:
- **Too technical**: Translate into business value and user benefits
- **Missing metrics**: Propose reasonable impact estimates for validation
- **Vague on timeline**: Provide ranges and confidence levels
- **Unclear value**: Push back and clarify before creating entry
- **Too broad**: Break into multiple roadmap entries or clearly separate viable vs. extended
- **No scope boundaries**: Define MVP and explicitly state what's out of scope
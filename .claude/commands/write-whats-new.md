# Write What's New Command

Use this command to create user-friendly feature announcements and release notes.

## Usage
`/write-whats-new [paste Jira content, SRS/PRD, roadmap entry, or feature description]`

## What This Command Does
1. Transforms technical requirements into user-friendly announcements
2. Creates engaging, benefit-focused release notes
3. Explains features in clear, non-technical language
4. Provides actionable guidance for users
5. Maintains consistent voice and branding

## Process

### Input Analysis
- **Feature Understanding**: Extract what the feature does and why it matters
- **User Benefit**: Identify specific value to end users
- **Usage Patterns**: Understand how users will interact with the feature
- **Key Capabilities**: Identify the most important aspects to highlight
- **Getting Started**: Determine what users need to know to begin using

### Context Integration
- Reference @context/pm-voice-samples.md for user-facing communication style
- Apply @context/company-guidelines.md for terminology, branding, tone
- Consider user personas from @context (if available)
- Maintain clarity and simplicity - no technical jargon

### What's New Document Components

1. **Header**: Product name, release version, and date
2. **Feature Name**: Clear, descriptive feature name
3. **Overview**: 1 sentence explaining the enhancement
4. **What's New Section**: Individual sub-features with concrete examples
5. **Feature Toggle**: Configuration reference (if applicable)

## Output Format

**Use the concise format below. Focus only on what has been added, no fluff.**

```markdown
# What's New in [Product Name]

**Release**: [Release Version]
**Date**: [Month Year]

---

## [Feature Name]

[1 sentence overview of enhancement]

### What's New

**[Sub-Feature 1 Name]**
[1-2 sentences describing the feature with concrete examples where applicable]

**[Sub-Feature 2 Name]**
[1-2 sentences describing the feature with concrete examples where applicable]

---

*Feature toggle: `[feature-toggle-name]`* (if applicable)
```

### Example

```markdown
# What's New in SAP Logistics Management

**Release**: 2512 CL
**Date**: October 2025

---

## Semi-Automated Handling Unit Dimension Maintenance

We've enhanced the Packing Work Center to reduce manual data entry when working with handling units.

### What's New

**Automatic Dimension Pre-Fill**
Dimensions are now automatically populated from the packaging material master data when creating a handling unit. This eliminates repetitive manual entry for standard packaging materials like boxes, pallets, containers, and crates.

**Automatic Weight Reset**
The weight field is automatically reset whenever items are packed or unpacked from a handling unit, ensuring you're prompted to verify the current weight and preventing outdated data.

---

*Feature toggle: `ngl_wm_pwc_dimensions`*
```

## Writing Style Guidelines

### Tone and Voice
- **Direct and concise**: Focus on what has been added
- **User-centric**: Describe features from the user's perspective
- **Clear**: No jargon, include concrete examples for standard items
- **Professional**: No fluff, excitement, or unnecessary qualifiers

### Language Principles
- **Active voice**: "Dimensions are automatically populated" not "Dimensions can be populated"
- **Present tense**: "The system resets" not "The system will reset"
- **Specific examples**: Include concrete examples (e.g., "boxes, pallets, containers, and crates")
- **Factual**: State what happens, not why it's beneficial
- **Simple words**: "Reset" not "intelligently resets", "Pre-fill" not "seamlessly pre-fills"

### Structure Best Practices
- **Minimal sections**: Only header, feature name, overview, What's New, and feature toggle
- **No extra sections**: Remove Benefits, Why This Matters, Getting Started, Availability
- **Concrete examples**: Provide specific examples for abstract concepts
- **Feature toggle at end**: Single line reference at the bottom if applicable

## Audience Considerations

### For End Users
- Focus entirely on their experience and benefits
- Remove all technical implementation details
- Use their language and terminology
- Provide clear, simple instructions
- Anticipate and answer common questions

### For Administrators
- Include setup or configuration guidance
- Explain organizational impact
- Provide management/control information
- Link to admin documentation

### For Different User Segments
- Customize examples to their use cases
- Use industry-specific language they understand
- Highlight benefits specific to their workflow
- Provide role-specific guidance

## File Management
After creating What's New document, automatically save to:
- **File Location**: `wn-exports/whats-new-[feature-slug]-[YYYY-MM-DD].md`
- **File Format**: Markdown
- **Naming Convention**: `whats-new-` prefix + feature slug + date

Examples:
- `wn-exports/whats-new-hu-dimension-automation-2025-10-28.md`
- `wn-exports/whats-new-sso-authentication-2024-01-15.md`

## Quality Checklist

Before finalizing What's New content:
- [ ] Release version and date included in header
- [ ] Feature name is clear and descriptive
- [ ] Overview is exactly 1 sentence
- [ ] No technical jargon or unexplained acronyms
- [ ] Concrete examples provided for standard items (e.g., "boxes, pallets, containers")
- [ ] No fluff words like "seamlessly", "intelligently", "exciting"
- [ ] No extra sections (Benefits, Why This Matters, Getting Started, Availability)
- [ ] Features described from user perspective
- [ ] Feature toggle referenced at bottom (if applicable)
- [ ] Terminology aligns with @context/company-guidelines.md
- [ ] Saved to wn-exports/ folder

## Best Practices

### Concrete Examples
- Always provide specific examples for abstract concepts
- "Standard packaging materials" → "standard packaging materials like boxes, pallets, containers, and crates"
- "Product data" → "dimensions from the packaging material master data"
- Make it tangible and specific

### Clarity Over Cleverness
- Straightforward, factual descriptions
- Explain in simplest possible terms
- Define any necessary technical terms
- No marketing language or hyperbole

### Focus on What Changed
- State what is now automated or pre-filled
- Describe the new behavior clearly
- Don't explain why it's beneficial unless critical to understanding
- No separate benefits section
# PM Documentation Generator

## What This System Does for Product Managers

**This system turns Claude Code into your personal product documentation assistant** - a specialized writing system that learns your voice and automatically creates every document type a senior product manager needs.

Think of it as having a team of documentation specialists who know exactly how you write Jira tickets, present to executives, and communicate with users. You provide raw input (notes, Jira tickets, meeting transcripts, screenshots), and the system generates professional documentation across all formats.

## How It Works

The system provides two powerful workflows:

### Workflow 1: From Jira Requirements → Product Documentation
Transform existing Jira tickets into multiple document formats:
- **Feature roadmap entries** for strategic planning
- **What's New documentation** for users
- **LinkedIn posts** for product announcements
- **Updated PRDs** with comprehensive details

### Workflow 2: From Raw Content → Structured Requirements
Transform unstructured input into professional documentation:
- **Meeting notes → Jira requirements**
- **Voice transcripts → User stories**
- **Screenshots/images → Feature specifications**
- **Raw ideas → Comprehensive PRDs**

## Voice Learning System

The system learns from three dimensions of your writing:

1. **Presentation Voice**: Your strategic communication style from slides and executive summaries
2. **Public Voice**: Your thought leadership tone from blog posts and LinkedIn articles
3. **Technical Voice**: Your precision and clarity from Jira tickets and technical docs

This multi-dimensional learning ensures every document sounds authentically like you, while optimized for its specific purpose.

## The Magic Workflow

### Starting from Jira Requirements

1. **Export Jira Ticket**: Copy Jira content or provide ticket ID
2. **Parse Requirements**: `/parse-jira [content]` - Extracts key information
3. **Generate Documents**: Choose your output:
   - `/generate-roadmap` - Strategic roadmap entry
   - `/write-whats-new` - User-facing release notes
   - `/create-linkedin-post` - Professional announcement
   - `/update-prd` - Comprehensive PRD update

### Starting from Raw Content

1. **Capture Raw Input**: Drop meeting notes, transcripts, images into `/rawnotes`
2. **Extract Requirements**: `/extract-requirements` - Identifies features and specifications
3. **Create Documentation**: Choose your format:
   - `/create-jira` - Well-structured user stories
   - `/create-prd` - Comprehensive product requirements
   - `/define-scope` - Clear scope boundaries

### Analysis and Planning

- `/analyze-feasibility` - Technical and business viability assessment
- `/identify-dependencies` - Feature dependency mapping
- `/stakeholder-summary` - Executive-level overview

## Quick Start

### 1. Get This System

1. Clone this repository:
   ```bash
   cd ~/Documents/GitHub
   git clone [repository-url] pm-doc-generator
   cd pm-doc-generator
   ```

### 2. Install Claude Code

Visit: [anthropic.com/claude-code](https://www.anthropic.com/claude-code)

**Mac:**
```bash
brew install anthropics/claude/claude-code
# Or
curl -fsSL https://claude.ai/install.sh | sh
```

**Setup:**
```bash
# Login
claude auth login

# Navigate to your workspace
cd ~/Documents/GitHub/pm-doc-generator

# Start Claude Code
claude
```

### 3. Customize Your Workspace

**Add Your Voice Samples** (Most Important!)

1. Open [context/pm-voice-samples.md](context/pm-voice-samples.md)
2. Add 2-3 examples from each category:
   - Your presentation slides or strategic documents
   - Your blog posts or LinkedIn articles
   - Your Jira tickets or technical requirements
3. This teaches Claude your authentic voice

**Add Your Templates**

1. Open [context/product-templates.md](context/product-templates.md)
2. Add your company's standard templates for:
   - Jira user stories
   - PRD structure
   - Roadmap format
   - What's New style

**Add Company Guidelines**

1. Open [context/company-guidelines.md](context/company-guidelines.md)
2. Add:
   - Company terminology and branding
   - Product naming conventions
   - Stakeholder preferences
   - Approval processes

### 4. Ready to Generate!

The system is now ready. No additional setup needed - all commands and agents are built-in.

## Complete Example Walkthrough

### Example 1: Jira Ticket → Multi-Format Documentation

**Starting Point**: You have a Jira ticket for a new feature

**Step 1: Parse Jira Content**
```
/parse-jira PROD-1234
```
Or paste the content:
```
/parse-jira
Title: User Authentication with SSO
Description: As a user, I want to login with SSO...
```

**Claude analyzes and extracts:**
- Feature name and description
- User personas and use cases
- Acceptance criteria
- Technical requirements
- Success metrics

**Step 2: Generate Roadmap Entry**
```
/generate-roadmap
```

**Claude creates:**
```markdown
## SSO Authentication Integration (Q2 2024)

**Strategic Value**: Reduces friction in enterprise sales by enabling
seamless integration with existing identity providers, addressing our
#1 enterprise customer request.

**Target Customers**: Mid-market and enterprise organizations with
existing Okta, Azure AD, or Google Workspace deployments.

**Expected Impact**:
- 40% reduction in user onboarding time
- 25% increase in trial-to-paid conversion for enterprise segment
- Eliminates password-related support tickets (currently 15% of volume)

**Dependencies**: Security audit completion, OAuth 2.0 implementation

**Timeline**: 8-week development cycle, 2-week beta testing
```

**Step 3: Generate What's New Documentation**
```
/write-whats-new
```

**Claude creates:**
```markdown
# Single Sign-On (SSO) Authentication Now Available

Log in to [Product Name] using your company's existing identity
provider - no separate password needed.


## How It Works

1. Click "Sign in with SSO" on the login page
2. Enter your company email address
3. Authenticate through your organization's login page
4. Access [Product Name] automatically

## Benefits

- **Faster Login**: One-click access through your familiar company login
- **Enhanced Security**: Leverage your organization's security policies
- **Simplified Management**: IT admins control access centrally

## Getting Started

Contact your IT administrator to enable SSO for your organization,
or reach out to our support team for setup assistance.
```

**Step 4: Create LinkedIn Post**
```
/create-linkedin-post
```

**Claude creates:**
```
We just shipped something our enterprise customers have been asking for.

Single Sign-On authentication is now live.

Here's why this matters:

For users: No more juggling multiple passwords. One-click access
through your company's existing login.

For IT teams: Centralized access control. Consistent security policies.
Simplified onboarding and offboarding.

For organizations: Faster adoption. Better compliance. Reduced
support overhead.

The result? 40% faster onboarding and significantly improved security
posture for enterprise deployments.

If your team has been waiting for SSO support - it's here.

Link to full announcement in comments.

#ProductManagement #EnterpriseSoftware #SaaS #Authentication
```

### Example 2: Meeting Notes → Jira Requirements

**Starting Point**: Raw notes from a customer interview

**Step 1: Add Raw Notes**
Create `/rawnotes/customer-interview-acme-corp.md`:
```markdown
Customer: ACME Corp, spoke with Sarah (PM) and Mike (Engineer)

Pain points:
- Current export takes 5-10 minutes for large datasets
- Can't filter data before export
- Only CSV format available, need Excel
- No way to schedule recurring exports

Would pay extra for:
- Faster exports (under 1 minute)
- Custom column selection
- Multiple format options
- Scheduled exports with email delivery

Competitive gap: Competitor X offers scheduled exports,
they're considering switching
```

**Step 2: Extract Requirements**
```
/extract-requirements
```

**Claude analyzes and creates:**
```markdown
## Identified Features

### 1. Advanced Data Export System

**User Need**: Faster, more flexible data export capabilities

**Key Requirements**:
- Export performance: <1 minute for datasets up to 100k rows
- Pre-export filtering and column selection
- Multiple format support (CSV, Excel, JSON)
- Export scheduling with email delivery
- Export history and re-download capability

**User Personas**:
- Data analysts needing regular reports
- Operations teams requiring automated exports
- Enterprise customers with compliance requirements

**Business Impact**:
- Addresses churn risk from enterprise segment
- Competitive differentiation vs. Competitor X
- Potential for premium tier pricing

**Priority**: High (competitive pressure + churn risk)
```

**Step 3: Create Jira Tickets**
```
/create-jira
```

**Claude generates multiple user stories:**

```markdown
## Epic: Advanced Data Export System

### Story 1: Optimized Export Performance
**Title**: As a data analyst, I want faster data exports so I can
quickly download large datasets

**Description**:
Current export process takes 5-10 minutes for large datasets.
Users need exports to complete in under 1 minute for datasets up
to 100k rows.

**Acceptance Criteria**:
- [ ] Export completes in <60 seconds for 100k row dataset
- [ ] User receives progress indicator during export
- [ ] Export doesn't block other system operations
- [ ] Failed exports provide clear error messages

**Technical Notes**:
- Consider async processing with notification
- Implement export job queue
- Optimize database queries
- Consider chunked/streaming exports

**Priority**: High
**Story Points**: 8
**Labels**: performance, export, backend

---

### Story 2: Pre-Export Filtering and Column Selection
**Title**: As a user, I want to filter and select columns before
export so I only download the data I need

**Description**:
Users need to customize exports to include only relevant data,
reducing file size and processing time.

**Acceptance Criteria**:
- [ ] Filter interface available before export
- [ ] Column selection with select all/none options
- [ ] Preview shows row count before export starts
- [ ] Filter and column settings saved for reuse
- [ ] Works with all supported export formats

**Priority**: High
**Story Points**: 5
**Labels**: export, frontend, filtering

---

### Story 3: Multiple Export Format Support
**Title**: As a user, I want to export in multiple formats so I can
use the data in my preferred tools

**Description**:
Currently only CSV is supported. Users need Excel and JSON formats
for different use cases.

**Acceptance Criteria**:
- [ ] CSV export (existing, ensure feature parity)
- [ ] Excel (.xlsx) export with proper formatting
- [ ] JSON export option
- [ ] Format selection in UI
- [ ] All formats support column selection and filtering

**Technical Notes**:
- Use ExcelJS or similar for Excel generation
- Ensure consistent data formatting across formats
- Consider memory usage for large exports

**Priority**: Medium
**Story Points**: 5
**Labels**: export, formats, backend

---

### Story 4: Scheduled Exports with Email Delivery
**Title**: As an operations user, I want to schedule recurring exports
so I automatically receive regular reports

**Description**:
Users need automated, recurring exports delivered via email without
manual intervention.

**Acceptance Criteria**:
- [ ] Create scheduled export with frequency (daily/weekly/monthly)
- [ ] Select filters and columns for scheduled export
- [ ] Receive email with download link when export completes
- [ ] View and manage scheduled exports
- [ ] Pause/resume scheduled exports
- [ ] Receive notification if scheduled export fails

**Priority**: Medium
**Story Points**: 13
**Labels**: export, automation, email, backend

**Dependencies**:
- Requires Stories 1, 2, 3 to be completed first
```

**Step 4: Create Comprehensive PRD**
```
/create-prd
```

**Claude generates a full PRD** (excerpt):

```markdown
# Product Requirements Document: Advanced Data Export System

## Executive Summary

This PRD defines requirements for a comprehensive data export system
that addresses critical user needs for faster, more flexible data exports
with automation capabilities.

**Problem**: Current export functionality is slow (5-10 minutes),
inflexible (CSV only), and requires manual execution, creating friction
for enterprise users and increasing churn risk.

**Solution**: Advanced export system with <1min performance, multiple
formats, pre-export customization, and scheduling capabilities.

**Success Metrics**:
- Export time reduced by 80% (from 5-10min to <1min)
- 60% of power users adopt scheduled exports within 3 months
- 25% reduction in export-related support tickets
- Improved NPS from enterprise segment (+15 points)

## User Research & Problem Validation

### Customer Interviews
- ACME Corp (Interview 2024-01-15): Considering competitor due to
  lack of scheduled exports
- [Additional interview summaries from raw notes]

### Usage Data
- 45% of active users perform weekly exports
- Average export size: 50k rows
- 30% of exports are repeated with same filters monthly

## User Stories & Use Cases

[Detailed user stories with scenarios]

## Functional Requirements

### Performance Requirements
- FR-1: Export completion time <60 seconds for 100k rows...

[Complete technical specifications]

## Technical Architecture

[System design, API specifications, data models]

## Success Metrics & KPIs

[Detailed measurement plan]

## Launch Plan

[Rollout strategy, beta testing, documentation needs]
```

## Tips for Success

1. **Provide Rich Voice Samples**: The more examples you provide, the better Claude matches your style
2. **Be Specific About Output**: Specify if you want "executive roadmap" vs "engineering roadmap"
3. **Iterate on Outputs**: Ask Claude to adjust tone, add detail, or reformat
4. **Save Good Outputs**: Copy successful documents back to your examples
5. **Use Images**: Screenshot UIs, mockups, or whiteboards for visual requirements
6. **Combine Workflows**: Use `/parse-jira` then immediately `/create-prd` for comprehensive docs

## File Structure

```
pm-doc-generator/
├── README.md                      # This guide
├── CLAUDE.md                      # Instructions for Claude
├── .claude/
│   ├── commands/                  # Workflow commands
│   │   ├── parse-jira.md
│   │   ├── create-jira.md
│   │   ├── create-prd.md
│   │   ├── generate-roadmap.md
│   │   ├── write-whats-new.md
│   │   └── extract-requirements.md
│   └── agents/                    # Document specialists
│       ├── jira-writer.md
│       ├── prd-specialist.md
│       ├── roadmap-formatter.md
│       ├── whats-new-creator.md
│       └── linkedin-pm-repurposer.md
├── context/
│   ├── pm-voice-samples.md       # Your writing examples
│   ├── product-templates.md      # Company templates
│   ├── company-guidelines.md     # Style guides & standards
│   └── jira-patterns.md          # Jira formatting patterns
├── rawnotes/                      # Meeting notes, transcripts
├── jira-exports/                  # Exported Jira tickets
├── research/                      # Market research, user feedback
└── drafts/                        # Work in progress
```

## Document Output Types

The system asks for output type if not specified. Available outputs:

### From Jira Requirements
- **Roadmap Entry**: Strategic feature description for executive stakeholders
- **What's New**: User-friendly feature announcement
- **LinkedIn Post**: Professional product update for social media
- **PRD Update**: Comprehensive technical specification
- **Scope Document**: Clear feature boundaries and acceptance criteria

### From Raw Content
- **Jira User Stories**: Well-structured requirements with acceptance criteria
- **PRD**: Complete product requirements document
- **Feature Brief**: Concise feature overview for alignment
- **Stakeholder Summary**: Executive-level overview
- **Technical Specification**: Detailed implementation requirements

## Advanced Features

### Multi-Modal Input Processing
- **Screenshots**: Extract UI requirements from mockups
- **Whiteboard Photos**: Convert brainstorming sessions to structured docs
- **Voice Transcripts**: Transform meeting recordings into requirements
- **PDF Specs**: Parse external documents and specifications

### Dependency Mapping
```
/identify-dependencies [feature-name]
```
Automatically identifies:
- Technical dependencies (APIs, infrastructure)
- Feature dependencies (prerequisite features)
- Team dependencies (other team deliverables)
- External dependencies (third-party integrations)

### Feasibility Analysis
```
/analyze-feasibility [paste requirements]
```
Provides assessment of:
- Technical complexity and risks
- Resource requirements
- Timeline estimates
- Alternative approaches

## Troubleshooting

**"Claude doesn't sound like me"**
→ Add more diverse voice samples to [context/pm-voice-samples.md](context/pm-voice-samples.md)

**"Documents too technical/not technical enough"**
→ Specify output audience: "Create roadmap entry for executives" or "Create technical spec for engineers"

**"Jira tickets lack detail"**
→ Add your best Jira examples to [context/jira-patterns.md](context/jira-patterns.md)

**"Need different document format"**
→ Provide template in [context/product-templates.md](context/product-templates.md)

**Need help?**
→ Type `/help` in Claude Code for assistance

## What's Next?

Once comfortable with basic workflows:
- Create custom commands for your specific doc types
- Train agents on your company's unique processes
- Integrate with your Jira API for direct ticket creation
- Build templates for recurring document types
- Use Claude to analyze what documentation approaches work best

## Contributing

Have ideas to improve this system? Contributions welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Improving agent prompts
- Adding new document types
- Enhancing workflow commands
- Sharing effective templates

Help make product documentation easier for PMs everywhere!

## License

[Your chosen license]

---

**Made for Senior Product Managers** who want to spend less time on documentation and more time on strategy, user research, and product decisions.
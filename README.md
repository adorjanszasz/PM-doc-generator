# PM Documentation Generator

## What This System Does for Product Managers

**This system turns Claude Code into your personal product documentation assistant** - a specialized writing system that learns your voice and automatically creates every document type a product manager needs.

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
- **Customer interviews → Requirements analysis**


## How To Use

### Starting from Jira Requirements

Simply tell Claude what you want:
- "Parse this Jira ticket and create a roadmap entry"
- "Turn PROD-1234 into a What's New announcement"
- "Generate a LinkedIn post from this user story"
- "Update the PRD with this feature"

### Starting from Raw Content

Drop notes in `/rawnotes` and ask Claude:
- "Extract requirements from my customer interview notes"
- "Turn my meeting transcript into Jira user stories"
- "Create a PRD from this feature brainstorm"
- "Convert these notes into structured requirements"

### Quick Commands (Optional)

Power users can use slash commands:
- `/parse-jira` - Analyze Jira content
- `/extract-requirements` - Identify features from raw notes
- `/create-jira` - Generate user stories
- `/create-prd` - Build comprehensive PRD
- `/generate-roadmap` - Create strategic roadmap entry
- `/write-whats-new` - Write user-facing release notes
- `/create-linkedin-post` - Draft professional announcement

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

**Add Your Jira Templates**

1. Open [context/Jira_template_functional.xml](context/Jira_template_functional.xml)
2. Open [context/Jira_template_nonfunctional.xml](context/Jira_template_nonfunctional.xml)
3. Customize with your team's Jira field structure and conventions

**Customize Your PRD Template**

1. Open [context/srs-template.md](context/srs-template.md)
2. Adjust sections to match your organization's PRD format

**Add Company Guidelines**

1. Open [context/company-guidelines.md](context/company-guidelines.md)
2. Add:
   - Company terminology and branding
   - Product naming conventions
   - Stakeholder preferences
   - Approval processes

### 4. Ready to Generate!

The system is now ready. No additional setup needed - all commands and agents are built-in.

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


## Troubleshooting

**"Claude doesn't sound like me"**
→ Add more diverse voice samples to [context/pm-voice-samples.md](context/pm-voice-samples.md)

**"Documents too technical/not technical enough"**
→ Specify output audience: "Create roadmap entry for executives" or "Create technical spec for engineers"

**"Jira tickets lack detail"**
→ Add your best Jira examples to [context/jira-patterns.md](context/jira-patterns.md)

**"Need different document format"**
→ Customize [context/srs-template.md](context/srs-template.md) or add examples to voice samples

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

MIT

---
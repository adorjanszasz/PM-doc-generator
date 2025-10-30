# Quick Start Guide

## First Time Setup

### 1. Open This Workspace in Claude Code

```bash
cd ~/Documents/GitHub/pm-doc-generator
claude
```

Or in VS Code with Claude Code extension:
- File → Open Folder → Select `pm-doc-generator`

### 2. Customize Context Files (One-Time Setup)

Add your examples to these files:

#### A. Voice Samples
Edit [context/pm-voice-samples.md](context/pm-voice-samples.md)
- Add 2-3 presentation/strategic docs
- Add 2-3 blog posts or LinkedIn articles
- Add 2-3 Jira tickets you've written

#### B. Company Guidelines
Edit [context/company-guidelines.md](context/company-guidelines.md)
- Product naming conventions
- Terminology standards
- Brand voice and tone
- Jira label conventions

#### C. Jira Patterns
Edit [context/jira-patterns.md](context/jira-patterns.md)
- Your Jira hierarchy
- Story point scale
- Priority guidelines
- Workflow states

#### D. Jira Templates
Add your XML templates to `context/`:
- `Jira_template_functional.xml`
- `Jira_template_nonfunctional.xml`

#### E. Jira Examples
Add example tickets to `context/jira-references/`:
- `example-user-story.md`
- `example-epic.md`
- `example-bug.md`
- etc.

### 3. You're Ready!

Once context files are populated, start using the commands.

---

## Daily Workflow

### Scenario 1: Meeting Notes → Jira Tickets

1. Drop meeting notes in `rawnotes/meeting-notes-YYYY-MM-DD.md`
2. In Claude Code:
   ```
   /extract-requirements
   ```
3. Review the analysis
4. Generate Jira tickets:
   ```
   /create-jira
   ```
5. Find output in `drafts/jira-tickets-[topic]-[date].xml`

### Scenario 2: Jira Ticket → Multiple Documents

1. Copy Jira ticket content or ID
2. In Claude Code:
   ```
   /parse-jira [paste content or ticket ID]
   ```
3. Generate documents:
   ```
   /generate-roadmap
   /write-whats-new
   /create-linkedin-post
   ```
4. Find outputs in `drafts/` folder

### Scenario 3: Create Comprehensive PRD

1. Gather requirements (from notes, Jira, research)
2. In Claude Code:
   ```
   /create-prd [paste requirements or reference source files]
   ```
3. Find SRS document in `drafts/srs-[feature]-[date].md`

---

## Available Commands

| Command | Purpose |
|---------|---------|
| `/extract-requirements` | Analyze raw notes/transcripts to identify requirements |
| `/create-jira` | Generate Jira tickets from raw content |
| `/create-prd` | Create comprehensive SRS/PRD document |
| `/parse-jira` | Analyze existing Jira ticket |
| `/generate-roadmap` | Create strategic roadmap entry |
| `/write-whats-new` | Generate user-facing release notes |
| `/create-linkedin-post` | Create professional product announcement |

---

## Available Agents

Agents execute automatically when invoked:

| Agent | Invocation |
|-------|------------|
| `jira-writer` | Use the jira-writer agent |
| `prd-specialist` | Use the prd-specialist agent |
| `roadmap-formatter` | Use the roadmap-formatter agent |
| `whats-new-creator` | Use the whats-new-creator agent |
| `linkedin-pm-repurposer` | Use the linkedin-pm-repurposer agent |

---

## Folder Organization

```
rawnotes/           → Drop unprocessed content here
  ├── meeting-notes/
  ├── customer-interviews/
  └── voice-transcripts/

drafts/             → Generated documents appear here
  ├── jira-tickets-*.xml
  ├── srs-*.md
  ├── roadmap-*.md
  ├── whats-new-*.md
  └── linkedin-*.md

research/           → Requirements analysis
  └── requirements-analysis-*.md

jira-exports/       → Parsed Jira tickets
  └── parsed-*.md
```

---

## Tips for Success

1. **Start with voice samples**: The better your examples, the better the output
2. **Organize raw notes**: Create subfolders in `rawnotes/` by type
3. **Iterate on outputs**: Ask Claude to adjust tone, add detail, or reformat
4. **Save good outputs**: Copy successful docs back to context as examples
5. **Use images**: Screenshot UIs, mockups, whiteboards for visual requirements

---

## Troubleshooting

**"Output doesn't sound like me"**
→ Add more diverse examples to [context/pm-voice-samples.md](context/pm-voice-samples.md)

**"Jira tickets don't match our format"**
→ Add XML templates and examples to `context/`

**"Need different output format"**
→ Ask Claude to adjust, or create custom command in `.claude/commands/`

**Need help?**
→ Type `/help` in Claude Code

---

## Keyboard Shortcuts in Claude Code

- `/` - Open command palette
- `@` - Reference context files
- `Cmd/Ctrl + Enter` - Submit message
- `Cmd/Ctrl + K` - Clear conversation

---

## Next Steps

1. Complete one-time setup above
2. Try a simple workflow (meeting notes → Jira)
3. Refine context files based on output quality
4. Build your library of generated docs

Happy documenting! 🚀

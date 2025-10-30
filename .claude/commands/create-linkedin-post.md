# Create LinkedIn Post Command

Use this command to transform product updates into professional LinkedIn announcements.

## Usage
`/create-linkedin-post [paste feature description, What's New doc, roadmap entry, or SRS]`

## What This Command Does
1. Transforms product documentation into engaging LinkedIn content
2. Positions product updates in strategic business context
3. Creates professional, authentic posts that drive engagement
4. Maintains thought leadership voice
5. Optimizes for LinkedIn algorithm and professional audience

## Process

### Input Analysis
- **Feature Value**: Extract core business value and user benefit
- **Strategic Context**: Understand market positioning and competitive landscape
- **Audience Identification**: Determine who cares (customers, prospects, industry)
- **Engagement Angle**: Find the hook that drives comments and shares
- **Authenticity Elements**: Identify personal insights or lessons learned

### Context Integration
- Reference @context/pm-voice-samples.md for professional/public voice
- Apply @context/company-guidelines.md for brand positioning
- Balance professional authority with personal authenticity
- Use thought leadership framing

### LinkedIn Post Architecture

**Hook (First 2 Lines)** - Most Critical:
- Stop the scroll within 1.5 seconds
- Create curiosity or challenge conventional thinking
- Make it about the audience's problem, not your feature

**Value Delivery (Body)**:
- Share insight, not just announcement
- Connect feature to broader industry trend or challenge
- Provide actionable perspective
- Use story or specific example

**Engagement Driver (Closing)**:
- Thought-provoking question
- Invitation to share experiences
- Challenge to conventional thinking

## Output Format

```markdown
LINKEDIN POST:

[Hook line that challenges or intrigues]
[Second line that completes the thought and sets context]

[Brief paragraph providing strategic context or industry perspective]

[The "reveal" - what you've built/learned/discovered]

Key capabilities/insights:
→ [Capability/insight 1 with value emphasis]
→ [Capability/insight 2 with business impact]
→ [Capability/insight 3 with user benefit]

[Paragraph on broader implications or lessons learned]

[The result/impact - quantified where possible]

[Closing question or call-to-action that encourages meaningful engagement]

---

HASHTAGS:
#[Industry1] #[Capability2] #[Audience3] #[Topic4] #[Community5]

---

ENGAGEMENT STRATEGY:
- **Optimal posting time**: [Day and time based on audience]
- **First-hour response plan**: [How to engage with early commenters]
- **Expected engagement**: [Comments on X, insights/lessons; Y shares; Z reactions]
- **Follow-up content**: [What to post next to build on this]

---

PERFORMANCE TARGETS:
- Target engagement rate: [2-5% of followers]
- Target reach: [2-3x follower count with good engagement]
- Quality indicators: [Meaningful comments from target audience, shares by industry peers]

---

ALTERNATIVE VERSIONS:

**Shorter Version** (if main post feels too long):
[Condensed 800-900 character version]

**More Technical Version** (if audience skews engineering):
[Version with more technical detail]

**More Executive Version** (if audience skews leadership):
[Version emphasizing business strategy and ROI]
```

## Hook Frameworks

Choose based on your message:

**The Counterintuitive Truth**:
```
Most [professionals] think [common belief].
Here's why that's changing:
```

**The Transformation Story**:
```
[Timeframe] ago, [problem statement].
Today, [solution emerged]. Here's what changed:
```

**The Industry Challenge**:
```
[Industry problem] affects [percentage] of [audience].
We just found an approach that [breakthrough]:
```

**The Data Revelation**:
```
[Surprising statistic about problem space].
This is why:
```

**The Lesson Learned**:
```
After [time/experience] building [product area], I've learned:
[Key insight]
```

## Content Structure Patterns

### Pattern 1: Problem → Insight → Solution → Impact

```
[Hook about problem]

[Context on why this problem matters]

[Insight or approach you discovered]

What we built:
→ [Capability 1]
→ [Capability 2]
→ [Capability 3]

[The result - metrics, feedback, adoption]

[Question to audience about their experience with this problem]
```

### Pattern 2: Trend → Implication → Response → Lesson

```
[Hook about industry trend]

[What this means for [audience]]

[How we're responding / what we built]

Early results:
• [Result 1]
• [Result 2]
• [Result 3]

[Broader lesson or principle]

[Question about how others are handling this trend]
```

### Pattern 3: Challenge → Decision → Outcome → Reflection

```
[Hook about challenge faced]

[Context and why it mattered]

[Decision made or approach taken]

[What happened - outcome and metrics]

Key takeaway: [Insight that applies beyond your specific case]

[Question inviting others to share their approaches]
```

## Writing Guidelines

### Voice and Tone
- **Professional but personal**: Use "I" and "we" appropriately
- **Authentic**: Share real challenges, not just successes
- **Value-first**: Lead with insight, not promotion
- **Conversational**: Write like you're talking to a colleague
- **Specific**: Concrete examples and metrics over generalities

### Language Principles
- **Active voice**: "We built" not "A feature was built"
- **Strong verbs**: "Discovered" not "found out", "Slashed" not "reduced"
- **Specific numbers**: "40% faster" not "significantly faster"
- **Present tense**: Creates immediacy and relevance
- **Simple language**: No jargon unless audience-appropriate

### Formatting Best Practices
- **Line breaks**: Create white space for mobile reading
- **Bullets/arrows**: Use → or • for lists
- **Short paragraphs**: 2-3 lines maximum
- **Visual hierarchy**: Most important info in first half
- **Emoji use**: Minimal and professional (✨ 🚀 💡 acceptable)

## Hashtag Strategy

Select 3-5 hashtags in this hierarchy:

1. **Broad Professional**: #ProductManagement #EnterpriseArchitecture #TechLeadership
2. **Specific Niche**: #B2BSaaS #SupplyChainTech #CloudIntegration
3. **Trending/Timely**: Research current trends in your space
4. **Community**: #PMLife #TechInnovation #BuildInPublic
5. **Branded** (optional): Your company or product hashtag

**Research before posting**: Check hashtag popularity and relevance

## Quality Checklist

Before finalizing post:
- [ ] Hook creates curiosity in first 10 words
- [ ] Value clear by end of second paragraph
- [ ] Not overly promotional (80% insight, 20% product)
- [ ] Personal voice and authenticity present
- [ ] Specific examples or metrics included
- [ ] Formatted for mobile reading
- [ ] Post length 900-1,300 characters (optimal)
- [ ] Question encourages thoughtful responses
- [ ] Hashtags relevant and researched
- [ ] Voice matches @context/pm-voice-samples.md public style
- [ ] Terminology aligns with @context/company-guidelines.md
- [ ] Professional tone maintained throughout

## File Management
After creating LinkedIn post, automatically save to:
- **File Location**: `drafts/linkedin-[feature-slug]-[YYYY-MM-DD].md`
- **File Format**: Markdown with post and metadata
- **Naming Convention**: `linkedin-` prefix + feature slug + date
- **Multiple versions**: Save alternatives if created

Examples:
- `drafts/linkedin-sso-authentication-2024-01-15.md`
- `drafts/linkedin-export-system-thought-leadership-2024-01-15.md`

## Best Practices

### Engagement Optimization
- **Post timing**: Tuesday-Thursday, 8-10am or 12-1pm in target timezone
- **First-hour critical**: Respond to all comments in first 60 minutes
- **Ask questions**: End with genuine question you'll engage with
- **No links in post**: Reduces reach; add link in first comment instead
- **Tag sparingly**: Only tag if genuinely relevant and adding value

### Content Balance
- **80/20 rule**: 80% value/insight, 20% product mention
- **Story over spec sheet**: Human stories beat feature lists
- **Problem before solution**: Make audience nod before offering answer
- **Humble confidence**: Confident in value, humble about journey
- **Invite dialogue**: You're starting conversation, not broadcasting

### Algorithm Signals
- **Dwell time**: Aim for 8-10 second read time
- **Comment rate**: Design to encourage comments not just likes
- **Shares**: Content that helps audience look smart to their network
- **Native content**: No external links in main post
- **Consistent posting**: Algorithm rewards regular posters

## Downstream Actions

After creating LinkedIn post:
- Schedule post for optimal time
- Prepare to engage with comments in first hour
- Draft first comment with link (if needed)
- Alert team to engage authentically
- Track engagement metrics
- Save high-performing posts as examples for future

## Error Handling

If input is:
- **Too technical**: Translate to business value and strategic context
- **Too promotional**: Reframe around industry insight with product as example
- **No clear hook**: Find the counterintuitive or challenging angle
- **Missing metrics**: Use qualitative impact or industry data
- **Boring**: Find the human story or unexpected lesson learned
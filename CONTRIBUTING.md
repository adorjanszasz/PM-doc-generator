# Contributing to PM Documentation Generator

Thank you for your interest in improving this PM documentation system!

## How to Contribute

### Improving Agents and Commands

If you've discovered better prompts, workflows, or approaches:

1. Test your improvements thoroughly with real PM work
2. Document what problems the improvement solves
3. Share examples of before/after output quality
4. Submit via pull request with clear description

### Adding New Document Types

If you need a new documentation format:

1. Create the command in `.claude/commands/`
2. Create the corresponding agent in `.claude/agents/` (if needed)
3. Update `CLAUDE.md` to reference the new workflow
4. Add examples to README.md
5. Test with multiple scenarios

### Enhancing Templates

If you have better SRS, Jira, or other templates:

1. Add to `context/` folder
2. Update relevant commands to reference the template
3. Provide rationale for the improvement
4. Include example output

## Guidelines

- **Test First**: Verify improvements with real PM documentation tasks
- **Document Clearly**: Explain what and why, not just what changed
- **Maintain Voice**: Keep authentic PM communication voice
- **Stay Focused**: This tool is for PM documentation, not general writing

## Questions?

Open an issue to discuss ideas before making large changes.

Thank you for helping make PM documentation easier!

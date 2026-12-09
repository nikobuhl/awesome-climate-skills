# awesome-climate-skills
Vetted AI agent skills for climate startups and companies, across every climate sector. Every skill cites its sources and shows when it was last checked.

# Why this list exists

General skill directories now list thousands of skills, but almost none for climate work, and none that cover all of it. Climate work is also where a wrong answer costs money or credibility: a misread CBAM threshold, a Scope 3 category in the wrong place, a building energy model run on the wrong weather file, or a green claim that breaches consumer law.

This list covers the cross-cutting functions every climate company needs (reporting, carbon accounting, finance and risk, markets and MRV, data) and the sectors they work in (energy, buildings, transport, industry, food and land, nature, waste, adaptation, digital).

This list is different in two ways:

- **Sourced.** Every skill links to the regulation, standard or dataset it relies on, with the version it was built against.
- **Dated.** Every skill shows when it was last checked.

All skills follow the open [Agent Skills](https://agentskills.io/specification) standard. They work in Claude, Codex, Cursor, Gemini CLI, GitHub Copilot and [other compatible agents](https://agentskills.io/clients).

## Quick start
 
**Claude Code:** copy the skill folder into `~/.claude/skills/` (personal) or `.claude/skills/` (project).

**Claude.ai:** zip the skill folder and upload it from [Plugins](https://claude.ai/plugins): Add → Upload plugin. If the sidebar still says Customize, use Customize → Skills → + → Create skill → Upload a skill.

**Other agents:** see the [Agent Skills client list](https://agentskills.io/clients) for where each agent loads skills from.
 
Each listed skill links to its own folder. Read its `SKILL.md` and any `scripts/` before installing (see [Security](#security)).

## Security
 
Skills are instructions that can run code. Before installing one:
 
- Read the `SKILL.md` and every file in `scripts/`.
- Check where data goes. Listed skills must not send your data to any endpoint that isn't declared in the `SKILL.md`.
- Don't give a skill confidential financials, supplier data or personal data unless you trust its source and its declared endpoints.

## Governance & conflicts of interest
 
- The list has no paid placements and no sponsor ordering. Entries are sorted alphabetically within each category.
- A maintainer can't approve their own skill above 📋 Listed.
- Decisions about inclusion are made in public issues.
 
## Contributing
 
Contributions are welcome, especially from practitioners:
 
1. Check the skill solves a real climate task and isn't already listed.
2. Build it to the [Agent Skills spec](https://agentskills.io/specification).
3. Add sources, `last_verified` and a test set in `tests/`.
4. Open a PR titled `Add skill-name`.
 
## FAQ

<details>
<summary><strong>Is this legal or compliance advice?</strong></summary>

No. See the warning at the top.

</details>

<details>
<summary><strong>Why so few skills?</strong></summary>

On purpose. We would rather list 20 skills you can trust than 2,000 you can't. Sectors fill as vetted skills arrive, so an empty section means nothing has passed the bar yet.

</details>

<details>
<summary><strong>Why the UK and EU first for compliance?</strong></summary>

That's where the most climate rules come into force between 2026 and 2027. Sector sections aren't limited to the UK and EU: each skill states its jurisdiction, and global skills are welcome.

</details>

<details>
<summary><strong>Is this only about compliance?</strong></summary>

No. Compliance and reporting are one function. The list covers every climate sector, as long as a skill can cite a standard, methodology or dataset and show worked examples.

</details>

<details>
<summary><strong>Can I list a commercial skill?</strong></summary>

Yes, if the skill itself is openly licensed and meets the tier criteria. Paid services behind it must be disclosed.

</details>

<details>
<summary><strong>What's a "skill" here?</strong></summary>

A folder with a `SKILL.md` that tells an AI agent how to do one specific task well. It isn't a course or training for people.

</details>

## Resources

### Official Documentation

- [Claude Skills Overview](https://claude.com/resources/articles/skills) - Official announcement and features
- [Skills User Guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) - How to use skills in Claude
- [Creating Custom Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) - Skill development guide
- [Skills API Documentation](https://platform.claude.com/docs/en/build-with-claude/skills-guide) - API integration guide
- [Agent Skills Blog Post](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) - Engineering deep dive

### Community Resources

- [Anthropic Skills Repository](https://github.com/anthropics/skills) - Official example skills
- [Claude Community](https://claude.com/community) - Discuss skills with other users
- [Skills Marketplace](https://claude.ai/directory) - Discover and share skills

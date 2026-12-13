# awesome-climate-skills
Curated AI agent skills for climate startups and companies, across every climate sector. Most skills cite their sources and show when they were last checked.

**Last full review: 2026-12-09**

## Why this list exists

General skill directories now list thousands of skills, but almost none for climate work, and none that cover all of it. Climate work is also where a wrong answer costs money or credibility: a misread CBAM threshold, a Scope 3 category in the wrong place, a building energy model run on the wrong weather file, or a green claim that breaches consumer law.

This list covers the cross-cutting functions every climate company needs (reporting, carbon accounting, finance and risk, markets and MRV, data) and the sectors they work in (energy, buildings, transport, industry, food and land, nature, waste, adaptation, digital).

This list is different in two ways:

- **Sourced.** Most skills link to the regulation, standard or dataset it relies on, with the version it was built against.
- **Dated.** Most skills show when it was last checked.

All skills follow the open [Agent Skills](https://agentskills.io/specification) standard. They work in Claude, Codex, Cursor, Gemini CLI, GitHub Copilot and [other compatible agents](https://agentskills.io/clients).

## Quick start

The fastest route is the open [`skills` CLI](https://skills.sh). It works with Claude Code, Codex, Cursor, OpenCode and 75+ agents, and pulls each skill straight from its author's repository — no account, no marketplace, no vendored copy to keep in sync.

```bash
# All four carbon-accounting & ESG skills in one command
npx skills add https://github.com/mohitagw15856/pm-claude-skills/tree/main/plugins/pm-climate/skills \
  --skill '*' -a claude-code -y
```

Swap `claude-code` for your agent (`codex`, `cursor`, `opencode`, …). Drop `-y` to choose interactively. Skills install into the current project by default; add `-g` to install user-wide.

### Restore the exact curated set

This repo ships a [`skills-lock.json`](skills-lock.json) that pins every skill to the commit it was reviewed at. Clone and restore the whole set in one command:

```bash
git clone https://github.com/nikobuhl/awesome-climate-skills
cd awesome-climate-skills
npx skills install -a claude-code -y
```

That restores the eight Skills-CLI-installable skills at the exact commits checked on 2026-12-09. The generated `.claude/skills/` and `.agents/skills/` folders are git-ignored; the lockfile is the source of truth. The two Heft skills install via their marketplace (see [Earth observation & nature](#earth-observation--nature)).

### Manual install

**Claude Code:** copy the skill folder into `~/.claude/skills/` (personal) or `.claude/skills/` (project).

**Claude.ai:** zip the skill folder and upload it from [Plugins](https://claude.ai/plugins): Add → Upload plugin. If the sidebar still says Customize, use Customize → Skills → + → Create skill → Upload a skill.

**Other agents:** see the [Agent Skills client list](https://agentskills.io/clients) for where each agent loads skills from.

Each entry links to its source. Read its `SKILL.md` and any `scripts/` before installing (see [Security](#security)).

## Carbon accounting & ESG

From the [`pm-climate`](https://github.com/mohitagw15856/pm-claude-skills) plugin by **Mohit Aggarwal** (MIT).

| Skill | What it does | Checked |
|---|---|---|
| `carbon-accounting-check` | Sanity-checks a GHG inventory before a report or audit: boundary review, Scope 1/2/3 validation, year-over-year emissions explanations, assurance prep. | 2026-12-09 |
| `climate-risk-assessment` | Physical and transition climate risk for a site, product, or portfolio, with scenario-based TCFD/ESRS structure. | 2026-12-09 |
| `esg-disclosure-draft` | Drafts an audit-ready ESG disclosure section in a CSRD/ESRS-flavored structure, adaptable to other frameworks. | 2026-12-09 |
| `greenwashing-self-audit` | Audits your own marketing and report claims for greenwashing risk before a regulator, journalist, or competitor does. | 2026-12-09 |

**Install** (no marketplace needed — installs only these four skills)

```bash
npx skills add https://github.com/mohitagw15856/pm-claude-skills/tree/main/plugins/pm-climate/skills \
  --skill '*' -a claude-code -y
```

Or via Claude's plugin UI:

```
/plugin marketplace add mohitagw15856/pm-claude-skills
/plugin install pm-climate@pm-claude-skills
```

- Source: <https://github.com/mohitagw15856/pm-claude-skills>
- Author: Mohit Aggarwal
- License: MIT — see [LICENSE](https://github.com/mohitagw15856/pm-claude-skills/blob/main/LICENSE)

## Climate science & agri data

From [**awesome-rosetta-skills**](https://github.com/xjtulyc/awesome-rosetta-skills) by the awesome-rosetta-skills contributors (MIT).

| Skill | What it does | Checked |
|---|---|---|
| `climate-trends` | Mann-Kendall trend tests, Sen's slope, ETCCDI climate extreme indices (RX1day, R10mm, TX90p), and IPCC AR6-style figures from ERA5, CMIP6, or station data. | 2026-12-09 |

**Install**

```bash
npx skills add https://github.com/xjtulyc/awesome-rosetta-skills --skill climate-trends -a claude-code -y
```

- Source: <https://github.com/xjtulyc/awesome-rosetta-skills>
- Author: awesome-rosetta-skills contributors
- License: MIT — see [LICENSE](https://github.com/xjtulyc/awesome-rosetta-skills/blob/main/LICENSE)

## Earth observation & nature

From [**Heft Agent Commons**](https://heft.earth/shared-skills/) by **Heft** (MIT). Built for teams looking after land and sea; also useful for nature-based climate projects and MRV.

| Skill | What it does | Checked |
|---|---|---|
| `sentinel-2-time-series` | Builds a clean per-pixel Sentinel-2 time series for a coastal or wetland site, removes cloud and haze, and flags months outside the seasonal norm. | 2026-12-09 |
| `commons` | Methods and data guides for Earth Engine, Sentinel-2, coastlines and habitats, river flow, boundaries, beach briefs, and funding feeds. | 2026-12-09 |

**Install** (Heft publishes a Claude marketplace; the `skills` CLI has no index for these yet)

```
/plugin marketplace add https://heft.earth/claude/marketplace.json
/plugin install sentinel-2-time-series@heft
/plugin install commons@heft
```

- Source: <https://heft.earth/shared-skills/> · marketplace: <https://heft.earth/claude/marketplace.json>
- Author: Heft (hello@heft.earth)
- License: MIT

## Funding & grants

The skill answers from a dated dataset of UK climate funding calls and past Innovate UK winners, and it cites the official funder page for each call.

| Skill | What it does | Checked |
|---|---|---|
| `uk-climate-grant-finder` | Lists open UK climate funding calls (Innovate UK, UKRI, and woodland and farming grants) with deadlines, amounts, who can lead and the official link, and lists past-year Innovate UK winners. Answers only from the published dataset. It is research support and does not decide eligibility. | 2026-12-13 |

**Install**

```bash
npx skills add https://github.com/nikobuhl/awesome-climate-skills --skill uk-climate-grant-finder -a claude-code -y
```

- Source: [`skills/uk-climate-grant-finder/SKILL.md`](skills/uk-climate-grant-finder/SKILL.md). The data comes from the grant finder site named in that file, which shows its own last-checked date.
- Author: the maintainer of this list
- License: to be confirmed by the maintainer

## Sustainable finance

From the [`sustainable-finance-plugin`](https://github.com/marlonliu-sg/sustainable-finance-plugin) by **Marlon Zhang** (NUS MSc Sustainable and Green Finance).

| Skill | What it does | Checked |
|---|---|---|
| `net-zero-pathway` | SBTi-aligned net-zero transition pathway modeling and transition planning. | 2026-12-09 |
| `sfdr-pai` | SFDR Principal Adverse Impact indicators (14 mandatory + optional) and PAI statement drafting. | 2026-12-09 |
| `tcfd-issb-disclosure` | TCFD four-pillar climate disclosure and ISSB IFRS S2 compliance. | 2026-12-09 |

**Install** (direct from the repo; no marketplace needed)

```bash
npx skills add https://github.com/marlonliu-sg/sustainable-finance-plugin/tree/main/skills \
  --skill net-zero-pathway --skill sfdr-pai --skill tcfd-issb-disclosure \
  -a claude-code -y
```

Or copy the folders manually:

```bash
git clone https://github.com/marlonliu-sg/sustainable-finance-plugin
cp -r sustainable-finance-plugin/skills/{net-zero-pathway,sfdr-pai,tcfd-issb-disclosure} ~/.claude/skills/
```

- Source: <https://github.com/marlonliu-sg/sustainable-finance-plugin>
- Author: Marlon Zhang
- License: **none** — no license file in the repository at the time of review. This one is not open source; confirm terms with the author before using or redistributing it.

## Honourable mentions

Also checked on 2026-12-09 and worth a look:

| Skill | What it does | Source |
|---|---|---|
| `air-quality-openaq` | Air-quality data analysis via OpenAQ. | [awesome-rosetta-skills](https://github.com/xjtulyc/awesome-rosetta-skills) (MIT) |
| `conservation-radar` | Watches new science, policy, and news for one place and writes a cited digest. | [Heft](https://heft.earth/shared-skills/) (MIT) |
| `era5-climate` | ERA5 reanalysis access and processing workflows. | [awesome-rosetta-skills](https://github.com/xjtulyc/awesome-rosetta-skills) (MIT) |
| `faostat-climate` | Agrifood climate assessments from UN FAOSTAT data. | [FAOSTAT Skills](https://github.com/berba-q/faostat-skills) by Griffiths Obli-Laryea (MIT) |
| `funding-map` | Maps and maintains funding routes for a conservation place. | [Heft](https://heft.earth/shared-skills/) (MIT) |
| `mangrove-storm-recovery` | Measures mangrove loss and recovery after a cyclone from 10 m satellite data. | [Heft](https://heft.earth/shared-skills/) (MIT) |
| `regenag-roi-model` | Regenerative agriculture ROI modeling. | [Sustainability Skills Library](https://github.com/ppwa-io/sustainability-skills-library) by ppwa-io (MIT) — file is `regenag-roi-model-skill.md`; rename to `SKILL.md` to install |
| `satellite-imagery` | Satellite imagery analysis workflows. | [awesome-rosetta-skills](https://github.com/xjtulyc/awesome-rosetta-skills) (MIT) |
| `sustainability-ai-news-scan` | Weekly AI × sustainability news scan. | [Sustainability Skills Library](https://github.com/ppwa-io/sustainability-skills-library) by ppwa-io (MIT) — file is `susty-ai-news-scan-SKILL.md`; rename to `SKILL.md` to install |

Install the FAOSTAT climate skill:

```bash
npx skills add https://github.com/berba-q/faostat-skills/tree/main/skills/climate \
  --skill faostat-climate -a claude-code -y
```

Or via Claude's plugin UI:

```
/plugin marketplace add berba-q/faostat-skills
/plugin install faostat-skills@faostat
```

## Security

Skills are instructions that can run code. Before installing one:

- Read the `SKILL.md` and every file in `scripts/`.
- Check where data goes. Listed skills must not send your data to any endpoint that isn't declared in the `SKILL.md`.
- Don't give a skill confidential financials, supplier data or personal data unless you trust its source and its declared endpoints.

## Governance & conflicts of interest

- The list has no paid placements and no sponsor ordering. Sections and entries are sorted alphabetically.
- A maintainer can't approve their own skill above 📋 Listed.
- Decisions about inclusion are made in public issues.

## Contributing

Contributions are welcome, especially from practitioners:

1. Check the skill solves a real climate task and isn't already listed.
2. Build it to the [Agent Skills spec](https://agentskills.io/specification) or point to an existing, openly licensed skill.
3. Add sources and a `last_verified` date where the skill is ours.
4. Open a PR titled `Add skill-name`.

For external skills, include the source link, author, license and the date you checked it. Prefer linking upstream over copying.

## FAQ

<details>
<summary><strong>Why so few skills?</strong></summary>

On purpose. We would rather list 20 skills you can trust than 2,000 you can't. Sectors fill as curated skills arrive, so an empty section means nothing has passed the bar yet.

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

## Credits

This list only points at other people's work. All rights remain with the original authors.

- **Mohit Aggarwal** — [`pm-climate`](https://github.com/mohitagw15856/pm-claude-skills), MIT. Carbon accounting, climate risk, ESG disclosure, and greenwashing audit skills.
- **Marlon Zhang** — [`sustainable-finance-plugin`](https://github.com/marlonliu-sg/sustainable-finance-plugin). Net-zero pathways, SFDR PAI, and TCFD/ISSB disclosure skills.
- **Heft** — [Agent Commons](https://heft.earth/shared-skills/), MIT. Earth observation, conservation funding, and place-based methods.
- **awesome-rosetta-skills contributors** — [`xjtulyc/awesome-rosetta-skills`](https://github.com/xjtulyc/awesome-rosetta-skills), MIT. Climate trend and earth-science research skills.
- **Griffiths Obli-Laryea** — [`berba-q/faostat-skills`](https://github.com/berba-q/faostat-skills), MIT. UN FAOSTAT food and agriculture analysis.
- **ppwa-io** — [`sustainability-skills-library`](https://github.com/ppwa-io/sustainability-skills-library), MIT. Sustainability practitioner workflows.

If you are an author and want an entry changed or removed, open an issue and it will be handled promptly.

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

## License

This list is released under the [MIT License](LICENSE). The skills it links to are licensed by their respective authors; see each entry.

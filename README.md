# Marketing Pro Skill

A general marketing skill for any business — strategy, content, campaigns, and measurement.

`marketing-pro` helps an AI assistant plan and improve marketing for a product, service, local business, online store, creator, nonprofit, or professional practice. It covers audience and positioning, offers, content, social/email/search/partnership/ad campaigns, landing-page copy, launches, retention, referrals, and campaign measurement.

It is intentionally business-agnostic and contains no private pricing, internal scripts, or customer data.

## Premium

This repo is the free version. Marketing Pro Premium ($19) includes playbooks, templates, and a calculator. [Get the Premium version on Agensi](https://www.agensi.io/users/pathum-nimsara).

## Install

### With the skills CLI

```bash
npx skills add senanayaka2006/marketing-pro-skill
```

Select the `marketing-pro` skill if prompted, and choose the agent(s) you want to install it for.

### Manual copy

Clone the repository and copy the skill folder into your agent's skills directory:

```bash
git clone https://github.com/senanayaka2006/marketing-pro-skill.git
cp -r marketing-pro-skill/skills/marketing-pro ~/.claude/skills/marketing-pro
```

For a project-local Claude Code install, copy it to `.claude/skills/marketing-pro` inside the project instead:

```bash
mkdir -p .claude/skills
cp -r marketing-pro-skill/skills/marketing-pro .claude/skills/marketing-pro
```

For other agents that support the Agent Skills format, copy the whole `skills/marketing-pro/` folder — including its `references/` directory — into that agent's skills directory. On Windows, copy the folder with File Explorer or your preferred shell equivalent.

## Usage

Ask your assistant to use the skill, for example:

- "Use the marketing-pro skill to define the audience and positioning for my business, then write three supporting messages with proof points."
- "Use the marketing-pro skill to turn this offer into a two-week content plan with one call to action."
- "Use the marketing-pro skill to audit this landing page for clarity, proof, friction, and next-step strength."
- "Use the marketing-pro skill to plan a launch campaign with a goal, channels, assets, and a success metric."
- "Use the marketing-pro skill to review these campaign results and propose the next single test."

The skill should ask only for missing facts that materially change the answer, state assumptions, and never invent prices, reviews, results, credentials, deadlines, or availability.

## Repository structure

```text
marketing-pro-skill/
├── README.md
├── LICENSE
└── skills/
    └── marketing-pro/
        ├── SKILL.md
        └── references/
            ├── strategy-and-positioning.md
            ├── content-and-campaigns.md
            ├── measurement-and-experiments.md
            └── templates-and-checklists.md
```

- [`skills/marketing-pro/SKILL.md`](skills/marketing-pro/SKILL.md) — the skill itself, with YAML frontmatter (`name` and `description`) and the core workflow
- [`references/strategy-and-positioning.md`](skills/marketing-pro/references/strategy-and-positioning.md) — audience, research questions, positioning, offers, messaging
- [`references/content-and-campaigns.md`](skills/marketing-pro/references/content-and-campaigns.md) — channels, content pillars, campaign planning, copy, landing pages
- [`references/measurement-and-experiments.md`](skills/marketing-pro/references/measurement-and-experiments.md) — metrics, funnel diagnosis, testing, reporting
- [`references/templates-and-checklists.md`](skills/marketing-pro/references/templates-and-checklists.md) — one-page plan, campaign brief, content calendar, audits, pre-publish checks

## Core principles

1. **Start with the customer.** Name who it is for, what they want, and what is stopping them.
2. **Be specific.** A clear promise for a defined audience beats a vague claim for everyone.
3. **Show proof.** Use honest examples, permitted reviews, demonstrations, and real results.
4. **Make the next step obvious.** Every asset should have one primary call to action.
5. **Stay consistent.** Repeat the core message in the audience's language across channels.
6. **Measure and learn.** Define the success metric before launching, then keep, change, or stop based on evidence.
7. **Respect people.** No spam, deceptive claims, fake scarcity, or misuse of personal data.

## Guardrails

- Do not invent reviews, results, credentials, prices, deadlines, scarcity, or availability.
- Use customer names, images, reviews, and stories only with permission.
- Follow advertising, privacy, consumer-protection, accessibility, and platform rules for your location and industry.
- Adapt language, currency, examples, and cultural references to the actual audience.
- Keep private business information, customer data, and internal pricing or scripts out of public materials.

## License

[MIT](LICENSE)

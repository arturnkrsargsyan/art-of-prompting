# Art of Prompting

Prompting techniques and thinking tools packaged as [Claude skills](https://code.claude.com/docs/en/skills),
shipped as a Claude Code plugin marketplace.

## Skills

| Skill | What it does |
| --- | --- |
| [`reverse-prompting`](skills/reverse-prompting/SKILL.md) | Before bigger tasks (plans, important emails, project outlines, agendas, documents), or when you say "interview me", Claude asks clarifying questions one at a time about audience, context, objective and tone, as many as the task needs. For longer work it shows a short plan for your OK before drafting. It skips what it already knows, and skips the interview for quick requests or when you say "just do it". |
| [`rate-and-refine`](skills/rate-and-refine/SKILL.md) | Say "rate it", "make it 100" or "refine this": Claude critiques the draft against your real goal (audience, objective, tone), lists the specific gaps, then rewrites to fix only those and keeps it short. If the draft is already good, it says so. |
| [`give-me-five`](skills/give-me-five/SKILL.md) | For ideas, names, titles or approaches, or when you say "give me five": five genuinely different options, each labelled by its angle, plus Claude's pick. Then it offers five more, even more radical. |
| [`pre-mortem`](skills/pre-mortem/SKILL.md) | Say "pre-mortem", "poke holes" or "devil's advocate": Claude imagines your idea already failed, explains why, ranks the risks, names the riskiest assumption, suggests cheap tests and gives a verdict (go / go with changes / rethink). |
| [`idea-to-mvp`](skills/idea-to-mvp/SKILL.md) | Say "I have an idea" or "what's the MVP": a short interview, then a one-page brief covering the problem, who it's for, today's alternative, at most 3 core features, a "Not now" list, a testable finish line, a simple tech choice, the riskiest part and a first-week plan. |
| [`debug-detective`](skills/debug-detective/SKILL.md) | Share an error, crash or failing test, or say "debug this": Claude gathers facts, reproduces the bug, ranks possible causes, tests them one at a time, makes the smallest root-cause fix (no masking the symptom), verifies it and explains what was wrong. |
| [`break-it-down`](skills/break-it-down/SKILL.md) | Say "break this down", "where do I start" or "I'm overwhelmed": Claude defines what done looks like, splits the goal into milestones and 15–60 minute tasks for the first one, puts a first step under 15 minutes at the top, flags things with waiting time, and checks whether the deadline fits. |
| [`decide`](skills/decide/SKILL.md) | Say "help me decide", "A or B?" or "should I...": Claude frames the choice (including options like "wait" or "test first"), sets weighted criteria with you, scores the options in a table, runs gut-checks (reversibility, regret, coin flip, what would change your mind) and commits to a recommendation with its main risk. |

## Install

### Claude Code

Add the marketplace, then install the plugin:

```
/plugin marketplace add arturnkrsargsyan/art-of-prompting
/plugin install art-of-prompting@art-of-prompting
```

Or from a shell:

```
claude plugin marketplace add arturnkrsargsyan/art-of-prompting
claude plugin install art-of-prompting@art-of-prompting
```

Restart Claude Code if the skills don't show up right away. To get updates later:

```
/plugin marketplace update art-of-prompting
```

### From a local clone

```
git clone https://github.com/arturnkrsargsyan/art-of-prompting.git
claude plugin marketplace add ./art-of-prompting
claude plugin install art-of-prompting@art-of-prompting
```

### Claude apps (claude.ai, desktop, mobile)

Each skill is a self-contained folder. Zip a folder from `skills/` (for example
`skills/reverse-prompting`) and upload it in the Skills section of your Claude
settings.

## Using a skill

Skills load on their own when a request matches:

- **reverse-prompting:** ask for something substantial ("Draft an email to the client about the delay") or say "interview me". Say "just do it" to skip the questions, or "show me your plan first" to see the plan.
- **rate-and-refine:** after a draft, say "rate it" or "make it 100".
- **give-me-five:** ask for ideas, or say "give me five". Say "more radical" for the next round.
- **pre-mortem:** say "pre-mortem" or "poke holes in this" about an idea or plan.
- **idea-to-mvp:** describe an app or project idea, or ask "what's the MVP?".
- **debug-detective:** paste an error or stack trace, or say "debug this".
- **break-it-down:** describe a big goal, or say "break this down" or "where do I start?".
- **decide:** say "help me decide" or "A or B?".

## Repository layout

```
.claude-plugin/
  marketplace.json   # marketplace listing (one plugin: this repo)
  plugin.json        # plugin manifest
skills/
  <skill-name>/
    SKILL.md         # one folder per skill
```

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Add a row to the table above.
3. Bump `version` in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
4. Run `claude plugin validate .`

## License

[MIT](LICENSE)

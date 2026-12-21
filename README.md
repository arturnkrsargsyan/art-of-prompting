# Art of Prompting

Prompting techniques packaged as [Claude skills](https://code.claude.com/docs/en/skills),
shipped as a Claude Code plugin marketplace.

## Skills

| Skill | What it does |
| --- | --- |
| [`reverse-prompting`](skills/reverse-prompting/SKILL.md) | Before bigger tasks (plans, important emails, project outlines, agendas, documents), or when you say "interview me", Claude asks clarifying questions, one at a time and as many as the task needs, about audience, context, objective and tone. It skips what it already knows, and skips the interview for quick requests or when you say "just do it". |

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

Skills load on their own when a request matches. For reverse prompting, just
ask for something substantial ("Draft an email to the client about the delay")
or say "interview me". Say "just do it" to skip the questions.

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

# Anthropic Certification Training

A hands-on companion repository for the **Anthropic CPN (Claude Professional Network) Learning Path** certification.

Each folder in this repo maps to a lesson or module in the learning path and contains working samples, prompts, and resources that reinforce the concepts covered. The goal is to build a practical reference you can revisit as you apply Claude in real-world engineering workflows.

---

## What's inside

| Path                                   | Purpose                                                                               |
|----------------------------------------|---------------------------------------------------------------------------------------|
| `CLAUDE.md`                            | Project-level instructions for Claude Code — context, tone, and Git conventions      |
| `.claude/skills/`                      | Reusable slash-command skills invocable with `/skill-name` inside Claude Code         |
| `.claude/skills/commit-and-pr/`        | Skill for Conventional Commits and structured pull requests                           |

New lesson folders will be added as the course progresses.

---

## Prerequisites

- [Claude Code](https://claude.ai/code) installed and authenticated
- Basic familiarity with Git and the command line

---

## How to use the skills

Skills live in `.claude/skills/<skill-name>/SKILL.md`. Each file starts with a YAML frontmatter block that tells Claude Code the skill's name and when to invoke it automatically.

Inside any Claude Code session in this repo, invoke them with:

```text
/commit-and-pr
```

### Available skills

| Skill           | Invocation        | What it does                                              |
|-----------------|-------------------|-----------------------------------------------------------|
| `commit-and-pr` | `/commit-and-pr`  | Conventional Commits + draft PR with structured template  |

See each `SKILL.md` for full details and usage steps.

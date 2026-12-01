# Claude Skills

A growing collection of focused skills for Claude. Each skill lives in its own directory and contains a `SKILL.md` file with its instructions.

The goal of this repository is to keep reusable workflows modular: install or use only the skills that fit the task, and add new skills without changing existing ones.

## Skills

| Skill | What it does |
|---|---|
| [Engineering Concept Explainer](skills/engineering-concept-explainer/SKILL.md) | Explains scientific, mathematical, AI/ML, and engineering topics in clear, natural language while preserving technical depth. |
| [Engineering Conversation Brief](skills/engineering-conversation-brief/SKILL.md) | Transforms long technical conversations into concise, standalone engineering/science reference PDFs. |
| [Code Flow Explainer](skills/code-flow-explainer/SKILL.md) | Explains source code through concise execution flows, call/data-flow diagrams, and precise engineering terminology. |

## Repository structure

```text
claude-skills/
├── README.md
├── LICENSE
└── skills/
    ├── engineering-concept-explainer/
    │   └── SKILL.md
    ├── engineering-conversation-brief/
    │   └── SKILL.md
    ├── code-flow-explainer/
    │   └── SKILL.md
    └── <another-skill>/
        └── SKILL.md
```

## Using a skill

Each skill is self-contained. To use a skill in Claude Code, install it with the [Vercel Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add MuhammadKotb/claude-skills --skill engineering-concept-explainer -a claude-code
npx skills add MuhammadKotb/claude-skills --skill engineering-conversation-brief -a claude-code
npx skills add MuhammadKotb/claude-skills --skill code-flow-explainer -a claude-code
```

Add `-g` to install globally. Use `--skill '*'` to install all skills from this repository.

For Claude's built-in Skills support, see [Anthropic's Skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills).

## Adding a skill

1. Create `skills/<skill-name>/`.
2. Add a `SKILL.md` with YAML frontmatter containing at least `name` and `description`.
3. Keep the skill focused on one reusable capability.
4. Add it to the Skills table above.
5. Include supporting files in that skill's own directory when needed.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).

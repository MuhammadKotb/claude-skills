# Claude Skills

A growing collection of focused skills for Claude. Each skill lives in its own directory and contains a `SKILL.md` file with its instructions.

The goal of this repository is to keep reusable workflows modular: install or use only the skills that fit the task, and add new skills without changing existing ones.

## Skills

| Skill | What it does |
|---|---|
| [Engineering Concept Explainer](skills/engineering-concept-explainer/SKILL.md) | Explains scientific, mathematical, AI/ML, and engineering topics in clear, natural language while preserving technical depth. |

## Repository structure

```text
claude-skills/
├── README.md
├── LICENSE
└── skills/
    ├── engineering-concept-explainer/
    │   └── SKILL.md
    └── <another-skill>/
        └── SKILL.md
```

## Using a skill

Each skill is self-contained. To use one in Claude:

1. Open the skill directory.
2. Download its `SKILL.md` (and any supporting files it may include).
3. Package the skill directory as a ZIP if required by Claude's skill uploader.
4. In Claude, open **Settings → Capabilities → Skills** and upload/enable the skill.

See [Anthropic's Skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills) for current setup details.

## Adding a skill

1. Create `skills/<skill-name>/`.
2. Add a `SKILL.md` with YAML frontmatter containing at least `name` and `description`.
3. Keep the skill focused on one reusable capability.
4. Add it to the Skills table above.
5. Include supporting files in that skill's own directory when needed.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).

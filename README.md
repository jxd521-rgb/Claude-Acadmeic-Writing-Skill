# academic-style-skill

A Claude Code skill for writing and editing academic essays. It applies a personal writing style, removes AI writing patterns, and checks compliance with your institution's mark scheme, referencing model, and essay writing criteria — all in one pass.

This repo contains the **template version** with `[PLACEHOLDER]` variables throughout. Fill it in with your own writing patterns and institution's criteria to create a personal skill.

## What it does

- **Part 1 — Your style**: Verdict-first thesis, conclusion structure, technical vocabulary, sentence rhythm, transition preferences, objection handling, signature punctuation
- **Part 2 — Humanizer**: Removes AI vocabulary, superficial -ing phrases, filler phrases, vague attributions, copula avoidance, unnecessary triads
- **Part 3 — Process**: 7-step rewriting workflow including institutional pre-check and compliance check
- **Part 4 — Checklist**: Quick audit checklist for style, humanizer, and institutional compliance
- **Part 5 — Reference essays**: Points to your best essays as style ground truth
- **Part 6 — Institutional context** *(modular)*: Swappable mark scheme (6A), referencing model (6B), and essay writing guide (6C)

## Install

```bash
git clone https://github.com/jxd521-rgb/academic-style-skill ~/.claude/skills/academic-style-skill
```

Claude picks it up automatically on next launch.

## Customise

1. **Gather 2–4 of your best essays** — read them back-to-back, identify 6–10 recurring patterns
2. **Fill in Part 1** — replace every `[PLACEHOLDER]` with your real writing patterns and actual quoted sentences from your essays
3. **Fill in Part 6** — add your institution's mark scheme (6A), referencing system (6B), and essay writing guide (6C). Each section is independent — swap one without touching the others
4. **Update the skill name** in the frontmatter (`name: [YOURNAME]-academic`)

The quality of the skill depends entirely on how specific and honest the patterns in Part 1 are. Generic descriptions produce generic results — paste real sentences from real essays.

## Based on

Originally built for philosophy essays at the University of York. Part 6 ships with placeholder sections — see the install instructions to add your own institution's criteria.

## License

MIT

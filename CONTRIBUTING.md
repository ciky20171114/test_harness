# Contributing to Helix

Thanks for your interest in contributing. Helix is a collection of AI agent skills — each skill is a Markdown file that defines a reusable workflow for Claude Code.

---

## What You Can Contribute

- **New skills** — a new skill that fits the Harness Engineering testing workflow
- **Improvements to existing skills** — better step definitions, edge case handling, clearer output formats
- **Bug fixes** — incorrect behavior described in a skill
- **Documentation** — README, examples, usage guides

---

## Skill Structure

Every skill is a Markdown file (`skill.md`) inside its own directory:

```
your-skill-name/
  skill.md
```

A skill file should define:

1. **职责 / Role** — one sentence: what this skill does and what it does NOT do
2. **执行步骤 / Steps** — concrete, executable steps (not vague instructions like "ensure quality")
3. **输出格式 / Output format** — what the skill prints when done
4. **错误处理 / Error handling** — what to do when something goes wrong
5. **注意事项 / Notes** — edge cases, limitations, dependencies

### Principles

- **Single responsibility** — one skill, one job. If it does two things, split it.
- **Explicit over implicit** — every step should be specific enough for an AI agent to execute without guessing
- **Fail loudly** — when a check fails, output a clear message with the reason and what to fix
- **No silent degradation** — if a skill falls back to a lower-quality mode, it must say so

---

## How to Submit

1. Fork the repository
2. Create a branch: `git checkout -b skill/your-skill-name`
3. Add your skill directory and `skill.md`
4. Update `README.md` — add your skill to the Skills table
5. Open a Pull Request with:
   - What the skill does
   - Which part of the pipeline it fits into (or if it's standalone)
   - A brief example of input and output

---

## Pull Request Checklist

- [ ] Skill has a clear single responsibility
- [ ] All steps are specific and executable
- [ ] Output format is defined
- [ ] Error cases are handled explicitly
- [ ] README Skills table is updated
- [ ] No hardcoded personal info, API keys, internal URLs, or company-specific paths

---

## Questions

Open an issue if you're unsure whether your idea fits, or want feedback before writing the full skill.

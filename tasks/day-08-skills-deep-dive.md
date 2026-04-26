# Day 8 — Rules, Skills & SKILL.md Deep Dive
**Week 2 · Monday · 30 minutes**
Theme: Understand what Skills are and how they differ from CLAUDE.md.

---

## Subtasks

- [ ] **[15 min]** Read the official Claude Code Skills docs at https://code.claude.com/docs/en/skills
  - Key concept: a Skill = a folder with a `SKILL.md` file
  - Key concept: YAML frontmatter tells Claude **when** to invoke the skill
  - Key concept: Markdown body tells Claude **what to do** when triggered
- [ ] **[10 min]** Skim the Complete Guide to Building Skills PDF at https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf
  - Focus on: skill folder structure, frontmatter keywords, example skills in the guide
- [ ] **[5 min]** In your notes, write down:
  - One clear difference between CLAUDE.md and a Skill
  - One skill you'd find useful for your own work (just the idea — you'll build it on Day 9)

---

## Quick Reference: CLAUDE.md vs SKILL.md

| | CLAUDE.md | SKILL.md |
|---|---|---|
| Scope | Whole project, always on | Triggered only on matching tasks |
| Location | Project root | `.claude/skills/<name>/` |
| Purpose | Persistent memory & rules | Reusable task playbooks |
| Example | "Always use const, never var" | "When asked for a data table, format it as..." |

---

## Done When You Can

- Explain the difference between CLAUDE.md and a Skill out loud
- Know how YAML frontmatter triggers a skill
- Have a skill idea sketched out for Day 9

---

## My Skill Idea

**Name:** _Write here_
**Would trigger when:** _Write here_
**Would do:** _Write here_

---

## Notes

_Add your own notes here as you go._

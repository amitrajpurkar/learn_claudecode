# Study Notes — Day 8: Rules, Skills & SKILL.md Deep Dive
**Date completed:** _(fill in)_
**Actual time taken:** _(fill in)_ min _(target: 30 min)_

---

## Topic Summary
Understanding what Claude Code Skills are, how they differ from CLAUDE.md, and how YAML frontmatter is used to trigger a skill automatically when Claude detects a matching context.

---

## Key Concepts

### What a Skill is
_In your own words: what is a Skill and why does it exist?_

### Skill folder structure
```
.claude/
└── skills/
    └── <skill-name>/
        └── SKILL.md
```
_What does each part of this structure do?_

### YAML frontmatter — the trigger mechanism
_Explain how frontmatter works. What fields are required? What does `triggers` do?_

```yaml
---
name:
description:
triggers:
  - "..."
---
```

### Markdown body — the instructions
_What goes in the body? How specific should the instructions be?_

### CLAUDE.md vs SKILL.md — the key distinction

| | CLAUDE.md | SKILL.md |
|---|---|---|
| Always active? | | |
| Triggered by? | | |
| Location | | |
| Best for | | |

_My own words on when to use each:_

---

## Skill Ideas I'm Considering

| Skill name | Would trigger when | Would do |
|------------|-------------------|---------|
| | | |
| | | |

---

## From the Complete Guide PDF

_3 things from the PDF that weren't obvious from the main docs:_

1.
2.
3.

---

## Observations & Insights

---

## Gotchas & Watch-outs

---

## Questions I Still Have

---

## Audience Notes
_E.g. "If you've built VS Code snippets or Cursor rules before, Skills are similar in spirit but more powerful because they include procedural instructions, not just templates."_

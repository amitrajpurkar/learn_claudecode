# Day 9 — Anthropic Academy: Claude Code Skills Course
**Week 2 · Tuesday · 30 minutes**
Theme: Complete the Skills course and write your first real SKILL.md.

---

## Subtasks

- [ ] **[2 min]** Go back to https://anthropic.skilljar.com/ — find the "Claude Code Skills" course and enroll
- [ ] **[20 min]** Complete the entire Claude Code Skills course
  - Focus on: skill discovery (how Claude finds your skills)
  - Focus on: frontmatter keyword matching
  - Focus on: sharing skills across projects and teams
- [ ] **[3 min]** Inside your `item-tracker/` project, create the skill directory: `mkdir -p .claude/skills/crud-helper`
- [ ] **[5 min]** Create `.claude/skills/crud-helper/SKILL.md` with the frontmatter + body from the upskill plan (name, description, triggers, 6-step instructions)
- [ ] **[2 min]** Test it: open Claude Code in `item-tracker/` and say *"add a feature"* — confirm Claude recognizes and uses your skill

---

## The SKILL.md to Write

```markdown
---
name: CRUD Helper
description: Helps add, edit, or delete features in this CRUD app
triggers:
  - "add a feature"
  - "add crud"
  - "new field"
---

# CRUD Helper Skill

When asked to add a new field or feature to the item tracker:
1. First show me the plan — what files will change and why
2. Add the new field to the in-memory array
3. Update the HTML to display the field
4. Update the form to accept input for the field
5. Test that create, read, update, delete all still work
6. Summarize what changed
```

---

## Done When You Can

- Skills course fully completed
- At least one SKILL.md file exists in your project
- Tested that Claude recognizes and uses your skill

---

## Notes

_Add your own notes here as you go._

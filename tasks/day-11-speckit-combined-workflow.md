# Day 11 — SpecKit + Claude Workflows: Fly-by-Wire
**Week 2 · Thursday · 30 minutes**
Theme: Combine SpecKit phases with Claude Code's built-in workflow system.

---

## Subtasks

- [ ] **[10 min]** Read the Spec-Kit Autopilot Skill GitHub discussion at https://github.com/github/spec-kit/discussions/991 — this is a Claude Skill that watches conversations and automatically orchestrates spec-kit phase transitions
- [ ] **[10 min]** Browse the `claude-code-spec-workflow` project at https://github.com/Pimzino/claude-code-spec-workflow — read the README, understand how automated spec-driven and bug-fix workflows work as Claude Code commands
- [ ] **[10 min]** Create `WORKFLOW.md` inside your `item-tracker/` project — write your combined workflow guide using the template below

---

## The WORKFLOW.md to Write

```markdown
# My Combined Workflow

## Starting a New Feature
1. Tell Claude: "Enter plan mode. New feature: [describe it]"
2. Claude generates feature.md (the spec)
3. Review and clarify open questions
4. Claude generates design.md (technical plan)
5. Claude generates tasks.md (step-by-step work)
6. Approve tasks, then: "Start implementation"
7. Claude implements task by task, checking in after each

## Built-in Claude Workflows I Use
- /plan — enter plan mode
- /review — review recent changes
- /undo — revert last change

## Guiding Rules (in CLAUDE.md)
- Always create feature.md before writing any code
- Never skip the Clarify phase
- Link every code change to a task number
```

---

## What Is "Fly-by-Wire"?

The Spec-Kit Autopilot Skill watches the conversation and **automatically triggers the next SpecKit phase** — you don't have to remember to say "now create design.md." Claude orchestrates the phases for you.

---

## Done When You Can

- Understand what "fly-by-wire" means in this context
- Have a personal WORKFLOW.md file saved in item-tracker/
- Know how to start any new feature using the combined approach

---

## Notes

_Add your own notes here as you go._

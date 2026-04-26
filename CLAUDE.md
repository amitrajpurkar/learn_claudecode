# Memory — Claude Code Upskill Journey

## Me
Amit Rajpurkar — Enterprise Architect, 30+ years Java development background. Learning Claude Code to build full-stack applications efficiently. Goal: become fluent enough to take a conceptual idea to a working prototype within a weekend.

## Project Vision (summary)
A time-boxed learning journey with three layers:
1. **Understand the tool** — Claude Code capabilities, agentic workflow, plan mode
2. **Master the ecosystem** — Skills, Plugins, Sub-agents, MCP servers, hooks
3. **Build repeatable patterns** — standard stack, global CLAUDE.md, weekend-prototype capability

Full detail: `project-vision-goals.md`

## Project Goals
- Track daily tasks with actual time-spent (shareable learning artefacts for a developer audience)
- Produce a global CLAUDE.md that encodes the standard stack and architecture
- Achieve weekend prototype capability: concept → working full-stack app (DB + API + UI) in 48 hrs

## Standard Technology Stack
> **Always default to this stack for any application project unless told otherwise.**

| Layer | Choice |
|-------|--------|
| Frontend | React + Tailwind CSS |
| Backend | Python + FastAPI |
| Database | SQLite (SQLAlchemy ORM) |
| Package mgmt | npm (frontend) · pip / uv (backend) |
| Build system | GNU Make (`Makefile`) — single entry point for all tasks |
| Hosting | Local-first + Docker image for portable demo |

### Required Makefile targets for every project
- `make setup` — install all dependencies
- `make seed` — load/seed initial database data
- `make test` — run all tests (no app startup required)
- `make run` — start backend + frontend dev servers
- `make build` — production build
- `make docker-build` / `make docker-run` — containerised run

## This Learning Project
- **Schedule:** Mon–Fri 30 min · Sat & Sun 60 min · ~11 hrs over 14 days
- **Plan file:** `claude_code_upskill_journey.md`
- **Vision & goals:** `project-vision-goals.md`
- **Task tracker:** `TASKS.md` (overview) + `tasks/day-XX-*.md` (atomic subtasks per day)

### Week 1 Focus: Foundations
Install · CLAUDE.md · Anthropic Academy · Plan Mode · first CRUD app

### Week 2 Focus: Power Features
Skills (SKILL.md) · SpecKit workflow · Sabrina Ramonov course · capstone data app

## Key Resources
| Resource | URL |
|----------|-----|
| Official Claude Code Docs | https://docs.anthropic.com/claude-code |
| Anthropic Academy | https://anthropic.skilljar.com/ |
| Peter Yang Movie App | https://creatoreconomy.so/p/claude-code-beginners-tutorial-build-a-movie-app-in-15-minutes |
| Nick Saraev Masterclass | Search YouTube: "Nick Saraev Claude Code 4 Hour Masterclass" |
| Sabrina Ramonov Course | https://www.sabrina.dev/p/claude-code-full-course-for-beginners |
| SpecKit Guide | https://claude-world.com/articles/speckit-guide/ |

## Audience
Enthusiastic developers of varied experience and tech backgrounds. Learning artefacts (task files, templates, time estimates) should be clear enough for a junior developer to follow independently.

## Working Preferences
- Break tasks into tiny, atomic 5–15 min steps
- Always show a plan before doing anything
- Keep task files in `tasks/` subfolder, one file per day
- Record actual time taken on each task for the shared learning record

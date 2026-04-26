# Project Vision & Goals
**Claude Code Upskill Journey**
*Amit Rajpurkar · Enterprise Architect · April 2026*

---

## Project Vision

To build a structured, time-boxed learning journey that progressively develops fluency with Claude Code — from first principles through to confident, end-to-end application development.

The journey has three layers:

**Layer 1 — Understand the tool.** Gain a clear, working understanding of what Claude Code can and cannot do: its agentic capabilities, how it reads and reasons about a codebase, how it plans before acting, and where it needs human guidance.

**Layer 2 — Master the ecosystem.** Learn and apply the full Claude Code ecosystem — Skills (SKILL.md), Plugins, Sub-agents, MCP servers, and hooks — so that Claude operates not as a generic assistant but as a configured, domain-aware coding partner for your specific way of working.

**Layer 3 — Build repeatable patterns.** Define and lock in a standard application architecture and technology stack so that any new project can be stood up quickly, consistently, and confidently — without re-inventing conventions each time. The end state is: *take a conceptual idea on a Friday, ship a working, demo-ready prototype by Sunday.*

---

## Project Goals

### Goal 1 — Time-tracked, shareable learning artefacts
Track each day's defined tasks against a timeline. Record the actual time taken to complete each task so the learning plan can be shared with an audience of developers who want to replicate this journey at their own pace. The task files serve as both a personal tracker and a community resource.

### Goal 2 — Informed global CLAUDE.md configuration
Produce a global CLAUDE.md configuration that encodes the standard application architecture, technology stack preferences, and coding conventions. Once set, any new project Claude Code session inherits these defaults without needing to re-explain context.

### Goal 3 — Personal fluency milestone
Become sufficiently fluent in Claude Code — including Skills, Sub-agents, and the SpecKit workflow — to take any well-defined application idea from concept to a working, demo-ready prototype within a single weekend. The prototype must include a real database, a backend API, and a frontend UI.

---

## Standard Technology Stack

This is the canonical stack for all application projects created as part of or after this learning journey. Claude Code should default to this stack unless explicitly told otherwise.

### Frontend
- **Framework:** React
- **Styling:** Tailwind CSS
- **Build tooling:** npm (via `package.json`)

### Backend
- **Language:** Python
- **Framework:** FastAPI
- **Package manager:** pip / uv
- **API style:** REST, with auto-generated OpenAPI docs via FastAPI's built-in Swagger UI

### Database
- **Engine:** SQLite (local-first; file-based; no server setup required)
- **Access pattern:** SQLAlchemy ORM or raw SQL via FastAPI dependencies

### Build & Automation
- **Toolchain:** GNU Make (`Makefile`) as the single entry point for all developer tasks
- **Targets every project must include:**
  - `make setup` — install all dependencies (npm install + pip/uv install)
  - `make seed` — load/seed initial data into the database
  - `make test` — run all tests (frontend and backend) without starting the app
  - `make run` — start both the backend API and the frontend dev server
  - `make build` — produce a production build
  - `make docker-build` — build the Docker image
  - `make docker-run` — run the application via Docker
- **Cross-platform:** Makefile targets must work on both macOS and Windows (via Git Bash or WSL on Windows)

### Hosting
- **Primary:** Local-first (run via `make run`)
- **Portable:** Every project must ship a `Dockerfile` (and optionally `docker-compose.yml`) so the app can be hosted anywhere with a Docker runtime — no local install required for the audience to run a demo

---

## Audience Profile

**Who they are:** Enthusiastic software developers with varied experience levels and diverse technology backgrounds. The audience spans juniors encountering AI-assisted development for the first time through to senior engineers looking to integrate Claude Code into professional workflows.

**What they need from this project:**
- A clear, reproducible step-by-step learning path they can follow independently
- Realistic time estimates per task (not theoretical — based on actual completion times)
- A technology stack they can understand even if they don't primarily work in Python or React
- Artefacts (CLAUDE.md templates, SKILL.md examples, Makefile patterns) they can copy directly into their own projects

**Author background:** Amit Rajpurkar is an enterprise architect with 30+ years as a Java developer. This informs the emphasis on repeatable patterns, clean separation of concerns, and production-ready scaffolding even in prototype projects.

---

## Success Criteria

The learning journey is complete and successful when:

1. **Tool fluency** — Claude Code can be used without consulting documentation for common tasks: starting a session, using Plan Mode, creating Skills, invoking sub-agents, and running SpecKit phases.

2. **Configured environment** — A global CLAUDE.md exists that encodes the standard stack above, so any new `claude` session in a new project folder already "knows" the preferred architecture.

3. **Weekend prototype capability** — Given a clear idea brief on a Friday, a working prototype with SQLite database, FastAPI backend, and React + Tailwind frontend can be running locally (and in Docker) by Sunday, built primarily through Claude Code with minimal manual coding.

4. **Shareable learning record** — The `tasks/` folder contains completed day files with actual time-spent annotations, forming a reusable learning guide for the audience.

---

## Relationship to the 14-Day Plan

The 14-day upskill plan (`claude_code_upskill_journey.md`) is the *execution vehicle* for this vision. Each day maps to a step toward one or more of the goals above:

| Days | Layer | Goal |
|------|-------|------|
| 1–5 | Layer 1 — Understand the tool | Foundation for Goal 1 + 3 |
| 6–7 | Layer 1 — First real build | Goal 3 (first practice run) |
| 8–11 | Layer 2 — Master the ecosystem | Goal 2 (Skills + SpecKit) |
| 12–13 | Layer 2 + 3 | Goal 2 + 3 (capstone) |
| 14 | Layer 3 — Lock in patterns | Goal 2 (global CLAUDE.md + template) |

---

*Created: April 2026*
*Author: Amit Rajpurkar*

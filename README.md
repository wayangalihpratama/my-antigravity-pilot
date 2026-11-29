# 🚀 My Antigravity Pilot

Pre-configured AI agent skeletons for fullstack development — designed for [Antigravity](https://github.com/anthropics/antigravity) and compatible AI coding assistants.

## What Is This?

A collection of **agent configurations** (rules, skills, and workflows) tailored for different fullstack tech stacks. Each stack directory contains a complete `.agent/` setup that you can drop into your project to supercharge your AI-assisted development.

Think of it as a "starter kit" for your AI pair programmer — pre-loaded with best practices, coding standards, and structured workflows specific to your tech stack.

## Available Stacks

| Stack | Directory | Status |
|-------|-----------|--------|
| **FastAPI + Next.js** | [`fastapi-nextjs/`](./fastapi-nextjs/) | ✅ Ready |
| **FastAPI + React** | [`fastapi-react/`](./fastapi-react/) | ✅ Ready |
| **Laravel** | [`laravel/`](./laravel/) | ✅ Ready |
| **FastAPI AI Stack** | [`fastapi-ai-stack/`](./fastapi-ai-stack/) | ✅ Ready |
| **Python + Streamlit** | [`python-streamlit/`](./python-streamlit/) | ✅ Ready |
| **Strapi + Next.js** | [`strapi-nextjs/`](./strapi-nextjs/) | ✅ Ready |
| **Business Landing** | [`business-landing/`](./business-landing/) | ✅ Ready (Zero-Build) |
| **Retro Edu Minigame** | [`retro-game/`](./retro-game/) | ✅ Ready (Zero-Dependency) |
| *More coming...* | | |

## BMAD v6 Multi-Agent Subagent Architecture 🚀

The **BMAD v6 (Breakthrough Method for Agile AI-Driven Development)** framework standardizes 8 specialized AI personas as native **Antigravity Subagents** (`.agent/subagents/`). Subagents operate in dedicated context windows with role-scoped tools, tiered models, and isolated branch workspaces.

| Agent | Name | Role | Subagent | Model | Tool Permissions | Output |
|-------|------|------|----------|-------|------------------|--------|
| 📋 PM | John | Product Manager | `bmad-pm` | `flash` | Read-only | Product Brief, PRD |
| 📊 Analyst | Mary | Business Analyst | `bmad-analyst` | `flash` | Read-only | Refined PRD, Requirements |
| 🏗️ Architect | Winston | Architect | `bmad-architect` | `pro` | Read + Diagram MCP | LLD (`docs/lld/`), ADRs |
| 🎨 UX | Sally | UX Designer | `bmad-ux` | `pro` | Figma Dev Mode MCP | Design Spec (Figma-Ready) |
| 🏃 SM | Bob | Scrum Master | `bmad-sm` | `flash_lite`| Workspace `task.md` | User Stories, Sprint Checklist |
| 🎭 Council | Council | Party Mode Deliberation | `bmad-party` | `pro` | Read-only | Multi-Agent Trade-off Notes |
| 💻 Dev | Amelia | Developer | `bmad-dev` | `pro` | Write + Terminal (`branch`) | TDD Code & Passing Tests |
| 🧪 Tester | Murat | Test Architect (TEA) | `bmad-tester` | `flash` | Automated Test Runner | Quality Gates & Regression Verification |
| 🔍 Reviewer | Rachel | Code Reviewer | `bmad-reviewer` | `pro` | Diff & Security Audit | PR Review Report & Security Gates |
| 📚 Writer | Paige | Tech Writer | `bmad-writer` | `flash` | Doc Synchronization | AST Code-Schema Sync, Docs |

**Lifecycle:** Plan & Estimate (PM/SM) → Ideate (PM) → Analyze (Analyst) → Architect → Design (UX) → Plan (SM) → **Party Mode (Council)** → Implement (Dev in `branch`) → Test (TEA QA) → **Review (Rachel)** → Document (Writer)

**Interactive Workflows:**
- `/bmad-help` — Context-aware CLI/IDE guidance to inspect active branch mode, sprint state, and recommend the next action.
- `/bmad-party` — Multi-agent pre-flight deliberation between Architect, Dev, and Tester to resolve edge cases and trade-offs.
- `/bmad-review` — Senior staff code review and security audit on PR diffs (`[SEC]`, `[DATA]`, `[ARCH]`, `[PERF]`, `[DRY]`, `[BLOAT]`, `[SCOPE]`).
- `/bmad-peer-review` — Interactive peer review assistant for colleagues' PRs with live GitHub comment submission and `REQUEST_CHANGES` calibration.
- `/bmad-retrospective` — Post-sprint retrospective to extract DOs/DONTs and synthesize persistent rules.
- `/bmad-orchestrator` — Full multi-agent lifecycle orchestration with automated subagent spawning.
- `/bmad-fastpath` — Scale-adaptive 2-step *Quick-Spec + Ship* flow for minor bugfixes and refactors.
- `/parallel` — Concurrent multi-agent execution across isolated git branches powered by dual Gemini Pro and 9Router.
- `/time-track` — Accurate working time breakdown, idle/break gap detection, and active effort reporting.
- `/handoff` — Session compaction workflow emitting a <=25-line checkpoint to reset context windows cleanly.

---

## 🔌 AI Extensions, MCP Tools & 9Router

This repository includes a pre-configured suite of modern AI agent tools, Model Context Protocol (MCP) integrations, and smart token-saving routing:

- 🎭 **Playwright Testing (CLI & MCP)**: Automated browser verification, element interaction, and visual snapshot testing.
- 🛡️ **Strix Security**: Autonomous penetration testing with real PoC exploit generation and AI fix workflows.
- 🎨 **Frontend Design Skill**: Anti-slop UI design system enforcing bespoke tokens, intentional typography, and editorial layouts.
- ✍️ **Humanizer Skill**: Anti-AI-prose filter stripping puffery, forced triads, and stock LLM buzzwords from docs and PRs.
- 📚 **Context7 MCP**: Real-time official documentation lookup to eliminate hallucinated or outdated APIs.
- ⚡ **9Router Integration**: Local AI gateway with RTK token saving (20–40% context reduction), 3-tier smart fallback, and multi-account Antigravity/Claude management. Manage with `./9router-service.sh`.

👉 **Read the complete guides:**
- [`docs/GLOBAL_TOOLING.md`](./docs/GLOBAL_TOOLING.md) — Centralized architecture, version verification (`--check-tools`), and upstream tool upgrades (`--update-tools`) for Playwright, Context7, Strix, and 9Router.
- [`docs/AI_EXTENSIONS_AND_9ROUTER.md`](./docs/AI_EXTENSIONS_AND_9ROUTER.md) — Setup and usage instructions for 9Router, MCP integrations, and token compression.

---

## Core Principles

### 1. Mandatory User Validation
To prevent AI drift, every major decision—from architectural choices and UX specifications to implementation plans—**requires explicit user approval**. Agents will pause and present their logic before executing any destructive or high-impact changes.

### 2. Strict Documentation Boundaries
We enforce a hard boundary between local agent state and shared project truth:
- **`docs/` (Git-Tracked)**: The source of truth. Contains the high-level Project PRD (`docs/prd/project_prd.md`), Project LLD (`docs/lld/project_lld.md` and modular components), active/implemented Feature Specifications (`docs/features/`), and API contracts.
- **`task.md`, `.agent/`, `.claude/` (Git-Ignored)**: Local coordination state (`task.md` checklists, `.agent/config.yaml` skill filters, and synced agent definitions).

### 3. Pixel-Perfect Design (Figma Dev Mode)
Our UX and Dev agents are configured to use the **Figma Dev Mode MCP Server**. When provided with a Figma link, they extract precise design tokens, layout variables, and typography directly from the source, ensuring 100% visual fidelity without "AI guessing."

### 4. TDD & Systematic Debugging
We strictly follow **Test-Driven Development (TDD)** and a rigorous **Global Debugging Protocol** (Isolate → Hypothesize → Surgical Search → Failing Test → Fix). No code is implemented without a test, and no bug is fixed by guessing.

### 5. Token Optimization & Skill Pruning
Default Antigravity environments load dozens of unused domain skills (science/medical DBs, mobile frameworks, heavy cloud pipelines) into the prompt context on every turn. Stacks include a `.agent/config.yaml` with explicit `skills.allowlist` and `skills.blocklist` to trim context window bloat and keep the model laser-focused on your tech stack. Run `/align-stack` to align skill filters to your project.

### 6. Scope Governance & Change Quarantine 🛡️
Agents strictly lock in-scope touchpoint files before implementation begins. Discovered out-of-scope debt or tangential improvements are **quarantined** into backlog tracking issues rather than applied in-flight, preventing diff bloat and hidden regressions.

### 7. Pre-Code Minimalism & Anti-AI-Prose ✍️
Before writing code, agents step through the 7-step **Pre-Code Decision Ladder** (`Skip -> Reuse -> Stdlib -> Native -> Existing Dep -> 1-Liner -> Minimal Code`) enforced by `[BLOAT]` diff checks. Documentation and PR summaries apply the on-demand `humanizer` filter to strip filler and LLM buzzwords.



---

## Workflow Guide: When to Use What

This repository offers two ways to work: **BMAD Lifecycle** (Process-Driven) and **Stack Workflows** (Task-Driven).

### 1. When to use the BMAD Lifecycle?
Use BMAD when **building a feature from scratch** or when you need **strategic guidance**.

- **Scenario**: "I have an idea for a new dashboard."
  - **Action**: Run `/bmad-orchestrator` (starts at Ideation).
- **Scenario**: "I need to design the database schema for the user profile."
  - **Action**: Call `@Winston` (Architecture phase).
- **Scenario**: "I need user stories for the login system."
  - **Action**: Call `@Bob` (Planning phase).

**Why?** BMAD ensures you don't skip critical steps like requirements gathering, architecture design, or testing strategy. It produces artifacts in `agent_docs/` that keep the team aligned.

### 2. When to use Stack Workflows?
Use Stack Workflows when you **know exactly what to do** and just need to execute efficiently.

- **Scenario**: "Implement the LoginController based on the auth specs."
  - **Action**: Run `/2-implement` (Red-Green-Refactor cycle).
- **Scenario**: "Run the test suite and fix linting errors."
  - **Action**: Run `/4-verify`.
- **Scenario**: "Commit these changes."
  - **Action**: Run `/5-commit`. (Example: `git commit -m "[#1] feat(auth): add login spec"`)

**Why?** These are optimized for speed and adherence to coding standards. They don't ask "why" – they just do "how".

### 3. How they work together
BMAD Agents **delegate** to Stack Workflows.

- **Amelia (Dev Agent)** picks a User Story → understands *WHAT* to build → triggers `/2-implement` to build it *HOW* the stack requires.
- **Murat (Test Agent)** designs the strategy → triggers `/4-verify` to execute it.

> **Rule of Thumb**: Use **BMAD** to figure out *what* to build. Use **Stack Workflows** to *build* it.

## Development Approach: TDD First

This repository enforces **Test-Driven Development (TDD)** as the standard way of working.

### The Core Cycle (Red-Green-Refactor)
1.  🔴 **Red**: Write a failing test for the functionality you want.
2.  🟢 **Green**: Write the *minimal* code required to pass the test.
3.  🔵 **Refactor**: Improve code quality without changing behavior (clean up).

### How to use TDD with BMAD

We have built-in tooling to make this easier:

| Component | Role | Description |
|-----------|------|-------------|
| **`/0-planning`** | Workflow | Guides project-level PRD/LLD alignment and feature-level implementation specs (`FEATURE_SPEC.md`), then halts. |
| **`/2-implement`** | Workflow | Automates the TDD cycle. Hardcodes the steps so you don't forget them. |
| **`bmad-dev`** | Agent | Amelia is prompted to *refuse* code requests without a test plan. |
| **`testing-strategy.md`** | Rule | Defines valid test patterns (Pytest classes, Jest specs). |

### Example Workflow
1.  **Ask Amelia**: "I want to add a `calculate_total` function to the Cart model."
2.  **She Responds**: "I'll create a test case for `calculate_total` first."
3.  **She Executes**: Creates `tests/unit/test_cart.py` with a failing assertion.
4.  **She Implements**: Writes the logic in `app/models/cart.py`.
5.  **She Verifies**: Runs the test to confirm it passes.
6.  **She Commits**: `[#727] feat(cart): implement calculate_total logic`

### Benefits
- **AI Safety**: Agents can hallucinate. Tests catch bugs immediately.
- **Documentation**: Tests show exactly how your code is *supposed* to be used.
- **Confidence**: Refactor fearlessly knowing your suite has your back.

> **Pro Tip**: Always ask for the test *before* the implementation. "Create a test for X feature" is a better prompt than "Create X feature".


## Quick Start

The setup script copies your chosen stack's `.agent/` directory **plus** the portable BMAD team assets into your project.

```bash
# 1. Interactive mode — pick a stack from a menu
./setup.sh

# 2. Global Sync — Update BMAD assets across ALL existing stacks
./setup.sh --sync-all

# 3. Safety Check — Dry-run to see changes without applying
./setup.sh --sync-all --dry-run --prune

# 4. Target Specific — Copy stack + BMAD to a specific path
./setup.sh laravel ./my-new-app
```

### Flags & Validation:
- `-s, --sync-all`: Automatically find and update all directories with an `.agent` folder.
- `-c, --check-tools`: Verify versions of global AI tools (Playwright, Context7, Strix, 9Router).
- `-u, --update-tools`: Upgrade global AI tools and browser binaries to latest releases.
- `-d, --dry-run`: Show what would happen without touching the filesystem.
- `-p, --prune`: Detect orphaned agent skills that are no longer in the master `bmad-team` folder.
- `python3 -B bmad-team/scripts/validate-bmad-assets.py`: Validate YAML frontmatter, line budgets, `CONFIG.yaml`, and path-leak rules.

The result is a project with **stack rules + BMAD skills + BMAD workflows** — everything merged into a single `.agent/` directory.

### Manual Setup

```bash
# 1. Copy the stack's .agent directory
cp -r fastapi-nextjs/.agent /path/to/your/project/

# 2. Merge the BMAD team assets
cp -r bmad-team/rules/* /path/to/your/project/.agent/rules/
cp -r bmad-team/skills/* /path/to/your/project/.agent/skills/
cp -r bmad-team/workflows/* /path/to/your/project/.agent/workflows/
```

### Customize

Edit the rules and skills to match your project's specific needs:
- Update service URLs in `docker-commands.md`
- Adjust auth patterns in stack-specific backend rules
- Modify test commands for your test runner

## Repository Structure

```
my-antigravity-pilot/
├── AGENTS.md / CLAUDE.md      # Thin 3-layer agent entry-point indexes
├── .agent/                    # Local synced agent config (gitignored)
├── bmad-team/                 # Portable BMAD agent team (canonical source)
│   ├── rules/                 # Conditional & always-on rules
│   ├── skills/                # Persona, design, security, and humanizer skills
│   ├── workflows/             # Lifecycle workflows (/0-planning .. /6-pr, /handoff)
│   ├── subagents/             # Role-scoped subagent definitions
│   ├── templates/             # CONFIG.yaml, FEATURE_SPEC, PRD, LLD, PR templates
│   └── scripts/               # AST map generator & zero-dep asset validator
├── docs/                      # Tracked specs (features/, issues/, tooling guides)
├── tests/                     # Unit & integration tests for BMAD scripts
├── business-landing/          # Zero-build HTML5 + Tailwind + Alpine.js stack
├── fastapi-ai-stack/          # FastAPI AI stack
├── fastapi-nextjs/            # FastAPI + Next.js stack
├── fastapi-react/             # FastAPI + React stack
├── laravel/                   # Laravel + Inertia + Filament stack
├── python-streamlit/          # Python + Streamlit stack
├── retro-game/                # Zero-dependency retro minigame stack
├── strapi-nextjs/             # Strapi + Next.js stack
└── setup.sh                   # Stack selector, BMAD merger, & global tool sync
```

## Stack Contents

Each stack directory follows this structure:

```
<stack-name>/
└── .agent/
    ├── rules/        # Coding standards and constraints
    │   ├── always_on  → enforced constantly (e.g., security, docker)
    │   └── model_decision → activated when relevant (e.g., API design, testing)
    ├── skills/       # On-demand guides for specific tasks
    │   └── <skill-name>/SKILL.md
    └── workflows/    # Step-by-step development phases
        └── <phase>.md
```

### FastAPI + Next.js

**9 Rules** — Two-tier trigger system (`always_on` / `model_decision`):
- `rule-priority.md` — Conflict resolution hierarchy
- `security-mandate.md` — Always-on security principles
- `docker-commands.md` — Always-on Docker execution rules
- `error-handling.md` — Error handling patterns
- `api-design.md` — RESTful API standards
- `testing-strategy.md` — Test pyramid, TDD, AAA pattern
- `git-workflow.md` — Conventional commits, branch naming
- `fastapi-backend.md` — Python/FastAPI/Pydantic standards
- `nextjs-frontend.md` — Next.js 15/React 19/Tailwind CSS + responsive design

**5 Skills:**
- `debugging-protocol` — Hypothesis-driven systematic debugging
- `guardrails` — Pre-flight checklist & post-implementation self-review
- `code-review` — Structured review with severity tags
- `fastapi-crud` — Step-by-step CRUD endpoint creation
- `nextjs-patterns` — Next.js 15 best practices & Tailwind patterns

**7 Workflows:**
- `0-planning` → `1-research` → `2-implement` → `3-integrate` → `4-verify` → `5-commit`
- `orchestrator` — Coordinates the full development cycle

### Laravel

**9 Rules** — Two-tier trigger system (`always_on` / `model_decision`):
- `rule-priority.md` — Conflict resolution hierarchy
- `security-mandate.md` — Always-on security (Laravel + Inertia + Filament)
- `docker-commands.md` — Always-on Docker Compose execution rules
- `error-handling.md` — Laravel exception handling + Inertia error patterns
- `api-design.md` — RESTful routes, resource controllers, response formats
- `testing-strategy.md` — Pest PHP, TDD cycle, test pyramid
- `git-workflow.md` — Conventional commits, branch naming
- `laravel-backend.md` — PSR-2/PSR-4, service pattern, Eloquent, Form Requests
- `inertia-react-frontend.md` — Inertia.js + React 19 + Tailwind CSS 4 + responsive

**5 Skills:**
- `debugging-protocol` — Systematic debugging with Laravel Artisan introspection
- `guardrails` — Pre-flight & post-implementation checklists for Laravel stack
- `laravel-crud` — Full vertical feature generation (Migration → Model → Service → Controller → React → Tests)
- `filament-admin` — Filament 3 admin panel: resources, widgets, access control
- `inertia-react-patterns` — Inertia.js forms, navigation, Tailwind responsive patterns

**7 Workflows:**
- `0-planning` → `1-research` → `2-implement` → `3-integrate` → `4-verify` → `5-commit`
- `orchestrator` — Coordinates the full development cycle (Laravel docs-aligned)

### FastAPI + React

**9 Rules** — Two-tier trigger system (`always_on` / `model_decision`):
- `rule-priority.md` — Conflict resolution hierarchy
- `security-mandate.md` — Always-on security (React/Vite specific)
- `docker-commands.md` — Always-on Docker (npm/Vite specific)
- `error-handling.md` — Error handling principles
- `api-design.md` — RESTful API standards
- `testing-strategy.md` — Test pyramid, TDD, Vitest focus
- `git-workflow.md` — Conventional commits, branch naming
- `fastapi-backend.md` — Python/FastAPI/Pydantic v2 standards
- `react-frontend.md` — React (Vite) + "WOW" Aesthetics + feature-based architecture

**3 Skills:**
- `debugging-protocol` — Hypothesis-driven systematic debugging
- `guardrails` — Pre-flight checklist & post-implementation self-review
- `react-crud` — Full vertical feature generation (Pydantic → Router → Feature Components)

**9 Workflows:**
- `0-planning` → `1-research` → `2-implement` → `3-integrate` → `4-verify` → `5-commit`
- `align-stack` — Ensures `.agent` configuration matches project reality
- `orchestrator` — Coordinates the full development cycle
- `sprint-status` — Provides a clear overview of sprint progress

## Sources & Credits

These configurations are adapted from:

| Source | What's Used |
|--------|------------|
| [awesome-agv](https://github.com/wayangalihpratama/awesome-agv) | Rule architecture, security, error handling, debugging, guardrails, code review |
| [BMAD Method](https://github.com/bmadcode/BMAD-METHOD) | Agent team roles and lifecycle methodology |
| [Microsoft Skills](https://github.com/microsoft/skills) | FastAPI router & Pydantic model patterns |
| [Vercel Skills](https://github.com/vercel-labs/next-skills) | Next.js 15 & React best practices |
| [obra/superpowers](https://github.com/obra/superpowers) | Systematic debugging methodology |
| [laravelapp-skeleton](https://github.com/wayangalihpratama/laravelapp-skeleton) | Laravel architecture, Docker setup, Filament, Inertia patterns |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 7-step Pre-Code Decision Ladder & `[BLOAT]` complexity review |
| [blader/humanizer](https://github.com/blader/humanizer) | Anti-AI-prose filter based on Wikipedia's Signs of AI Writing |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Domain Glossary planning alignment & `/handoff` session compaction |
| [zuhdil/omarchy-overlay](https://github.com/zuhdil/omarchy-overlay) | Thin 3-layer `AGENTS.md` pointer index convention |

## Contributing

Want to add a new stack? Use the `add-stack` skill or create a directory with the stack name and add a `.agent/` directory following the structure above. The `setup.sh` script will automatically discover new stacks. PRs welcome!

## License

[MIT](./LICENSE) — Use freely, attribution appreciated.

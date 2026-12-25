---
name: gsd-core-workflow
description: Use when the user wants GSD Core (Get Ship Done) spec-driven project workflows—initializing a project, onboarding an existing codebase, discussing/planning/executing/verifying/shipping phases, quick tasks, debugging, code review, or codebase mapping—from open-gsd/gsd-core.
---

# GSD Core Workflow Router

GSD Core (`https://github.com/open-gsd/gsd-core`, `@opengsd/gsd-core` v1.25.0, 73 skills).

Expected local clone path: `$HOME/agent-skills/gsd-core`
If not cloned yet:
```bash
git clone --depth 1 https://github.com/open-gsd/gsd-core.git "$HOME/agent-skills/gsd-core"
```

## Path Mapping
Skill files in `skills/*/SKILL.md` reference `@~/.claude/gsd-core/...`. Resolve those paths to:
- Workflows, references, templates, contexts, bin: `$HOME/agent-skills/gsd-core/gsd-core/`
- Subagent definitions: `$HOME/agent-skills/gsd-core/agents/`
- Skill definitions: `$HOME/agent-skills/gsd-core/skills/<skill-name>/SKILL.md`

## Core 5-Step Phase Loop
1. **Start / Onboard**: `gsd-new-project` (greenfield) or `gsd-onboard` / `gsd-map-codebase` (existing repo)
2. **Discuss**: `gsd-discuss-phase`
3. **Plan**: `gsd-plan-phase` (or `gsd-spec-phase`, `gsd-ultraplan-phase`, `gsd-mvp-phase`)
4. **Execute**: `gsd-execute-phase` (or `gsd-quick`, `gsd-quick-batch`, `gsd-fast`)
5. **Verify & Ship**: `gsd-verify-work`, `gsd-code-review`, `gsd-audit-milestone`, `gsd-ship`, `gsd-complete-milestone`

## How to Run a GSD Skill
1. Read `$HOME/agent-skills/gsd-core/skills/<skill-name>/SKILL.md`.
2. Resolve any `@~/.claude/gsd-core/...` file references to `$HOME/agent-skills/gsd-core/gsd-core/...` and read them.
3. Map `AskUserQuestion` to your host's interactive question tool and `Agent` calls to subagents.
4. List all 73 skills with `ls "$HOME/agent-skills/gsd-core/skills"`.

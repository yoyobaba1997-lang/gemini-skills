---
name: awesome-skills-catalog
description: Use when looking up or applying specialized reusable agent skills from sickn33/agentic-awesome-skills (3,946+ indexed skills across coding, web, mobile, backend, security, DevOps, data, AI, QA, design, docs, and workflows).
---

# Agentic Awesome Skills Catalog Router

`https://github.com/sickn33/agentic-awesome-skills` (formerly *Antigravity Awesome Skills*, 3,946 indexed skills).

Expected local clone path: `$HOME/agent-skills/agentic-awesome-skills`
If not cloned yet:
```bash
git clone --depth 1 https://github.com/sickn33/agentic-awesome-skills.git "$HOME/agent-skills/agentic-awesome-skills"
```

Do NOT bulk-load all skills at once. Search and load only the exact `SKILL.md` files needed for the task.

## Discovery Commands
- **Search `skills_index.json` by keyword/category**:
  ```bash
  python3 -c '
  import json, os, sys
  q = sys.argv[1].lower()
  idx = os.path.expanduser("~/agent-skills/agentic-awesome-skills/skills_index.json")
  items = json.load(open(idx))
  for h in [x for x in items if q in json.dumps(x).lower()][:20]:
      print(h.get("id") or h.get("name"), "|", h.get("category", ""), "|", (h.get("description") or "")[:100])
  ' "<keyword>"
  ```
- **Browse curated bundles**: `$HOME/agent-skills/agentic-awesome-skills/docs/users/bundles.md`
- **Read a skill**: `$HOME/agent-skills/agentic-awesome-skills/skills/<skill-id>/SKILL.md`
- **Full catalog markdown**: `$HOME/agent-skills/agentic-awesome-skills/CATALOG.md`

## Key Bundles Available
- Essentials (`concise-planning`, `test-driven-development`, `lint-and-validate`, `systematic-debugging`, `git-pushing`)
- AAS Web App Builder, Backend & API Platform, Python Development, Mobile App Builder
- AAS Security Engineer, Secure App Builder, Privacy & Compliance Engineering
- AAS DevOps & Cloud, Observability & Incident Response, QA & Test Automation
- AAS Data Analytics, Data Engineering Platform, AI Product & Evaluation Ops, Agent & MCP Builder
- AAS Product Design Studio, Accessibility & Inclusive UX, Documents & Presentations
